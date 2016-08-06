## Compareblocks命令教学

### Compareblocks命令教学

[video](http://static.video.qq.com/TPout.swf?vid=j0316i5ks93)

- `00'02s` `/compareblocks 区域坐标1 to 区域坐标2`：比较2个区域内的所有方块是否一致，若一致继续执行后面命令，主要用来制作密码机关。完整机关举例：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`01'11s` 创建正确的密码墙
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`01'46s` 创建命令方块和三本命令书
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`01'54s` `/t 2 /activate`：在第2秒激活命令方块本身，执行命令方块中所有命令，形成每隔2秒激活本身并执行命令的循环，保持激活的状态
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`02'56s` `/compareblocks 18750 2 18856 (0 2 2) to 18750 2 18852 (0 2 2)`：比较2个密码墙是否一致，若一致继续执行后面命令
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`04'07s` `/setblock 18731 2 18861 (0 1 0) 0`：在指定区域消除方块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`04'38s` `/t`：让所有与时间有关的命令停止
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`05'12s` 用红石线连接正确的拉杆和命令方块
- `06'20s` `/compareblocks 19298 64 19161 (2 2 0) to 19292 64 19161 (2 2 0)`：比较这2个区域是否一致
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`04'38s` `/tip ding`：若一致显示`ding`
- `08'08s` 红石电路密码墙对比举例讲解

#### References
- [`/compareblocks`命令参考手册](cmd_compareblocks)
- [`/compareblocks`命令论坛链接](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=125)
