# 300k Timer

起身去泡茶，常常忘了停表。键盘和鼠标闲上十分钟，沙漏会停下来，连刚才那十分钟也扣掉。

## 计时

点 Mac 菜单栏里的沙漏，或按 `⌥T` 开始、暂停。锁屏和休眠时停表，睡一晚再开，新的一天从零算起。往日的记录在柱状图里。

## 构建

macOS 14 及以上，使用 Swift 6。

```sh
./scripts/build.sh
swift run TimerCoreChecks
```

[详细说明（原版）](https://github.com/Smartin524/300k-timer/blob/457bfcc721baaea11147212b86f4b5e3dec52fb7/README.md)
