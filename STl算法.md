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