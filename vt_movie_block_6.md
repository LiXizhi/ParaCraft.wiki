## 电影方块教学6

### 电影方块教学6

[video](http://static.video.qq.com/TPout.swf?vid=m0157t7jdgx)

- `00'10s` `/fov 1.04`：调整视角，默认值1.04，数值越大视角越扩张，数值越小越缩进
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`00'53s` `/fov 1.5`：扩大，拉伸视角
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`06'49s` `/fov 1.04 10000`：第二个参数为视角变化的速度，速度越大变化过程越短
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`08'32s` `/fov 0.9`：缩进视角
- `10'10s` `/savetemplate aaa`：保存模板aaa。步骤：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Ctrl+左键`：选取区域
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Alt+左键`：设置模板原点
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/savetemplate a`：保存模板aaa
- `11'22s` `/loadtemplate aaa`：加载模板aaa。注意：
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->当原点设置在模板中，模板会在人站的位置加载
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->当原点设置在模板外，模板会在相对人站的位置加载
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`/savetemplate`保存的模板只能在当前世界使用，可在`E键`-->`模板`-->本地模板下调用
- `02'45s` `/shader 3`：HDR高动态范围光照渲染效果
- `05'38s` Tone Mapping色调映射与达·芬奇
- `09'18s` `/shader 4`：增加了景深效果
- `10'32s` `/dof 0.01`：调节景深的模糊度
- `11'42s` `/brightness 0.5`：调节亮度
- `13'55s` 彩色方块：`E键`-->`工具`-->彩色方块 id:10
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Alt+左键`：吸取颜色
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`Shift+滚轮`：调节亮度
  - &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-->`+/-键`：调节饱和度
- `17'54s` 金属方块：id:50，操作同彩色方块，有反射效果