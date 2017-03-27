## 多次对话和交易教学

[video](https://imgcache.qq.com/tencentvideo_v1/playerv3/TPout.swf?max_age=86400&v=20161117&vid=j0381ilcxtm&auto=0)

- `00'02s` 通过改变主角背包中两种物品的数量，实现多次对话。以木块 id:98 和金块 id:142 为例，实现三段对话：
- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->第一部分：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`右键单击` `命令方块`，放入2个木块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`E键`-->`机关`-->`命令行`书
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`右键单击` `命令行`书1-->`编辑`对话：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /text NPC说：请将2个木块换成2个金块`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 5 /text 我说：好的`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->点击`保存`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`命令行`书1放在`命令方块`中2个木块的后面，即当主角背包中木块的数量≥2，会触发`命令行`书1中的对话
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->第二部分：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将1个木块和1个金块放入`命令方块`中`命令行`书1的后面，且与`命令行`书1空一格
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`右键单击` `命令行`书2-->`编辑`对话：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /text NPC说：你已经成功将1个木块换成1个金块`
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 5 /text 我说：好的`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`命令行`书2放在`命令方块`中金块的后面，即当主角背包中木块和金块的数量均为1，会触发`命令行`书2中的对话
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将2个物品B放入`命令方块`中`命令行`书2的后面，且与`命令行`书2空一格
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`右键单击` `命令行`书3-->`编辑`对话：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/t 1 /text NPC说：你已经成功将2个物品A换成2个物品B，任务完成`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`命令行`书3放在`命令方块`中物品B的后面：当主角背包中物品B的数量为2，即触发`命令行`书3中的对话
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`E键`-->`机关`-->`红石线`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`红石线`放入两个空格，即将三部分连起来。`红石线`为or，或者的意思。当主角背包中物品A和物品B的数量分别达到以上三种情况时，会分别触发三段对话
- `06'08s` 将1个物品A换成1个物品B，实现交易：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将1个物品A放入新建的`命令方块`
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`右键单击` `命令行`书-->`编辑`：
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`clearbag 物品A的id 1`：在主角背包中清除1个物品A
     - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`give 物品B的id 1`：在主角背包中增加1个物品B
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`命令行`书放在`命令方块`中物品A的后面：当主角背包中物品A的数量为1，即触发`命令行`书中的对话 
- `10'22s` 给物品取名字：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->将`书`或`羽毛`拖到下方常用物品栏，并黄框选中
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->回车，输入`/name [名字]`，再次回车
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Q键`丢弃`书`或`羽毛`，再用人物拾取，即可查看效果
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`E键`下`背包`中，可将`书`或`羽毛`拖回左上角

### References
- [`/text`命令参考手册](cmd_text)
- [`/t`命令参考手册](cmd_t)
- [`/clearbag`命令参考手册](cmd_clearbag)
- [`/give`命令参考手册](cmd_give)
- [多次对话和交易教学论坛链接](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=84)