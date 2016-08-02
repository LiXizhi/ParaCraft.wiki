## Tip命令教学

### Tip命令教学

[video](http://static.video.qq.com/TPout.swf?vid=d03176m9zfl)

- `00'02s` 用`/tip`提示命令实现倒计时显示：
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

创意空间计时器初级教学：3, 2, 1, Start!（命令行：/t ~1 /tip -a 2）






#### References
- [Tip](http://bbs.paraengine.com/forum.php?mod=viewthread&tid=99)