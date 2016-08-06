## 批量编辑命令教学

### 批量编辑命令教学

[video](http://static.video.qq.com/TPout.swf?vid=v031640n3i6)

- `00'08s` `Shift+Alt+右键`：批量换色
- `00'58s` `/replace -all 原id 新id 半径`：替换大量不连接的相同方块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/replace -all 23 87 50`：在半径50的范围内，将23红色羊毛换成87萤石
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/replace -all 86 92 50`：在半径50的范围内，将86橡树叶换成92樱花
- `03'53s` 大面积表层填充，修复地表：`/fill`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->黄框选中想要的方块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Ctrl+左键`选取边缘
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->输入`/fill`命令，使用手中方块填充
- `05'45s` 删除当前人物高度以下的地形，修整地图边界：`/del -below 半径`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->慎用，命令不可逆。建议提前复制世界
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/del -below 30`：将人物下方，半径30以内的所有方块删除
- `08'00s` 删除大量水：`/setblock 区域坐标 0/id`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`F3键`-->`Ctrl+左键`选取区域-->`Ctrl+T`复制区域坐标
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock 20423 59 19384 (15 4 31) 0`：删除区域内所有水
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock 20423 59 19384 (15 4 31) 62`：将区域内所有方块替换为草方块
- `10'13s` `Alt+左键`：吸取材质

#### References
- [`/fill`命令参考手册](cmd_fill)
- [`/replace`命令参考手册](cmd_replace)
- [`/del`命令参考手册](cmd_del)
- [`/setblock`命令参考手册](cmd_setblock)
- [批量编辑命令论坛链接](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=75)