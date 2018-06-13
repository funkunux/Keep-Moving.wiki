### [索引](https://github.com/funkunux/Keep-Moving/wiki/Cpp#索引)
* [可变参数的宏定义](https://github.com/funkunux/Keep-Moving/wiki/Cpp#可变参数的宏定义)
* [Standard C++ Library reference](http://www.cplusplus.com/reference/)  
* [关于引用](https://github.com/funkunux/Keep-Moving/wiki/Cpp#关于引用)  
* [异常规格说明](https://github.com/funkunux/Keep-Moving/wiki/Cpp#异常规格说明)
* [模板(Templates)](https://github.com/funkunux/Keep-Moving/wiki/Cpp#模板templates)
* [使用容器存储类时需要定义无参构造器](https://github.com/funkunux/Keep-Moving/wiki/使用容器存储类时需要定义无参构造器)
* [[拷贝构造函数]]
* [[C++ 陷阱 - 构造器与析构器]]

---

## 可变参数的宏定义
```
#define debug(format, args...) printf("[%s:%u] " format, __FUNCTION__, __LINE__, ##args)
```
参考：[c语言宏定义，可变参数的使用](https://blog.csdn.net/acs713/article/details/6891888)

---

## 关于引用
```cpp
int num = 10;
int &ref = num;
```
可以理解为等价于：

```cpp
int num = 10;
int * const ref = &num;
```  

---

## 异常规格说明

1、异常规格说明的目的是为了让函数使用者知道该函数可能抛出的异常有哪些。
可以在函数的声明中列出这个函数可能抛掷的所有异常类型。
例如：

    void fun() throw(A，B，C，D);

2、若无异常接口声明，则此函数可以抛掷任何类型的异常。  
3、不抛掷任何类型异常的函数声明如下：

    void fun() throw();

---

## 模板(Templates)
在C++中，模板分为两类：函数模板和类模板。
* ### 函数模板( Function templates)  
模板(Templates)使得我们可以生成通用的函数，这些函数能够接受任意数据类型的参数，可返回任意类型的值，而不需要对所有可能的数据类型进行函数重载。这在一定程度上实现了宏（macro）的作用。它们的原型定义可以是下面两种中的任何一个：
```
template <class identifier> function_declaration;
template <typename identifier> function_declaration;
```
上面两种原型定义的不同之处在关键字**class** 或 **typename**的使用。它们实际是**完全等价**的，因为两种表达的意思和执行都一模一样。
例子如下：
```cpp
#include <iostream>

template <class T>          /* 注意：这里不能用分号结束，后面须接函数定义*/
T GetMax (T a, T b) {
    T result;
    result = (a>b)? a : b;
    return (result);
}

int main () {
    int i=5, j=6, k;
    long l=10, m=5, n;
    k=GetMax(i,j);              /* 方法一：根据参数自动获取T的类型 */
    n=GetMax<long>(l,m);        /* 方法二：根据<>里的类型对T进行限定 */
    cout << k << endl;
    cout << n << endl;
    return 0;
}
```
* ### 类模板(Class templates)
我们也可以定义类模板（class templates），使得一个类可以有基于通用类型的成员，而不需要在类生成的时候定义具体的数据类型，例如：
```cpp
template <class T>
class pair {
    T values [2];
public:
    pair (T first, T second) {
        values[0]=first;
        values[1]=second;
    }
};

```
上面我们定义的类可以用来存储两个任意类型的元素。例如，如果我们想要定义该类的一个对象，用来存储两个整型数据115 和 36 ，我们可以这样写：  

    pair<int> mypair(115, 36);  
我们同时可以用这个类来生成另一个对象用来存储任何其他类型数据，例如：

    pair<float> myfloats (3.0, 2.18);  
在上面的例子中，类的唯一一个成员函数已经被inline 定义。如果我们要在类之外定义它的一个成员函数，我们必须在每一函数前面加template <... >：
```cpp
#include <iostream>
template <class T> class pair {
     T value1, value2;
public:
    pair (T first, T second) {
        value1=first;
        value2=second;
    }
    T getmax ();
};

template <class T>
/* 注意：下面的pair后一定要跟模板参数<T>，否则编译会报：template<class T> XXX used without template parameters */
T pair<T>::getmax (){         
    T retval;
    retval = value1>value2? value1 : value2;
    return retval;
}

int main () {
    pair myobject (100, 75);
    cout << myobject.getmax();
    return 0;
}
```
关于模板的应用还有**模板特殊化(Template specialization)** 以及 **模板的参数值(Parameter values for templates)**，具体可参考博文：  
[C++ 高级篇（一）—— 模板(Templates)](https://blog.csdn.net/zqixiao_09/article/details/51474589)