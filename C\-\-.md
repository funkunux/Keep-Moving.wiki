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