### [索引](https://github.com/funkunux/Keep-Moving/wiki/Cpp#索引)
* [关于引用](https://github.com/funkunux/Keep-Moving/wiki/Cpp#关于引用)  
* [异常规格说明](https://github.com/funkunux/Keep-Moving/wiki/Cpp#异常规格说明)
* [模板(Templates)](https://github.com/funkunux/Keep-Moving/wiki/Cpp##模板templates)
<br/>
<br/>  

## 关于引用
```
int num = 10;
int &ref = num
```
可以理解为等价于：

```
int num = 10;
int * const ref = &num;
```  
<br/>
<br/>  

## 异常规格说明

1、异常规格说明的目的是为了让函数使用者知道该函数可能抛出的异常有哪些。
可以在函数的声明中列出这个函数可能抛掷的所有异常类型。
例如：

    void fun() throw(A，B，C，D);

2、若无异常接口声明，则此函数可以抛掷任何类型的异常。  
3、不抛掷任何类型异常的函数声明如下：

    void fun() throw();
<br/>
<br/>  

## 模板(Templates)
在C++中，模板分为两类：函数模板和类模板。
### 函数模板( Function templates)  
模板(Templates)使得我们可以生成通用的函数，这些函数能够接受任意数据类型的参数，可返回任意类型的值，而不需要对所有可能的数据类型进行函数重载。这在一定程度上实现了宏（macro）的作用。它们的原型定义可以是下面两种中的任何一个：
```
template <class identifier> function_declaration;
template <typename identifier> function_declaration;
```
上面两种原型定义的不同之处在关键字class 或 typename的使用。它们实际是完全等价的，因为两种表达的意思和执行都一模一样。
