## apt技术

## 一、什么是apt技术

APT(Annotation Process Tool)，是一种在代码编译时处理注解，按照一定的规则，生成相应的java文件，多用于对自定义注解的处理，目前比较流行的Dagger2, ButterKnife, EventBus3，ARouter等都是采用APT技术，对运行时的性能影响很小。

## 二、未采用apt技术使用反射处理带来的性能问题

#####    1.**反射的性能开销**

 1.1、反射调用方法时会从方法数组中遍历查找，并且会检查可见性等操作会耗时。      

http://androidxref.com/9.0.0_r3/xref/art/runtime/mirror/class.cc#1265  //c++代码

```
template <PointerSize kPointerSize, bool kTransactionActive>
ObjPtr<Method> Class::GetDeclaredMethodInternal(  //比较耗性能的 c++的实现代码 声明在头文件里
1266    Thread* self,
1267    ObjPtr<Class> klass,
1268    ObjPtr<String> name,
1269    ObjPtr<ObjectArray<Class>> args) {
1270  // Covariant return types permit the class to define multiple
1271  // methods with the same name and parameter types. Prefer to
1272  // return a non-synthetic method in such situations. We may
1273  // still return a synthetic method to handle situations like
1274  // escalated visibility. We never return miranda methods that
1275  // were synthesized by the runtime.
1276  StackHandleScope<3> hs(self);
1277  auto h_method_name = hs.NewHandle(name);
1278  if (UNLIKELY(h_method_name == nullptr)) {
1279    ThrowNullPointerException("name == null");
1280    return nullptr;
1281  }
1282  auto h_args = hs.NewHandle(args);
1283  Handle<Class> h_klass = hs.NewHandle(klass);
1284  ArtMethod* result = nullptr;
1285  for (auto& m : h_klass->GetDeclaredVirtualMethods(kPointerSize)) { //遍历查找类的所有方法
1286    auto* np_method = m.GetInterfaceMethodIfProxy(kPointerSize);
1287    // May cause thread suspension.
1288    ObjPtr<String> np_name = np_method->GetNameAsString(self);
1289    if (!np_name->Equals(h_method_name.Get()) || !np_method->EqualParameters(h_args)) {             //对方法的名称 和参数 需要进行匹配
1290      if (UNLIKELY(self->IsExceptionPending())) {
1291        return nullptr;
1292      }
1293      continue;
1294    }
1295    if (!m.IsMiranda()) {
1296      if (!m.IsSynthetic()) {
1297        return Method::CreateFromArtMethod<kPointerSize, kTransactionActive>(self, &m);
1298      }
1299      result = &m;  // Remember as potential result if it's not a miranda method.
1300    }
1301  }
1302  if (result == nullptr) {
1303    for (auto& m : h_klass->GetDirectMethods(kPointerSize)) {
1304      auto modifiers = m.GetAccessFlags();
1305      if ((modifiers & kAccConstructor) != 0) {
1306        continue;
1307      }
1308      auto* np_method = m.GetInterfaceMethodIfProxy(kPointerSize);
1309      // May cause thread suspension.
1310      ObjPtr<String> np_name = np_method->GetNameAsString(self);
1311      if (np_name == nullptr) {
1312        self->AssertPendingException();
1313        return nullptr;
1314      }
1315      if (!np_name->Equals(h_method_name.Get()) || !np_method->EqualParameters(h_args)) {
1316        if (UNLIKELY(self->IsExceptionPending())) {
1317          return nullptr;
1318        }
1319        continue;
1320      }
1321      DCHECK(!m.IsMiranda());  // Direct methods cannot be miranda methods.
1322      if ((modifiers & kAccSynthetic) == 0) {
1323        return Method::CreateFromArtMethod<kPointerSize, kTransactionActive>(self, &m);
1324      }
1325      result = &m;  // Remember as potential result.
1326    }
1327  }
1328  return result != nullptr
1329      ? Method::CreateFromArtMethod<kPointerSize, kTransactionActive>(self, result)
1330      : nullptr;
1331}
```

