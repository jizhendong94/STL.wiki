# 6.3 数值算法

```C++
int ia[5]={1,2,3,4,5};
vector<int> iv(ia,ia+5);

ostream_iterator<int> oite(cout," "); //输出工具，目前把他理解为一个绑定到屏幕的迭代器。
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
算法inner_product能够计算[first1,last1) 和[first2,first2+(last1-first1))的一般内积，要提供初始值，当区间为空时，仍然能获得一个明确的结果。
第一个版本会将两个区间的内积结果加上init。
```C++
    cout<<inner_product(iv.begin(),iv.end(),iv.begin(),10)<<endl;
    //65 10 + 1*1 + 2*2 + 3*3 + 4*4 + 5*5 
    cout<<inner_product(iv.begin(),iv.end(),iv.begin(),10,minus<int>(),plus<int>())<<endl;
    //-20 10 - 1+1 - 2+2 - 3+3 - 4+4 - 5+5 
``` 
版本1
```C++
template<class InputIterator1,class InputIterator2,class T>
T inner_product(InputIterator1 first1,InputIterator1 last1,InputIterator first2,T init){
    //以第一个序列之元素为依据，将两个序列都走一遍
    for(; first1 != last1; ++first1,++first2)
        init = init + (*first1 * *first2); //执行连个序列的一般内积
    return init;
}

版本2
```C++
template<class InputIterator1,class InputIterator2,class T,class BinaryOperation1,class BinaryOperation2>
T inner_product(InputIterator1 first1,InputIterator1 last1,InputIterator2 first2,T init,BinaryOperation1 binary_op1,BinaryOperation2 binary_op2){
    //以第一个序列元素为依据，将两个序列都走一遍
    for( ; first1 != last1; ++first1,++first2)                                         
        init = binary_op1(init,binary_op2(*first1,*first2));
    return init;
}

## 6.3.3 partial_sum
算法partial_sum用来计算局部总和，他会将*first赋值给*result ,将*first 和 *(first+1) 的和赋值给*(result+1) ,

```C++
    partial_sum(iv.begin(),iv.end(),oite);
    // 1 3 6 10 15 第n个元素是前n个旧元素的相加总计
    
    partial_sum(iv.begin(),iv.end(),oite,minus<int>());
    //1 -1 -4 -8 -13 第n个元素是前n个旧元素的运算总计
```

版本1 
```C++
template<class InputIterator,class OutputInterator>
OutputInterator partial_sum(InputIterator first,InputIterator last,OutputIterator result)
{
    if(first == last) return result;
    *result = *first;
    return _partial_sum(first,last,result,value_type(first));
}
template<class InputIterator,class OutputInterator,class T>
OutputInterator _partial_sum(InputIterator first,InputIterator last,OutputIterator result,T*){
    T value = *first;
    while(++first != last){
        value = value + *first;
        *++result = value;
    }
    return ++result;
}

```

版本2
```C++
template<class InputIterator,class OutputIterator,class BinaryOperation>
OutputItrator partial_sum(InputIterator first,InputIterator last,OutputItrator result,BinaryOperation binary_op){
    if(first == last) return result;
    *result = *first
    return _patial_sum(first,last,result,value_type(first),binary_op);
}

template<class InputIterator,class OutputInterator,class T,class BinaryOperation>
OutputIterator _patial_sum(InputIterator first,InputIterator last,OutputIterator result,T*,BinaryOperation binary_op){
    T value = *first;
    while(++first != last){
        value = binary_op(value,*first);
        *++result = value;
    }   
    return ++result;
}

```

## 6.3.4 power
这个算法由SGI专属，并不在stl的标准之列，用来计算某数的n幂次方
```C++
    cout<< power(10,3) <<endl;  //1000 10*10*10
    cout<< power(10,3,plus<int>()) <<endl; // 3-  10+10+10
```

#6.3.5 iota

```C++
    int n = 3;
    iota(iv.begin(),iv.end(),n);   //在指定区间填入n n+1 n+2 ....
    for(int i=0;i<iv.size();i++)
        cout<<iv[i]<<" ";   // 3 4 5 6 7 

``` 
版本1
```C++
//在区间填入value,value+1,value+2,value+3;
template<class ForwardIterator first,ForwardIterator last,T value>
void iota(ForwardIterator first,ForwardIterator last,T value){
    while(first != last) *first++ = value++;
}

