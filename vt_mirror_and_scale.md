## 镜像与缩放教学

[video](https://imgcache.qq.com/tencentvideo_v1/playerv3/TPout.swf?max_age=86400&v=20161117&vid=y038643whqn&auto=0)

- `00'47s` `镜像`功能可将区域方块，根据指定中心点和方向对称复制
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Ctrl+左键`选中区域方块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Alt+左键`设置中心点
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击左侧属性框中的`镜像`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->选择`镜像的轴x y z`，即镜像方向
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`复制方式`默认为`复制`；若选择`不复制`，则只显示镜像后的区域方块，原始区域方块消失
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击`确定`，区域方块即被对称复制
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Ctrl+Z`可撤销操作
- `05'03s` `/circle 10`：创建半径为10的圆形 
- `06'08s` 通过开关，人物可沿`传送石`轨道滑行：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->搭建`传送石`轨道
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Ctrl+左键`选中`压力板`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击`编程`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Ctrl+左键`选中`传送石`轨道
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击`记忆学习`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->学习成功后，关闭左侧属性框，踩下`压力板`人物即沿`传送石`轨道滑行
- `02'28s` 在`传送石`下放置发光方块（萤石，灯等），人物走上`传送石`轨道，会自动向人走的方向滑行
- `03'03s` 人物可向相邻的相差一格高的`传送石`滑行
- `03'34s` `传送石`实例展示
  
### References
- 机关教学1
   - [video](https://imgcache.qq.com/tencentvideo_v1/playerv3/TPout.swf?max_age=86400&v=20161117&vid=o0383t3y3sq&auto=0)
- 机关教学2
   - [video](https://imgcache.qq.com/tencentvideo_v1/playerv3/TPout.swf?max_age=86400&v=20161117&vid=k0384f8fcfg&auto=0)
- [记忆学习教学](vt_block_memory)
- [传送石教学论坛链接](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=71)






镜像命令行：
复制：/mirror x 区域坐标 to 对称轴上任一点坐标
不复制：/mirror -no_clone x 区域坐标 to 对称轴上任一点坐标