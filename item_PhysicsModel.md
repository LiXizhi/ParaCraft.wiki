<!-- BEGIN_AUTOGEN: do NOT edit in this block -->

**item: `物理模型`**

| name | id | description |
|---|---|---|
| PhysicsModel | 22 | X |

<!-- END_AUTOGEN-->

### 物理模型
支持所有`ParaXModel(*.bmax, *.x, *.fbx, ...)` 目前模型中所有非透明的面都会认为有物理碰撞.

> 如果不希望有精确的多边形物理请使用[模型](item_BlockModel)


### 调试物理模型
使用命令`/show physics`可显示物理面（即绿色的多边形和法线），如下图所示。 

![image](https://cloud.githubusercontent.com/assets/94537/18075582/9b3c06dc-6ea8-11e6-948f-3d378298066b.png)

### 模型编辑
- 支持单轴任意大小统一放缩
- 支持Y轴旋转

![image](https://cloud.githubusercontent.com/assets/94537/18092503/1711ca52-6eff-11e6-9003-e0cb174e8196.png)