```

# 6.4 基本算法

```C++
template<class T>
struct display{
    void operator()(const T&x ) const{
        cout << x << ' ';
    }   
};

    int ia[9] = {0,1,2,3,4,5,6,7,8};
    vector<int> iv1(ia,ia+5);
    vector<int> iv2(ia,ia+9);
```

## 6.4.1 mismatch
用来比较两个序列，指出两者之间的第一个不匹配的点，返回一堆迭代器，分别指向两虚列中的不匹配点，如果两虚列的所有对应元素都匹配，返回的是两虚列各自的last迭代器。缺省情况下是以equality操作符来比较元素，但是第二个版本允许用户指定比较操作。如果第二个序列元素的个数比第一个序列多，多出的元素忽略不计，如果第二个序列比第一个序列的元素少，会发生未可预期的行为。

```C++
    //{0,1,2,3,4} vs {0,1,2,3,4,5,6,7,8}
    cout<< *(mismatch(iv1.begin(),iv1.end(),iv2.begin()).first)<<endl;  // ?
    cout<< *(mismatch(iv1.begin(),iv1.end(),iv2.begin()).second)<<endl;  // 5
// 其中第一个迭代器指向第一区间的不匹配点，第二个迭代器指向第二区间的不匹配点。上述写法很危险，应该先判断迭代器是否不等于容器的end(),才可以做输出的操作

```

版本1
```C++
template<class InputIterator1,class InputIterator2>
pair<InputIterator1,InputIterator2> mismatch(InputIterator1 first1,InputIterator1 last1,InputIterator first2){
    while(first1 != last1 && *first1 == *first2){
        ++first1;
        ++first2;
    }
    return pair<InputItrator1,InputIterator2>(first1,first2);
}

```

版本2
```C++
template<class InputIterator1,class InputIterator2,class BinaryPredicate>
pair<InputIterator1,InputIterator2>mismatch(InputIterator1 first1,InputIterator1 last1,InputIterator2,first2
                                            BinaryPredicate binary_pred
                                                ){  
    while(first1 != last1 && binary_pre(*first1,*first2)){
        ++first1;
        ++first2;
    }
    return pair<InputIterator1,InputIterator2>(first1,first2);
}

```

## 6.4.2 equal
如果两个序列在[first,last)区间内相等，equal返回true,如果第二列的元素较多，则多出来的元素不予考虑，因此，如果我们希望保证两个序列的元素完全相等，必须先判断其元素的个数是否相等。

```C++
if(vec1.size() == vec2.size() && equal(vec1.begin(),vec1.end(),vec2.begin()))
或是使用容器提供的equality操作符，例如vec1 == vec2 ，如果第二序列的元素比第一个序列的元素少，这个算法会超越序列的尾端，造成不可预测的结果。
```

```C++
    //如果两个序列在[first,last)区间内相等，equal()返回true
    //如果第二个序列元素较多，多出来的元素不考虑
    cout<< equal(iv1.begin(),iv1.end(),iv2.begin())<<endl;  //true  
    cout<< equal(iv1.begin(),iv1.end(),&ia[3])<<endl;       //false   {0,1,2,3} 不等于{3,4,5，6，7}
    cout<< equal(iv1.begin(),iv1.end(),&ia[3],less<int>())<<endl;   //true   {0,1,2,3,4} 小于 {3,4,5,6,7}
    
```
版本1
```C++
template<class InputIterator1,class InputIterator2>
inline bool equal(InputIterator1 first1,InputIterator1 last1,InputIterator2 first2){
   for(;first1 != last1;++first1,++first2){
        if(*first1 != *first2)
           return false;
    }
    return true;
}
```
版本2
````C++
template<class InputIterator1,class InputIterator2,class BinaryPredicate>
inline bool equal(InputIterator1 first1,InputIterator1 last1,InputIterator2 first2,BinaryPredicate binary_pred){
    for(;first1 != last1;++first1,++first1){
        if(!binary_pred(*first1,*first2))
            return false;
    }           
    return true;
}

````

## 6.4.3 fill 

fill 将[first,last)内所有元素该填新的值
fill_n 将[first,last)内的前n个元素该填新的值

```C++
    fill(iv1.begin(),iv1.end(),9);  //区间内全部填9
    for_each(iv1.begin(),iv1.end(),display<int>());  // 9 9 9 9 9 

    fill_n(iv1.begin(),3,7);     //从迭代器指定位置开始，填3个7  
    for_each(iv1.begin(),iv1.end(),display<int>());  // 7 7 7 9 9 
