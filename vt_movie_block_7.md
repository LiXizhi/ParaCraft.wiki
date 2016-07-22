## 电影方块教学7

### 电影方块教学7

[video](http://static.video.qq.com/TPout.swf?vid=r0315bgnr7x)

- `00'25s` 全选建筑模型：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`00'35s` `Ctrl+左键`选中建筑底部任一方块-->`全选按钮/Ctrl+A`：选中上方全部连通的方块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`01'07s` `Ctrl+Shift+左键`：切换到单选，选中不相连的方块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`01'30s` 全选后，直接拖动建筑上的`红绿蓝箭头`，移动建筑模型
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`02'51s` `Ctrl+Alt+左键`：过滤选中同种方块
- `03'40s` 骨骼方块的原理与应用：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`03'59s` `E键`-->`右键单击`骨骼方块-->进入该方块的详细帮助网页
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`04'06s` 骨骼的基本原理
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`05'27s` 骨骼实例解析：从任何一个子骨骼出发，沿着尖头的方向，依次指向父骨骼，最终指向根骨骼
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`06'34s` 当父子骨骼不在同一直线上，使用中间骨骼进行连接
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`08'44s` 在电影方块中，骨骼方块变为模型的骨骼截点。根骨骼影响所有子骨骼和整个模型，父骨骼只会影响后面的子骨骼和部分模型
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`11'27s` 骨骼修改后，电影方块中的模型会失效，需重新添加
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`12'17s` 骨骼控制的方块，需要全部与骨骼方块相连。不相连的方块需用蜘蛛网连接
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`14'13s` 骨骼方块之间也可不用方块相连，只要在同一条直线上即可
- `16'23s` 手部跟随：演员A自动跟随演员B的指定骨骼位移和旋转
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`16'47s` 添加演员A和B
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`17'02s` 选择演员B的骨骼，即要跟随的骨骼
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`17'27s` 切换到演员A的`父链接`轴-->`+`添加演员A需要跟随的父骨骼名称（系统默认为最近一次选择的骨骼）-->演员A自动来到演员B的指定骨骼-->可通过`红绿蓝箭头和圆环`调整演员A的相对位置和旋转
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`18'22s` `Esc键`退出当前关节的专属骨骼，回到全身骨骼
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`22'52s` 在头部骨骼的初始位置K帧，可防止头部受编号动作的影响
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`26'50s` 演员在不同的骨骼关键帧之间平滑地运动
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`27'59s` 在某关节的专属骨骼轴上复制关键帧，只是复制了当前关节的骨骼状态
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`29'42s` 在全身骨骼轴上复制关键帧，则是复制了当前所有骨骼的状态
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`32'45s` 若要手持道具随手部一起运动，则道具相对于手部的位置要保持不变
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`34'30s` 在调整模型位置，大小和三轴旋转等之前，要先将时间轴拖动到正确的位置
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`35'57s` `/hide`：隐藏当前控制的人或物
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`36'37s` 点击`嘴部关节`（`眼部关节`同理）-->`快捷键2,2`切换到骨骼位移-->K帧记录初始骨骼-->拖动时间轴-->拖动`红绿蓝箭头`调整嘴部骨骼
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`38'10s` 若骨骼轴初始位置无关键帧，在中途位置K帧，初始位置会自动生成相同的关键帧
- `41'18s` 动态道具的制作与使用：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`41'33s` `E键`-->`电影`-->骨骼方块 id:253
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`41'57s` 每个骨骼方块可以控制与它相连的方块，尖头的一端除外；被控制的方块默认不动
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`42'43s` `Ctrl+右键`选中骨骼方块-->骨骼方块之间出现红色连线-->`右键单击`骨骼方块中心的圆圈-->进入该骨骼方块的背包-->输入特定的骨骼名字，如`wheel`-->点击任意位置退出骨骼选择
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`43'20s` 将整个道具（包括其中的骨骼方块）选中，存为bmax模型
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`44'05s` 将模型添加至电影方块，并移动到场景中
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`45'25s` `快捷键1`切换到动作轴-->添加动作编号`4`（走路）-->`wheel`骨骼会带动模型转起来
- `57'20s` `/hide player`：隐藏主角
- `57'33s` `/show player`：显示主角
- `58'56s` `/setblock 17956 11 18712 50 2439`：通过`/setblock`生成带有颜色的金属方块
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`50`：金属方块id
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`2439`：颜色数值，可在`F3键`下找到
- `1:00'08s` `/setblock`等命令使用的是方块坐标，演员位置使用的是实数坐标，可在`F3键`下查看