GetDeclaredMethodInternal 在这里被调用         这是Class类文件

```
  private Method getMethod(String name, Class<?>[] parameterTypes, boolean recursivePublicMethods)
            throws NoSuchMethodException {
        if (name == null) {
            throw new NullPointerException("name == null");
        }
        if (parameterTypes == null) {
            parameterTypes = EmptyArray.CLASS;
        }
        for (Class<?> c : parameterTypes) {
            if (c == null) {
                throw new NoSuchMethodException("parameter type is null");
            }
        }
        Method result = recursivePublicMethods ? getPublicMethodRecursive(name, parameterTypes)
                                               : getDeclaredMethodInternal(name, parameterTypes); //这份代码是c代码实现的  具体实现就是上面的c代码链接
        // Fail if we didn't find the method or it was expected to be public.
        if (result == null ||
            (recursivePublicMethods && !Modifier.isPublic(result.getAccessFlags()))) {
            throw new NoSuchMethodException(getName() + "." + name + " "
                    + Arrays.toString(parameterTypes));
        }
        return result;
    }
```

 jdk 1.8代码

```
private Constructor<T> getConstructor0(Class<?>[] parameterTypes,
                                    int which) throws NoSuchMethodException
{
    // privateGetDeclaredConstructors 方法是获取所有的构造方法数组
    Constructor<T>[] constructors = privateGetDeclaredConstructors((which == Member.PUBLIC));
    // 遍历所有的构造方法数组，根据传入的参数类型依次匹配，找到合适的构造方法后就会拷贝一份作为返回值
    for (Constructor<T> constructor : constructors) {
        if (arrayContentsEq(parameterTypes,
                            constructor.getParameterTypes())) {
            // 拷贝构造方法
            return getReflectionFactory().copyConstructor(constructor);
        }
    }  
    throw new NoSuchMethodException(getName() + ".<init>" + argumentTypesToString(parameterTypes));
}
 
```

 1.2、反射在调用次数超过一个阀值15次数时，会动态编写字节码并加载到内存中，这个字节码没有经过编译器优化，也不能享受JIT （动态编译） 优化。

**动态编译**

动态编译的可执行文件需要附带一个的 动态链接库，在执行时，需要调用其对应动态链接库中的命令。所以其优点一方面是缩小了执行文件本身的体积，另一方面是加快了编译速度，节省了 系统资源。缺点一是哪怕是很简单的程序，只用到了链接库中的一两条命令，也需要附带一个相对庞大的链接库；二是如果其他计算机上没有安装对应的 运行库，则用动态编译的可执行文件就不能运行。

**静态编译**

静态编译就是 编译器在编译可执行文件的时候，将可执行文件需要调用的对应动态链接库(.so)中的部分提取出来，链接到可执行文件中去，使可执行文件在运行的时候不依赖于动态链接库。所以其优缺点与 动态编译的可执行文件正好互补。


  延伸一个知识点：    

```
android  
5.0  以下 安装的时候不进行任何Aot（静态编译）编译（安装快） 采用  执行的是dex字节码  支持JIT及时编译在程序运行过程中选择经常执行的代码 进行编译或者优化 
 
6.0.7.0 采用  安装的时候编译本地机器码  所以安装的时候变慢  但是运行效率高

8.0.9.0.10.0 安装的时候也不进行任何Aot编译（安装又快了） 运行过程中解释执行 对经常执行的方法进行 JIT编译 编译后会记录到profile配置文件中
当设备闲置和充电是 编译守护进程运行  根据profile文件 对常用代码进行Aot编译 带下次运行直接使用
```

 1.3、Method#invoke 方法会对参数做封装和解封操作，会涉及自动装箱/拆箱和类型转换，都会带来一定的资源开销。    需要检查方法可见性  

