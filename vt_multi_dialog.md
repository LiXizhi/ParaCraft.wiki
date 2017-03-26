## 多次对话和交易教学

[video](https://imgcache.qq.com/tencentvideo_v1/playerv3/TPout.swf?max_age=86400&v=20161117&vid=j0381ilcxtm&auto=0)

- `00'02s` 通过改变主角背包中物品A和物品B的数量，实现多次对话：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`右键单击` `命令方块`，放入2个物品A
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`E键`-->`机关`-->`命令行`书
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`右键单击` `命令行`书1-->`编辑`对话：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /text NPC说：请将2个物品A换成2个物品B`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 5 /text 主角说：好的`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击`保存`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`命令行`书1放在`命令方块`中物品A的后面：当主角背包中物品A的数量≥2，即触发`命令行`书1中的对话
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将1个物品A和1个物品B放入`命令方块`中`命令行`书1的后面，且与`命令行`书1空一格


- `01'29s` `右键单击` `命令方块`，输入情景对话：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /text 文字`：第1秒显示情景字幕
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 6 /text 文字`：第6秒显示情景字幕
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击场景中任一点，情景字幕结束
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t ~5 /text 文字`：过5秒显示情景字幕
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击`按钮`或踩下`压力板`触发命令方块
  
### References
- [`/text`命令参考手册](cmd_text)
- [人物对话教学论坛链接](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=69)
