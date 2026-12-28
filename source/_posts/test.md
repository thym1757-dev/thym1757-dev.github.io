---
title: 我的第一篇博客
tags:
  - DP
  - 算法竞赛
categories:
  - 算法学习
  - 动态规划
---

## 前言

测试一下我的个人博客。

<!-- more -->

## 数学公式测试

行内公式：$O(n\log n)$

组合数公式：

$$
\binom{n}{m}=\frac{n!}{m!(n-m)!}
$$

01 背包状态转移方程：

$$
dp_{i,j}=\max(dp_{i-1,j},dp_{i-1,j-w_i}+v_i)
$$

## 代码测试

```cpp
#include<iostream>
#include<algorithm>
using namespace std;
typedef long long ll;

const int N=100010;
ll dp[N];

int main()
{
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    {
        int w,v;
        cin>>w>>v;
        for(int j=m;j>=w;j--)
        dp[j]=max(dp[j],dp[j-w]+v);
    }
    cout<<dp[m]<<endl;
    return 0;
}
```

## 复杂度分析

- 时间复杂度：$O(nm)$
- 空间复杂度：$O(m)$