反射**获取方法**不支持自动装箱或拆箱，反射**调用方法**支持自动装箱或拆箱

```
public class User {
    private int flag;
 
    public int getFlag() {
        return flag;
    }
 
    public void setFlag(int flag) {
        this.flag = flag;
    }
}

Method method = Student.class.getMethod("setFlag",int.class) //正确
Method method = Student.class.getMethod("setFlag",Integer.class) //错误 不支持自动装箱或拆箱


jdk1.8源码 Class类    不支持自动装箱或拆箱
 private static Method searchMethods(Method[] methods,
                                        String name,
                                        Class<?>[] parameterTypes)
    {
        Method res = null;
        String internedName = name.intern();
        for (int i = 0; i < methods.length; i++) {
            Method m = methods[i];
              // 此时parameterTypes是一个Class数组，里面只有一个Integer值(是我们反射时候指定的)， m.getParameterTypes()是真是参数类型由于我们定义的flag是int，所以m.getParameterTypes()是只有一个int的class数组
         // 由于两个数组类型内容不相同所以不等
            if (m.getName() == internedName
                && arrayContentsEq(parameterTypes, m.getParameterTypes())
                && (res == null
                    || res.getReturnType().isAssignableFrom(m.getReturnType())))
                res = m;
        }

        return (res == null ? res : getReflectionFactory().copyMethod(res));
    }
    
    //比较
    private static boolean arrayContentsEq(Object[] a1, Object[] a2) {
        if (a1 == null) {
            return a2 == null || a2.length == 0;
        }

        if (a2 == null) {
            return a1.length == 0;
        }

        if (a1.length != a2.length) {
            return false;
        }

        for (int i = 0; i < a1.length; i++) {
            if (a1[i] != a2[i]) {
                return false;
            }
        }

        return true;
    }
    
    
    
    //反射时每次调用都必须检查方法的可见性   参数invoke(obj,1) 1会被转成包装类型（装箱）Integer 不能是基本数据类型
     public Object invoke(Object obj, Object... args)
        throws IllegalAccessException, IllegalArgumentException,
           InvocationTargetException
    {
        if (!override) {
        //检查方法的可见性
            if (!Reflection.quickCheckMemberAccess(clazz, modifiers)) {
                Class<?> caller = Reflection.getCallerClass();
                checkAccess(caller, clazz, obj, modifiers);
            }
        }
        MethodAccessor ma = methodAccessor;             // read volatile
        if (ma == null) {
            ma = acquireMethodAccessor();
        }
        return ma.invoke(obj, args);
    }
```

1.4 **编译器无法对动态调用的代码做优化，比如内联**

​    代码优化 比如int  i = stu.i  优化之后 int  i = 1   不需要在通过对象查找了 



#####   2.java为什么可以反射

   我们正常的方法调用都是通过对象去调用他的函数的，但是我们所有的对象创建实际上都是基于字节码对象的，反射不过是直接通过字节码对象去调用函数而已；

class已经经过语法检测 可以随意调用

​    2.1 字节码对象（Class对象）

​         2.1.1       

```
      Class对象是JVM中生成对象的依据来源，而反射的本质其实就是用java.lang.reflect类库API操作Class对象的结果
```

​         1.1.2

         类加载器 ClassLoader 加载class文件时，会把类里的一些数值常量、方法、类信息等加载到内存中，称之为类的元数据，最终目的是为了生成一个Class对象用来描述类，这个对象会被保存在.class文件里，class也有对象的    Class是个实实在在的类（用来描述类的类），有构造方法（ private ，意味着可以生成对象，但不能手动生成，由JVM自动创建Class对象）
             /*
         * Private constructor. Only the Java Virtual Machine creates Class objects.
         * This constructor is not used and prevents the default constructor being
         * generated.
         */
        private Class() {}

 **反射获取类属性的过程并不需要对象去参与，但是调用方法和变量需要实例对象的参与：**

​         

