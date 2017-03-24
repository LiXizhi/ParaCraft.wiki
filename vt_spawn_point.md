## 出生点教学

[video](https://imgcache.qq.com/tencentvideo_v1/playerv3/TPout.swf?max_age=86400&v=20161117&vid=e0386mp766o&auto=0)

- `00'04s` `E键`-->`机关`-->`出生点` 上限:1 id:20002 
- `00'35s` `右键单击` `出生点`，点击`逻辑`，输入出生点命令：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`time -1`：时间为午夜
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`mode game`：游戏模式下
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/addrule Player AutoWalkupBlock false`：人物不可自动走上前方高于他一格的位置
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/speeddecay 10 10`：摩擦力。第一个10为地表摩擦力，第二个10为空气摩擦力
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/addrule Player JumpUpSpeed 5`：人物向上跳跃速度。系统默认值为6.5
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/music 5`：播放系统内部声音5
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/addrule Player CanJumpInAir false`：人物不能连跳
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/addrule Block CanPlace 190 87`：`拉杆` id:190 只能放在`萤石` id:87 上 
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/addrule Block CanPlace 105 23`：`按钮` id:105 只能放在`红色羊毛` id:23 上
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/clearbag`：清空背包 
- `08'50s` 连续音符可以以1为起点，音调比以0为起点的高
- `09'35s` 用`/midi`命令代替`音符盒`： 
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->/midi 1：c调do
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->/midi a1：a调do，音调低
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->/midi d1：d调do，音调高
- `10'13s` `唱片机`增加支持midi格式的音乐文件
  
### References
- [`/midi`命令参考手册](cmd_midi)
- [音乐教学](vt_music)
- [音符盒教学论坛链接](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=262)
  


- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`传送石`放置在目的地
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Ctrl+左键`选中`按钮`（或`压力板`）
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击左侧属性框中的`编程`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`左键单击`选中目的地的`传送石`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击`记忆学习`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->学习成功后，关闭左侧属性框，点击`按钮`人物即被传送到`传送石`所在位置
- `01'36s` 通过开关，人物可沿`传送石`轨道滑行：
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