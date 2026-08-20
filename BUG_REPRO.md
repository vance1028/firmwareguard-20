# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

固件下载设置了一分钟子超时，父请求在下载开始前已经取消，下载回调看到的 context 却仍是有效状态并继续访问对象存储。请只排查暂不改代码，保存父子 context 的实际状态，再沿创建与传递路径定位取消关系丢失的位置；调查期间仓库源码、测试文件及配置不得变动。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-20
- 仓库地址：https://github.com/vance1028/firmwareguard-20.git
- parent SHA：d27d3ed1f41ca281801b4dfc9a305126d6df293e

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-20.git bug-repro
cd bug-repro
git checkout --detach d27d3ed1f41ca281801b4dfc9a305126d6df293e
go test ./internal/service -run ^TestDownloadContextKeepsParentCancellation$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestDownloadContextKeepsParentCancellation$ -count=1
--- FAIL: TestDownloadContextKeepsParentCancellation (0.00s)
    firmware_control_contract_test.go:271: download err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.003s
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
$ go test ./internal/service -run ^TestDownloadContextKeepsParentCancellation$ -count=1
--- FAIL: TestDownloadContextKeepsParentCancellation (0.01s)
    firmware_control_contract_test.go:271: download err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.193s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

结论必须说明触发条件、具体符号中的错误行为，以及它如何造成可观察异常，这是本题必须回答清楚的核心。最终说明要把 Go 文件、符号和完整失效机制对应到源码中的生命周期关系、运行时序和定向复现，并解释 TestDownloadContextKeepsParentCancellation 的触发条件；目标仓库代码、测试和配置零改动。
