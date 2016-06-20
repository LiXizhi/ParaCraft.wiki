## Bmax与骨骼系统教学

### Bmax与骨骼系统教学

[video](http://static.video.qq.com/TPout.swf?vid=s0307ngu8tp)

- `00'11s` Bmax：Block Max 方块模型，用来制作精致的静态和动态道具
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`00'19s` 先用彩色方块搭建所需道具，大小不超过64*64*64
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`01'50s` `Ctrl+左键`选中道具-->`保存`-->存为bmax模型
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`03'01s` 在电影方块中添加演员-->点击人物模型右侧的`省略号`-->点击`blocktemplates`文件夹-->选择bmax模型文件
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`03'46s` `L键`解锁模型-->将模型移动至场景中-->K帧记录位置
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`04'55s` `快捷键4`切换到大小轴-->调整视角-->拖动`红绿蓝箭头`调整大小
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`06'16s` `快捷键3`切换到转身轴-->拖动`蓝色圆环`调整转身角度
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`06'28s` `快捷键3,3`切换到三轴旋转-->拖动`红绿蓝圆环`调整旋转角度
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`07'17s` `快捷键2`切换到位置轴-->拖动`红绿蓝箭头`调整位置
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`08'13s` `Ctrl+左键`复制演员-->调整新演员位置-->`设置属性`-->取名字，用来区分演员
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`09'05s` 将新演员切换到模型轴-->`右键`编辑关键帧-->修改模型名字，更换模型
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`11'24s` 模型位置和三轴旋转等也可通过编辑数值来调整
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`14'36s` 演员头部运动也可通过拖动`红蓝圆环`来调整
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`15'13s` `快捷键1,1`切换到骨骼轴（绿色提示为全部骨骼）-->点击`骨骼关节`，出现该关节的三轴旋转圆环（绿色提示为该关节的名字，表示进入了该关节的`专属骨骼轴`）-->拖动`红绿蓝圆环`调整骨骼旋转角度
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`16'18s` 优先调整后背`Spine`的骨骼，调整后会在四肢骨骼轴上留下关键帧
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`19'11s` 点击`手臂末端关节`-->使用反向动力学来调整骨骼，通过调整骨骼末端的位置，自动计算上面两根骨骼的旋转。拖动`蓝色箭头`，大臂和小臂一起联动，相当于调整了大臂和小臂的两套圆环
  

  


- `10'10s` `/savetemplate aaa`：保存模板aaa，`Alt+左键`设置模板原点
- `11'22s` `/loadtemplate aaa`：加载模板aaa
- `13'40s` `/loadtemplate -a 12 18791 70 18976 aaa`：以动画方式加载模板aaa
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`-a`：第一个参数为animation，即制作动画
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`12`：第二个参数为模板加载的时间，即12秒内
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`18791 70 18976`：第三个参数为原点坐标
- `15'19s` `/loadtemplate -r 18791 70 18976 aaa`：清除模板aaa
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`-r`：第一个参数为remove，即清除
- `18'43s` 镜子方块：`E键`-->`装饰`-->镜子 id:252，有反射效果，可DIY贴图
- `21'32s` 晃动，行进的镜头效果
- `22'42s` 演员动作与`/setblock`的配合 
- `25'03s` `/activate 19127 70 19337`：激活坐标方块
- `25'22s` 其他拍摄花絮 