---
title: 关于pytorch中的一些函数的笔记
date: 2021-12-09 00:08:02
categories: 笔记
tags:
- pytorch
- 深度学习
- NLP
- 笔记
---

## 1.torch.mul / mm / matlmul / bmm 等区别

<!-- more -->

1、torch.mul(a, b)是矩阵a和b对应位相乘，a和b的维度必须相等，比如a的维度是(1, 2)，b的维度是(1, 2)，返回的仍是(1, 2)的矩阵；
 2、torch.mm(a, b)是矩阵a和b矩阵相乘，比如a的维度是(1, 2)，b的维度是(2, 3)，返回的就是(1, 3)的矩阵。

3.torch.bmm()强制规定维度和大小相同，torch.bmm()是tensor中的一个相乘操作，类似于矩阵中的A*B。

4.torch.matmul()没有强制规定维度和大小，可以用利用广播机制进行不同维度的相乘操作

当进行操作的两个tensor都是3D时，两者等同。

当输入是都是二维时，就是普通的矩阵乘法，和tensor.mm函数用法相同。
![在这里插入图片描述](https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112090108046.png)

当输入有多维时，把多出的一维作为batch提出来，其他部分做矩阵乘法。
![在这里插入图片描述](https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112090108511.png)。

下面看一个两个都是3维的例子。
![在这里插入图片描述](https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112090108748.png)。

将b的第0维1broadcast成2提出来，后两维做矩阵乘法即可。
再看一个复杂一点的，是官网的例子。
![在这里插入图片描述](https://raw.githubusercontent.com/Qinqichen/imgStoreGitHub/main/img/202112090108901.png)。

## 2.random.shuffle函数

在设置好batch后，需要随机抽取，那么可以对数据总量进行获取，并生成一个list，通过random.shuffle(list) 打乱序号，以进行随机抽取

random.shuffle(list ): 功能就是打乱list中元素的顺序

```python
def data_iter(batch_size,features,labels):
  num_examples = len(features)
  indices = list(range(num_examples))
  random.shuffle(indices)
  for i in range(0,num_examples , batch_size):
    batch_indices = torch.tensor(indices[i:min(i+batch_size,num_examples - i * batch_size)])

    yield features[batch_indices] , labels[batch_indices]
```











###### 参考文章

[torch.mul() 、 torch.mm() 及torch.matmul()的区别](https://www.jianshu.com/p/e277f7fc67b3)

[torch.matmul()用法介绍](https://blog.csdn.net/qsmx666/article/details/105783610)