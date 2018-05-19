### [索引](https://github.com/funkunux/Keep-Moving/wiki/Cpp#索引)
* [关于引用](https://github.com/funkunux/Keep-Moving/wiki/Cpp#关于引用)  
* [异常规格说明](https://github.com/funkunux/Keep-Moving/wiki/Cpp#异常规格说明)
* [模板(Templates)](https://github.com/funkunux/Keep-Moving/wiki/Cpp#模板(Templates))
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
