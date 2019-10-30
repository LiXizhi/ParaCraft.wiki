<!-- BEGIN_AUTOGEN: do NOT edit in this block -->

**item: `代码方块`**

> * **name: ** CodeBlock
> * **id: `219`**

<!-- END_AUTOGEN-->
## 代码方块

问题1： 计算机游戏是由什么组成的？

## 编程的发展

- 面向函数的编程
- 面向对象的编程
- what is Next?

问题2：人类大脑如果也看成计算机，是一种什么样的编程模式？

## 《面向动画的编程》

```
游戏 = 动画 + 编程
```
如果代码所做的事情只有
1. 相似匹配或感知
1. 选择播放记忆库中的一个动画的时间起点,并形成新的记忆

在Paracraft中
- 一段记忆时间序列：电影方块
- 相似匹配+时间起点的选择：代码方块和记忆方块


![](https://api.keepwork.com/git/gitlab_rls_lixizhi/keepworkdatasource/raw/master/lixizhi_images/f8dbb310-6d4c-11e8-b6ed-abbdf7057082image.png)

### 代码方块 + 电影方块

- 用代码控制电影方块中角色的动画起始时间
- 多个代码方块可共享一个电影方块
- 相邻的代码方块总是一起被激活的
- 全部是并行执行,自动限制每帧代码行数
- 重复事件会自动终止前面没有完整的事件
- 

