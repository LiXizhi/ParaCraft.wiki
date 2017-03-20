## 音乐教学

[video](https://imgcache.qq.com/tencentvideo_v1/playerv3/TPout.swf?max_age=86400&v=20161117&vid=m0332tkf6q2&auto=0)

- `00'19s` `右键单击` `唱片机` id:217 -->输入内部声音：数字[1-6]-->`左键单击` `唱片机`播放音乐-->再次`左键单击` `唱片机`关闭音乐
- `00'55s` `右键单击` `命令方块`-->输入`/music 5`-->点击`按钮`播放音乐-->回车，输入`/music`，再次回车关闭音乐
- `01'46s` 在`命令方块`中通过时间命令来控制音乐：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /music 5`：第1秒播放内部声音5
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~3 /music`：过3秒音乐结束
- `02'41s` 在世界中使用自己的音乐，音乐文件要尽可能小：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将音乐文件放入世界文件夹下，即`[Paracraft安装目录]/worlds/DesignHouse/[世界目录]`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->在`唱片机`中输入`音乐文件名.ogg|mp3|wav`，文件名需为英文
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->在`命令方块`中输入：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /music 音乐文件名.ogg|mp3|wav`：第1秒播放音乐文件
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~10 /music`：过10秒音乐结束
  
### References
- [`/music`命令参考手册](cmd_music)
- [`/t`命令参考手册](cmd_t)
- [音乐教学论坛链接](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=61)
