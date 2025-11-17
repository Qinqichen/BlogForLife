---
title: 查找第K小问题-分治思想
date: 2021-12-29 23:28:05
categories: 数据结构与算法
tags:
- 数据结构与算法
- 面试
- 分治
---

## 查找第K小问题-分治

选择问题（select problem）是指在n个元素的集合中，选出某个元素值大小在集合中处于第k位的元素，即所谓的求第k小元素问题(kth-smallest)。 

当k=1时，是求最小元素；而当k=n时，就是求最大元素；当k=(n+1)/2时，称为中位数。

<!-- more -->

### 一、分治法

假定经过一趟划分后，长度为n的原表被分成左右两个子表，其中，长度为p的左子表包括主元及其左边的元素，右子表包括主元右边的元素。那么：

- 若k=p，则主元即为第k小元素；
- 若k<p ，第k小元素必定在左子表中，需求解的子问题成为在左子表中求第k小元素；
- 若k>p，则第k小元素必定在右子表中，需求解的子问题成为在右子表中求第k-p小元素。

```c
int SearchK(int A[], int left ,int right , int k){
    if(left > right )
        return -1 ;
    int i = Partition(A,left,right);
    int p = i - left + 1
    if( p == k )
        return A[k];
    if( k < p ){
        return SearchK(A,left,p,k);
    }else{
        return SearchK(A,p+1,right,k-p);
    }
    
}
int Partition(int A[], int left ,int right){
    int priot = A[left] ;
    int i = left , j = right ;
    while(i < j ){
        while( A[j] > priot){
            j-- ;
        }
        A[i] = A[j] ;
        while( A[i] < priot ){
            i++ ;
        }
        A[j] = A[i] ;
    }
    A[i] = priot ;
    return i ;
}
```

时间复杂度：O(n)  				最坏情况下：O(n^2)

### 二、分治法的进一步加深

<img src="https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112292327556.png" alt="image-20211226213017613" style="zoom:80%;" />

对n个元素进行分组，M序列是由每组的中位数组成。中间粉色的就是m*

<img src="https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112292328520.png" alt="image-20211226213223263" style="zoom:80%;" />

通过与m*进行比较，将所有元素划分为四个区域。

A、D中的元素分别与m*进行比较，将元素分别划到B、C集合中。

<img src="https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112292327781.png" alt="image-20211226213527422" style="zoom:80%;" />

如上图所示，最后将元素分成两个集合，并以m*作为划分点。

<img src="https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112292327743.png" alt="image-20211226213722007" style="zoom:80%;" />

```c
int SelectK(int S[], int k){
    
}
```

