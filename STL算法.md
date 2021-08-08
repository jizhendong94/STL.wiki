# 6.3 数值算法

```C++
int ia[5]={1,2,3,4,5};
vector<int> iv(ia,ia+5);
```

## 6.3.1 accumulate

```C++
cout<<accumulate(iv.begin(),iv.end(),0)<<endl;
//15 0 + 1 + 2 + 3 + 4 + 5
cout<<accumulate(iv.begin(),iv.end(),0,minus<int>())<<endl;
//-15 0 - 1 - 2 - 3 - 4 - 5
```

版本1 
```C++

template<class InputIterator, class T>
T accumulate(InputIterator first, InputIterator last, T init){
    for(;first!=last;++first)
        init = init + *first;  //将每个元素的值累加到初值init上去
    return init;
}
```
版本2
```C++
template<class InputIterator,class T,class BinaryOperation>
T accumulate(InputIterator first,InputIterator last,T int,BinaryOperation binary_op){
    for( ; first != last; ++first)
        init = binary_op(init,*first); //对每一个元素执行一次二元操作
    return init;
}
```