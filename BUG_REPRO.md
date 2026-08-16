# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

并发入账会丢账。跑 64×5000 = 320000 笔，计量器只记到 317713 笔，金额也少了。

```
$ ./dramactl settle meter --workers 64 --per-worker 5000
{
  "amount_fen": 2223809,
  "calls": 317713,
  "consistent": false,
  "expected_amount": 2240000,
  "expected_calls": 320000,
  "lost_amount_fen": 16191,
  "lost_calls": 2287,
  "ok": false,
  "party_amount_fen": 2240000,
}
错误: 计量器入账丢失: 期望 320000 次/2240000 分, 实际 317713 次/2223809 分
$ echo $?
6
```

关键是这两行放在一起看：`calls` 是 317713（少了 2287 笔），但同一次运行里按参与方汇总出来的 `party_amount_fen` 是 2240000，一分不少。也就是说每一笔都确实入账了，只是总计数和总金额这两个数字没跟上。

对照现象：

- `--workers 1` 时完全准确，`calls` 恰好 320000、`consistent` 是 true。
- worker 数越多丢得越多；同一条命令重复跑，丢的笔数每次都不一样。
- `go test -race ./...` 会直接报数据竞争。

帮我修好，让并发入账一笔不丢。已有测试跑一遍不要有回归，`-race` 也要干净。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-28
- 仓库地址：https://github.com/VanceMichael/go-annotation-28.git
- parent SHA：f8039f9726dc295a993dacdc68c291f199cb9484

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-28.git bug-repro
cd bug-repro
git checkout --detach f8039f9726dc295a993dacdc68c291f199cb9484
go test -race ./internal/settle/ -run "TestBumpCountsEveryCall|TestConcurrentBumpStatementsKeepTotals" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test -race ./internal/settle/ -run "TestBumpCountsEveryCall|TestConcurrentBumpStatementsKeepTotals" -count=1
==================
WARNING: DATA RACE
Write at 0x00c0000aa518 by goroutine 44:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x92
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Previous write at 0x00c0000aa518 by goroutine 10:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x92
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Goroutine 44 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 10 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
==================
WARNING: DATA RACE
Read at 0x00c0000aa520 by goroutine 44:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xba
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Previous write at 0x00c0000aa520 by goroutine 10:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xd8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Goroutine 44 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 10 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
==================
WARNING: DATA RACE
Read at 0x00c0000aa518 by goroutine 45:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x74
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Previous write at 0x00c0000aa518 by goroutine 23:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x92
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Goroutine 45 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 23 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
==================
WARNING: DATA RACE
Write at 0x00c0000aa520 by goroutine 47:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xd8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Previous write at 0x00c0000aa520 by goroutine 50:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xd8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x244
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x41

Goroutine 47 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 50 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x1a4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
--- FAIL: TestBumpCountsEveryCall (80.39s)
    meter_test.go:37: 入账次数 = 291601, 期望 320000, 丢失 28399 次
    testing.go:1398: race detected during execution of test
==================
WARNING: DATA RACE
Read at 0x00c00011c308 by goroutine 74:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x74
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Previous write at 0x00c00011c308 by goroutine 76:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x92
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Goroutine 74 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 76 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
==================
WARNING: DATA RACE
Read at 0x00c00011c310 by goroutine 73:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xba
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Previous write at 0x00c00011c310 by goroutine 103:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xd8
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Goroutine 73 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 103 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
==================
WARNING: DATA RACE
Write at 0x00c00011c308 by goroutine 75:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x92
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Previous write at 0x00c00011c308 by goroutine 73:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x92
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Goroutine 75 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 73 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
==================
WARNING: DATA RACE
Write at 0x00c00011c310 by goroutine 76:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xd8
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Previous write at 0x00c00011c310 by goroutine 90:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0xd8
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x1ca
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0xb0

Goroutine 76 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44

Goroutine 90 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x4c4
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x21e
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x44
==================
--- FAIL: TestConcurrentBumpStatementsKeepTotals (0.00s)
    meter_test.go:120: 入账次数 = 36, 期望 64
    testing.go:1398: race detected during execution of test
