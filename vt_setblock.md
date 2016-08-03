## Setblock命令教学

### Setblock命令教学

[video](http://static.video.qq.com/TPout.swf?vid=l0317vwnej9)

- `00'16s` `/setblock x y z id`：在指定位置生成和消除方块：
- `00'49s` 绝对坐标：`F3键`-->`Ctrl+左键`选取区域/鼠标移至单块位置-->`Ctrl+T`复制绝对坐标
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock 19260 63 19134 (2 0 1) 27`：在该区域生成黄色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock 19263 64 19136 23`：在该位置生成红色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock x y z 0`：在绝对位置消除方块
- `06'14s` 相对坐标：`F3键`-->`右键单击`命令方块-->`Ctrl+左键`选取区域/鼠标移至单块位置-->`Ctrl+R`复制相对坐标（相对于命令方块）
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~-3 ~-1 ~1 (2 0 1) 27`：在相对区域生成黄色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~0 ~0 ~3 23`：在相对位置生成红色羊毛
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/setblock ~x ~y ~z 0`：在相对位置消除方块 
  
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`06'14s` 相对坐标： 

- `00'34s` `Esc键`-->点击世界名-->进入世界目录-->放入所需图片a.jpg
- `01'17s` `右键单击`相册-->输入图片名a.jpg

## Tip命令教学

### Tip命令教学

[video](http://static.video.qq.com/TPout.swf?vid=d03176m9zfl)

- `00'02s` 用`/tip`提示命令实现倒计时显示：3, 2, 1, Start! `/t 1 /tip 3`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`00'23s` 多行显示：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /tip 3`：第1秒显示`3`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~1 /tip 2`：过1秒显示`2`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~1 /tip 1`：过1秒显示`1`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~1 /tip Start!`：过1秒显示`Start!`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~2 /tip`：显示结束
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`02'18s` 单行替换`/tip -a`：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /tip -a 3`：第1秒显示`3`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~1 /tip -a 2`：过1秒替换显示`2`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~1 /tip -a 1`：过1秒替换显示`1`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~1 /tip -a Start!`：过1秒替换显示`Start!`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~2 /tip -a`：过2秒显示结束
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`04'06s` 同时显示`/tip -b`：在`/tip -a`的基础上添加
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /tip -b this is a game`：第1秒同时显示`this is a game`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~0.1 /tip -b`：过0.1秒显示结束   

#### References
- [Tip](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=99)


创意空间setblock命令教学：
setblock可以生成和消除方块，分成绝对坐标和相对坐标，命令行：/setblock x y z ID （朝向）






#### References
- [Setblock](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=77)