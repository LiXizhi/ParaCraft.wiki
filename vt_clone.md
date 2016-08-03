## Clone命令教学

### Clone命令教学

[video](http://static.video.qq.com/TPout.swf?vid=r0317hrgzk8)

- `00'12s` `E键`-->`装饰`-->相册 id:218
- `00'34s` `Esc键`-->点击世界名-->进入世界目录-->放入所需图片a.jpg
- `01'17s` `右键单击`相册-->输入图片名a.jpg


将一个区域的所有方块复制到另一个位置（命令行：/clone 区域坐标 to x y z）

- `00'16s` `/setblock x y z id`：在指定位置生成和消除方块
- `00'49s` 绝对坐标：`F3键`-->`Ctrl+左键`选取区域/鼠标移至单块位置-->`Ctrl+T`复制绝对坐标
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock 19260 63 19134 (2 0 1) 27`：在该区域生成黄色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock 19263 64 19136 23`：在该位置生成红色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock x y z 0`：在绝对位置消除方块
- `06'14s` 相对坐标：`F3键`-->`右键单击`命令方块-->`Ctrl+左键`选取区域/鼠标移至单块位置-->`Ctrl+R`复制相对坐标（相对于命令方块）
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~-3 ~-1 ~1 (2 0 1) 27`：在相对区域生成黄色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~0 ~0 ~3 23`：在相对位置生成红色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~x ~y ~z 0`：在相对位置消除方块 
- `11'05s` `/setblock x y z id 朝向[1-6]`：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~0 ~1 ~3 100 3`：生成指定方向的火把
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~0 ~1 ~2 188 3`：生成指定方向的楼梯






#### References
- [Clone](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=122)