在C++中，类的构造器和析构器调用时机分别为类最初的实例化以及类的生命周期结束。这听起来不难理解，但是，即使是如此简单的东西，也埋藏着许多陷阱。

---

# 1、构造器陷阱
在C++中，当我们创建一个类时，如果没有定义该类的构造器，那么编译器会默认为这个类生成一个无参构造器。但一旦我们为这个类定义了一个有参构造器，那么编译器就不再会为这个类生成默认的无参构造器。那这样会造成什么影响呢？我们来看下面这个例子：  
```
class A
{
public:
    A(int num)
    {
        cout << "Do nothing..." << endl;
    }
};

vector<A> a[10];
```
这段代码中，我们定义了一个类，这个类有一个带参构造器，所以当我们编译这段代码的时候，编译器不会为类A生成默认无参构造器，导致最后一行代码的编译出错。因为最后一行代码中，由于定义了容量为10的A类容器，在构造vector的时候会调用A类的无参构造器进行构造，并填充到a数组中去，但又因为A类没有无参构造器，所以就会编译失败。

# 2、析构器陷阱
可能有人会说：构造器那个例子根本不能算是陷阱，因为编译器会报错。真正的陷阱应该是连编译器都无法防住的。

那我们就来看下面这一段代码：
```
#include <iostream>
using namespace std;

class A
{
private:
    string *str;
public:
    A(){}
    A(const char *msg)
    {
        cout << "constructing..." << endl;
        str = new string(msg);
    }
    ~A()
    {
        cout << "disconstructing..." << endl;
        delete str;
    }
    string getStr()
    {
        return *str;
    }
};

int main()
{
    A a;
    a = A("hello~");
    cout << a.getStr() << endl;
    cout << "done!" << endl;
}
```
这段程序能够正常编译通过，大家猜程序运行到最后会输出什么？其实这个程序并不会跑完，因为当它运行到 `cout << a.getStr() << endl;` 这一行时就挂了。输出如下：
```
constructing...
disconstructing...
terminate called after throwing an instance of 'std::logic_error'
  what():  basic_string::_M_construct null not valid
已放弃 (核心已转储)
```
这个是因为 `a = A("hello~");` 这一行中，编译器会使用一个临时变量来存放 `A("hello~")` 实例化出来的对象，然后再将这个临时变量赋值给 `a` ，这个赋值过程其实就是将临时变量里的每一个属性值都赋值给 `a` 中对应的属性，在这里，我们只有 `str` 这一个属性，所以就将临时变量里的 `str` 指针赋值给了 `a.str`，接着这个临时变量的生命周期就结束了，于是就会调用对应的析构器进行析构。而由于析构器将 `str` 指针所指的空间给释放掉了，所以 `a.str` 所指向的空间也同时被释放了。所以最后在访问这个空间的时候程序就异常退出了。

那么要怎样才能避免这种情况呢？其实很简单，我们把`main`函数里的代码改为下面的形式就行了：
```
int main()
{
    A *a;
    a = new A("hello~");
    cout << a->getStr() << endl;
    delete a;
    cout << "done!" << endl;
}
```
或者
```
int main()
{
    A a("hello~");
    cout << a.getStr() << endl;
    cout << "done!" << endl;
}
```