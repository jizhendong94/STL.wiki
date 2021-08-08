# 6.3 数值算法

```C++
int ia[5]={1,2,3,4,5};
vector<int> iv(ia,ia+5);
```

## 6.3.1 accumulate
算法accumulate用来计算init和区间[first,last)内所有元素的和，注意，你一定要提供一个初始值init，这样做的原因是当区间为空区间时仍然能获得一个明确的定义。
如果想要过去区间[first,last)内的总和，应该将init设置为0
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

## 6.3.2  inner_product 
```C++
    cout<<inner_product(iv.begin(),iv.end(),iv.begin(),10)<<endl;
    //65 10 + 1*1 + 2*2 + 3*3 + 4*4 + 5*5 
    cout<<inner_product(iv.begin(),iv.end(),iv.begin(),10,minus<int>(),plus<int>())<<endl;
    //-20 10 - 1+1 - 2+2 - 3+3 - 4+4 - 5+5 
``` 

