# 1 概述
STL一共提供了四种与set相关的算法，分别是并集(union),交集(intersection),差集(difference),对称差集(symmetric difference).四个算法接受的set必须是有序区间，元素值可以重复，换句话说，他们可以接受的STL的set/multiset容器作为输入区间。要使用他们，必须包含<algorithm>

```C++
    int ia1[6]={1,3,5,7,9,11};
    int ia2[7]={1,1,2,3,5,8,13};

    multiset<int>s1(ia1,ia1+6);
    multiset<int>s2(ia2,ia2+7);

    for_each(s1.begin(),s1.end(),display<int>());
    cout<<endl;
    for_each(s2.begin(),s2.end(),display<int>());
    cout<<endl;

    multiset<int>::iterator first1 = s1.begin();
    multiset<int>::iterator last1 = s1.end();
    multiset<int>::iterator first2 = s2.begin();
    multiset<int>::iterator last2 = s2.end();

    cout<< " Union of S1 and S2 :"; 
    set_union(first1,last1,first2,last2,ostream_iterator<int>(cout," ")); // Union of S1 and S2 :1 1 2 3 5 7 8 9 11 13 
    cout<< endl;

    first1 = s1.begin();
    first2 = s2.begin();
    cout<<"Intersection of S1 and S2: ";
    set_intersection(first1,last1,first2,last2,ostream_iterator<int>(cout," ")); //Intersection of S1 and S2: 1 3 5 
    cout<< endl;

    first1 = s1.begin();
    first2 = s2.begin();
    cout<<"difference of s1 and s2 (S1-S2):  ";
    set_difference(first1,last1,first2,last2,ostream_iterator<int>(cout," ")); //difference of s1 and s2 (S1-S2):  7 9 11
    cout<<endl;

    first1 = s1.begin();
    first2 = s2.begin();
    cout<<"symmetric difference of s1 and s2 : ";
    set_symmetric_difference(first1,last1,first2,last2,ostream_iterator<int>(cout," "));//symmetric difference of s1 and s2 : 1 2 7 8 9 11 13
    cout<<endl;


    first1 = s2.begin();
    last1 = s2.end();
    first2 = s1.begin();
    last2 = s1.end();
    cout<<"difference of s2 and s1(s2-s1):  ";
    set_difference(first1,last1,first2,last2,ostream_iterator<int>(cout," "));//difference of s2 and s1(s2-s1):  1 2 8 13
    cout<<endl;
    return 0;


```
## 1.1 set_union

set_union可构造S1,S2只并集。

版本1 
```C++
template<class InputIterator1,class InputIterator2,class OutputIterator>
OutputIterator set_union(InputIterator1 first1,InputIterator1 last1,
        InputIterator2 first2,InputIterator2 last2,
        OutputIterator result){

    while(first1 != last1 && first2 != last2){
        if(*first1 < *first2){
            *result = *first1;
            ++first1;
        }else if(*first2 < *first1){
            *result = *first2;
            first2++;
        }else{
            *result = *first1;
            ++first1;
            ++first2;
        }
        ++result;
    }
    //此时[first1,last1)和[first2,last2)至少有一个是空白区间
    return copy(first2,last2,copy(first1,last1,result));
}

```

## 1.2 set_intersection
算法set_intersection可构造S1，S2之交集，

版本
```C++
template<class InputIterator1,class InputIterator2,class OutputIterator>
OutputIterator set_intersection(InputIterator1 first1,InputIterator1 last1,
        InputIterator2 first2,InputIterator2 last2,
        OutputIterator result){

    while(first1 != last1 && first2 != last2){
        if(*first1 < *first2)
            ++first1;
        else if(*first2 < *first1)
            ++first2;
        else{
            *result = *first1;
            ++first1;
            ++first2;
            ++result;
        }
        return result;
    }
}

```

## 1.3 set_difference
构造S1,S2之差集，此集合内含“出现在S1z中，但是不出现在S2中的每一个元素”

版本1 
```C++
template<class InputIterator1,class InputIterator2,class OutputIterator>
OutputIterator set_difference(InputIterator1 first1,InputIterator1 last1,
        InputIterator2 first2,InputIterator2 last2,
        OutputIterator result){
    while(first1 != last1 && first2 != last2){
        if(*first1 < *first2){
            *result = *first1;
            ++first1;
            ++result;
        }else if(*first2 < *first1){
            ++first2;
        }else{
            ++first1;
            ++first2;
        }
        
    }
    return copy(first1,last1,result);

}

```

## 1.4 set_symmetric_difference
构造S1,S2之对称差集，也就是说构造出集合(s1-s2)U(s2-s1),
```C++
template<class InputIterator1,class InputIterator2,class OutputIterator>
OutputIterator set_symmetric_difference(InputIterator1 first1,InputIterator1 last1,
        InputIterator2 first2,InputIterator2 last2,
        OutputIterator result){
    while(first1 != last1 && first2 != last2){
        if(*first1 < *first2){
            *result = *first1;
            ++first1;
            ++result;
        }else if(*first2 < *first1){
            *result = *first2;
            ++first2;
            ++result;
        }else{
            ++first1;
            ++first2;
        }
    }
    return copy(first2,last2,copy(first1,last1,result));

}

```
