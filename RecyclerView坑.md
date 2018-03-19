# 问题一 删除item
## 描述
删除一条数据
```
mDatas.remove(position);
notifyItemRemoved(position);
```  
点击删除位置以后的item时间崩溃

## 原因
当我们调用itemremoved的时候，数组刷新了，item数据没有刷新，删除了item0，之后的数据后面的数字应该集体减1，但是没有减，之后的position没有减，而数组长度却减了1，所以出现了崩溃和数据错乱，这就是问题所在。

## 解决
1. 可以直接调用notifyDataSetChanged，而不调用itemremoved方法，这就相当于对适配器重新绑定了一次数据。不会出现notifyItemRemoved的动画效果
2. ```mDatas.remove(position);notifyItemRemoved(position);notifyItemRangeChanged(position,mDatas.size());```