```
Class clazz = Class.forName("com.soudian.business_background_zh.Student");
Method method = clazz.getDeclaredMethod("getName", int.class);
method.setAccessible(true) 
Object o = clazz.getConstructor().newInstance();
method.invoke(o,4)
```
 
![](https://github.com/Roy2828/parameter_transfer/blob/master/img/image-20210920153444400.png)


反射对于现在的手机 造成的性能问题其实已经很小了 



## 三、apt技术注解讲解

#####  1:注解名词含义：     

```
@Target(ElementType.TYPE)   // 接口、类、枚举、注解
@Target(ElementType.FIELD) // 属性、枚举的常量
@Target(ElementType.METHOD) // 方法
@Target(ElementType.PARAMETER) // 方法参数
@Target(ElementType.CONSTRUCTOR)  // 构造函数
@Target(ElementType.LOCAL_VARIABLE)// 局部变量
@Target(ElementType.ANNOTATION_TYPE)// 该注解使用在另一个注解上
@Target(ElementType.PACKAGE) // 包
@Retention(RetentionPolicy.RUNTIME)//注解会在class字节码文件中存在，jvm加载时可以通过反射获取到该注解的内容
@Retention(RetentionPolicy.SOURCE)
@Retention(RetentionPolicy.clASS)
生命周期：SOURCE < CLASS < RUNTIME

RUNTIME:一般如果需要在运行时去动态获取注解信息，用RUNTIME注解
CLASS:要在编译时进行一些预处理操作，如ButterKnife，用CLASS注解。注解会在class文件中存在，但是在运行时会被丢弃
SOURCE：做一些检查性的操作，如@Override，用SOURCE源码注解。注解仅存在源码级别，在编译的时候丢弃该注解
 

@Target(ElementType.FIELD) //作用在字段上
@Retention(RetentionPolicy.CLASS) //编译时执行
public @interface ArgumentsField {
   //不填写value的注解值表示该属性名就是key，填写了就用注解值作为key
    String value() default "";
    SerializeMode isSerialize() default SerializeMode.None;  //因为apt里面不知道对象是否序列化所以需要自定义注解告知
}


```

2.编译器项目模块  注意这个模块必须是java项目模块 应为java项目才有AbstractProcessor

  1.1以下库是对编译时代码生成类的注册      类似于android的四大组件需要在清单文件注册 好让系统查找

```
compileOnly'com.google.auto.service:auto-service:1.0'//google 提供的自动注册 processor 的库
kapt 'com.google.auto.service:auto-service:1.0'  //将我们写的代码按要求打包传递给javac处理
```

  **上面的库也可以不加手动注册**

![](https://github.com/Roy2828/parameter_transfer/blob/master/img/image-20210921160301840.png)

```
// 编译器  干活的  这个注解就是上面的库的  就是为了自动注册 
@AutoService(Processor.class) // 编译期 绑定 干活 注册 也就相当于清单文件 
编译器会去主动找ArgumentsProcessor 这个类    注册的文件javax.annotation.processing.Processor
```
 
![](https://github.com/Roy2828/parameter_transfer/blob/master/img/image-20210921145938507.png)

```
//javac编译java源文件的时候调用此方法
@Override
public boolean process(Set<? extends TypeElement> set, RoundEnvironment roundEnvironment) {
    set//需要处理的注解，这里就代表我们自定义的注解
    roundEnvironment//编译时扫描每个类相对应的注解信息，都在参数RoundEnvironment 里了
   //可以理解成javac在这里的一个回调
     //在这里我们想要干啥都可以 甚至可以去请求网络 下载一个文件都可以
}
```

##### 2.apt生成文件所需要具备的工具

```
// 编译器  干活的
@AutoService(Processor.class) // 编译期 绑定 干活 注册 也就相当于清单文件 编译器会去主动找ArgumentsProcessor 这个类
@SupportedAnnotationTypes({ArgumentsConfig.ARGUMENTS_FIELD_CLASS_NAME})//扫描的那个自定义注解
@SupportedSourceVersion(SourceVersion.RELEASE_8) // 必须写 指定JDK编译版本
@SupportedOptions(ArgumentsConfig.OPTIONS) // 接收值 注解处理器接收的参数
public class ArgumentsProcessor extends AbstractProcessor {
private Elements elementTool;// 操作Element的工具类（类，函数，属性，其实都是Element）
private Filer filer; //文件生成器， 类 资源 等，就是最终要生成的文件 是需要Filer来完成的
private String myValue; // （模块传递过来的）模块名  app，personal
private Map<TypeElement, ArrayList<Element>> typeElementArrayListMap = new HashMap<>();

//初始化
@Override
public synchronized void init(ProcessingEnvironment processingEnvironment) {
    super.init(processingEnvironment);
    MessagerUtils.init(processingEnvironment.getMessager());
    filer = processingEnvironment.getFiler();
    elementTool = processingEnvironment.getElementUtils();
    myValue = processingEnvironment.getOptions().get(ArgumentsConfig.OPTIONS); //接收到模块gradle配置的值

    MessagerUtils.print("---" + myValue);
}
```

##### 3.解析扫描后的参数处理

```
// 帮助我们通过类调用的形式来生成Java代码 [JavaPoet]
implementation "com.squareup:javapoet:1.13.0"
```

```
// 获取被 ArgumentsField注解的地方呀注解的 "类节点信息"
Set<? extends Element> elements = roundEnvironment.getElementsAnnotatedWith(ArgumentsField.class);
```

```
while (iterator.hasNext()) {
    Map.Entry<TypeElement, ArrayList<Element>> next = iterator.next();
    TypeElement typeElement = next.getKey(); //类
    ArrayList<Element> elementsValue = next.getValue(); //类里面的注解信息
    MessagerUtils.print("----typeElement:" + typeElement.toString());
    String className = typeElement.getSimpleName().toString();
    //获取类名
    MessagerUtils.print("---" + className);
    // 定义要给类名 动态
    String finalClassName = className + ArgumentsConfig.CLASS_APPEND + ArgumentsConfig.CLASS_ARGUMENTS;


    //获取包节点信息
    String pageName = elementTool.getPackageOf(typeElement).getQualifiedName().toString();
    MessagerUtils.print("---" + pageName);
    String activity = "activity";
    // $L 引用匿名内部类   "for (int i = $L; i < $L; i++) 这种也可以
    // $N  引用方法
    // $T  类 可以自动导入类型的引用
    // 可以使用 $S 表示一个 string

    //为了得到 类名的具体类型
    // ClassName classNameParameter = ClassName.get(pageName, className);


    // 类
    TypeSpec myClass = TypeSpec.classBuilder(finalClassName)//创建类
            .addMethod(generateInject(pageName, className, activity).build()) //写方法
            .addMethod(generateAssignment(pageName, className, activity, elementsValue).build())
            .addSuperinterface(ClassName.get(ArgumentsConfig.PAGE_NAME_ARGUMENTS_API, ArgumentsConfig.ARGUMENTS_API)) //写接口
            .addModifiers(Modifier.PUBLIC) //写权限
            .build();

    javaFileWrite(finalClassName, pageName, myClass);
    
    
    
    /**
     *  包 
     * @param finalClassName
     * @param pageName
     * @param myClass
     */
    private void javaFileWrite(String finalClassName, String pageName, TypeSpec myClass) {
        // 包
        JavaFile packf = JavaFile.builder(pageName, myClass).build();
        // 开始生成
        try {
            packf.writeTo(filer); //生成文件 不需要写填写路径（生成的文件在build包下） 也可以指定生成指定路径
        } catch (IOException e) {
            e.printStackTrace();
           MessagerUtils.print(finalClassName + "创建失败");
        }
    }



  /**
     * 生成assignment方法
     *
     * @param pageName      包名
     * @param className     类名
     * @param activity      引用
     * @param elementsValue
     * @return
     */
    public MethodSpec.Builder generateAssignment(String pageName, String className, String activity, ArrayList<Element> elementsValue) {

        MethodSpec.Builder assignment = MethodSpec.methodBuilder("assignment"); //创建方法
        assignment.addModifiers(Modifier.PUBLIC); //写权限
        assignment.addParameter(ClassName.get(pageName, className), activity); //写方法参数
        assignment.addParameter(Constant.bundleClassName, Constant.bundleVariable);
        assignment.beginControlFlow("if($L !=null)",Constant.bundleVariable);//具有添加花括号换行
        addMethodAssignmentContent(activity, assignment, elementsValue);
        assignment.endControlFlow(); //结束 加花括号换行
        return assignment;
    }
```

```
/**
 * 方法
 */
private void generationAssistance() {
   /**
      public static Bundle getBundle(){}
   **/
    // 方法
    MethodSpec.Builder inject = MethodSpec.methodBuilder("getBundle");
    inject.addModifiers(Modifier.STATIC, Modifier.PUBLIC);

    inject.returns(Constant.bundleClassName); //声明返回方法类型
```



//文件生成路径
 
![](https://github.com/Roy2828/parameter_transfer/blob/master/img/image-20210922141357231.png)

- `PackageElement` 一般代表Package

- `TypeElement` 一般代表代表类
- `VariableElement` 一般代表成员变量

- `ExecutableElement` 一般代表类中的方法

MethodSpec:生成方法用的

TypeSpec：生成类

JavaFile:生成文件

ClassName.get("java.lang", "Object"); //相当于找到具体的类型





##### 4.代码自动生成样例 

```
public class MainActivity2 extends AppCompatActivity {
@ArgumentsField(value = "bb")
public String name;
@ArgumentsField(value = "ss")
public String names;
@ArgumentsField
public int age;

@ArgumentsField(isSerialize = SerializeMode.Serializable)
public Bean bean;
@ArgumentsField(value = "parcelable",isSerialize =  SerializeMode.Parcelable)
public ParcelableBean parcelableBean;

public static void launch(Context context,String bb,String ss,int age,Bean bean,ParcelableBean parcelable){
    Intent intent = new Intent(context,MainActivity2.class);
    intent.putExtra("bb",bb);
    intent.putExtra("ss",ss);
    intent.putExtra("age",age);
    intent.putExtra("bean",bean);
    intent.putExtra("parcelable",parcelable);
    context.startActivity(intent);
}

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main2);
    ParameterManager.getParameterManager().inject(this); 
}
}


以下是代码自动生成：
 public class MainActivity2$$$$$$Arguments implements ArgumentsApi {
  @Override
  public void inject(Object object) {
    if(object==null) {
      return;
    }
    MainActivity2 activity = (MainActivity2)object;
    assignment(activity,BundleUtils$$$$$$.getBundle(object));
  }

  

  public void assignment(MainActivity2 activity, Bundle bundle) {
    if(bundle !=null) {
      activity.name = bundle.getString("bb");
      activity.names = bundle.getString("ss");
      activity.age = bundle.getInt("age");
      activity.bean = (com.roy.parameter_transfer.Bean)bundle.getSerializable("bean");
      activity.parcelableBean = (com.roy.parameter_transfer.ParcelableBean)bundle.getParcelable("parcelable");
    }
  }
}


public class BundleUtils$$$$$$ {
  public static Bundle getBundle(Object object) {
    Bundle bundle = null;
    if(object instanceof FragmentActivity) {
      Intent intent = ((FragmentActivity)object).getIntent();
      if(intent !=null) {
         bundle = intent.getExtras();
      }
    }
    else if(object instanceof Fragment) {
       bundle = ((Fragment)object).getArguments();
    }
    return bundle;
  }
}


```