```

```C++
template<class ForwardIterator,class T>
void fill(ForwardIterator first,ForwardIterator last,const T& value){
    for(; first != last; ++first)
        *first = value;
}

template<class OutputIterator,class Size,class T>
OutputIterator fill_n(OutputIterator first,Size n,const T& value){
    for(;n > 0 ; --n, ++first)
        *first = value;
    return first;
}

```
fill_n每次迭代进行的是覆写操作，座椅一旦操作区间超越了容器的大小，就会造成不可预知的后果，解决的办法之一，利用inserter()产生一个具有插入(insert)而非覆写的(overwrite)的能力的迭代器，inserter()可产生一个用来修饰迭代器的配接器，具体用法如下：
```C++
    int ib[3]={0,1,2};
    vector<int>ivb(ib,ib+3);
    fill_n(inserter(ivb,ivb.begin()),5,7);  // 7 7 7 7 7 0 1 2 
    for_each(ivb.begin(),ivb.end(),display<int>());
```

## 6.4.5 iter_swap
将两个ForwardIterators所指的对象对调，

```C++
    //v1 : { 7 7 7 9 9 }
    vector<int>::iterator ite1 = iv1.begin(); // ite1 指向 7
    vector<int>::iterator ite2 = ite1;

    advance(ite2,3); //ite2 向后移动3个单位 指向9  
    iter_swap(ite1,ite2); //将两个迭代器所指的元素对调
    cout<< *ite1 << " " << *ite2 << endl; // 9 7 
    for_each(iv1.begin(),iv1.end(),display<int>());  // 9 7 7 7 9 
```
```C++
template<class ForwardIterator1,class ForwardIterator2>
inline void iter_swap(ForwardIterator1 a,ForwardIterator2 b){
    _iter_swap(a,b,value_type(a));
}

template<class ForwardIterator1,class ForwardIterator2,class T>
inline void _iter_swap(ForwardIterator1 a,ForwardIterator2 b,T*){
    T tmp = *a;
    *a = *b;
    *b = tmp;
}

```
iter_swap() 是迭代器之value_type 排上用场的一个好例子，该函数必须知道迭代器的value_type，才能够据此声明一个对象，用来暂时存放迭代器所指的对象。为此，上述代码特别设计了一个双层结构，第一层调用第二层，并且多出了一个额外的参数value_type(a),这样一来，第二层就由value_type可以用了，乍看一下你会觉得这个额外的参数在调用段和接收端的类型
感到诧异，调用端是value_type(a),接收端却是T*，只要找出value_type的定义看看，就不奇怪了。

```C++
template<class Iterator>
inline typename iterator_traits<Iterator>::value_type*
value_type(const Iterator&){
    return static_cast<typename iterator_traits<Iterator>::value_type*>(0);
}
//这种双层结构在SGI的源代码中十分普遍，但却并非必要，可以直接这么写

template<class ForwardIterator1,class ForwardIterator2>
inline void iter_swap(ForwardIterator1 a,ForwardIterator2 b){
    //_iter_swap(a,b,value_type(a));
    typename iterator_tarits<ForwardIterator1>::value_type tmp = *a;
    *a = *b;
    *b = tmp;
}
```

## 6.4.6 lexicographical_compare

以字典排列方式对两个序列[first1,last1),[first2,last2)进行比较，比较操作针对两个序列中对应位置上的元素进行，并持续到
```C++
template<class InputIterator1,class InputIterator2>
bool lexicographical_compare(InputIterator1 first1,InputIterator1 last1,InputIterator2 first2,InputIterator2 last2){
        
    for(;first1 != last1 && first2 != last2; ++first1,++first2){
        if(*first1 < *first2)
            return true;
        if(*first1 > *first2)
            return false;
    }   
    return first1==last1 && first2 != last2;
}

template<class InputIterator1,class InputIterator2,class Compare>
bool lexicographical_compare(InputIterator1 first1,InputIterator1 last1,InputIterator2 first2,InputIterator2 last2,Compare comp){
    for(;first1 != last1 && first2 != last2; ++first1,++first2){
        if(comp(*first1,*first2))
            return true;
        if(comp(*first2,*first1))
            return false;
    }   
    return first1 == last1 && first2 != last2;
}

```