FAIL
FAIL	microdrama/internal/settle	80.444s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test -race ./internal/settle/ -run "TestBumpCountsEveryCall|TestConcurrentBumpStatementsKeepTotals" -count=1
==================
WARNING: DATA RACE
Read at 0x00c00010a518 by goroutine 54:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x4c
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Previous write at 0x00c00010a518 by goroutine 71:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x60
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Goroutine 54 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 71 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
==================
WARNING: DATA RACE
Read at 0x00c00010a520 by goroutine 54:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x7c
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Previous write at 0x00c00010a520 by goroutine 71:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x90
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Goroutine 54 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 71 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
==================
WARNING: DATA RACE
Write at 0x00c00010a518 by goroutine 39:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x60
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Previous write at 0x00c00010a518 by goroutine 14:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x60
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Goroutine 39 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 14 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
==================
WARNING: DATA RACE
Write at 0x00c00010a520 by goroutine 39:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x90
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Previous write at 0x00c00010a520 by goroutine 71:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x90
  microdrama/internal/settle_test.TestBumpCountsEveryCall.func1()
      /app/internal/settle/meter_test.go:28 +0x1a8
  microdrama/internal/settle_test.TestBumpCountsEveryCall.gowrap1()
      /app/internal/settle/meter_test.go:30 +0x44

Goroutine 39 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 71 (running) created at:
  microdrama/internal/settle_test.TestBumpCountsEveryCall()
      /app/internal/settle/meter_test.go:22 +0x15c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
--- FAIL: TestBumpCountsEveryCall (37.40s)
    meter_test.go:37: 入账次数 = 288328, 期望 320000, 丢失 31672 次
    testing.go:1398: race detected during execution of test
==================
WARNING: DATA RACE
Read at 0x00c0005262d8 by goroutine 73:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x4c
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Previous write at 0x00c0005262d8 by goroutine 74:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x60
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Goroutine 73 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 74 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
==================
WARNING: DATA RACE
Write at 0x00c0005262d8 by goroutine 75:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x60
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Previous write at 0x00c0005262d8 by goroutine 73:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:32 +0x60
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Goroutine 75 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 73 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
==================
WARNING: DATA RACE
Read at 0x00c0005262e0 by goroutine 86:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x7c
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Previous write at 0x00c0005262e0 by goroutine 75:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x90
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Goroutine 86 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 75 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
==================
WARNING: DATA RACE
Write at 0x00c0005262e0 by goroutine 91:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x90
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Previous write at 0x00c0005262e0 by goroutine 76:
  microdrama/internal/settle.(*Meter).Bump()
      /app/internal/settle/meter.go:33 +0x90
  microdrama/internal/settle.(*Meter).BumpStatement()
      /app/internal/settle/meter.go:44 +0x148
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals.func1()
      /app/internal/settle/meter_test.go:114 +0x80

Goroutine 91 (running) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40

Goroutine 76 (finished) created at:
  microdrama/internal/settle_test.TestConcurrentBumpStatementsKeepTotals()
      /app/internal/settle/meter_test.go:112 +0x38c
  testing.tRunner()
      /usr/local/go/src/testing/testing.go:1689 +0x180
  testing.(*T).Run.gowrap1()
      /usr/local/go/src/testing/testing.go:1742 +0x40
==================
--- FAIL: TestConcurrentBumpStatementsKeepTotals (0.00s)
    meter_test.go:120: 入账次数 = 49, 期望 64
    testing.go:1398: race detected during execution of test
FAIL
FAIL	microdrama/internal/settle	37.408s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试（含 -race）与全量回归在 linux/amd64、linux/arm64 双架构下均通过。
任意并发度下调用次数等于实际入账笔数、累计金额等于各笔金额之和，不出现丢失。
总计数与总金额同按参与方、按剧目的明细汇总交叉核对一致。
go test -race ./... 不报任何数据竞争。
串行入账与既有的读取、快照接口行为保持不变。
