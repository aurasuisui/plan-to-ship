# 审核清单(逐条给命令)

> **审核 = 主会话对子智能体交付物的独立复核。** 不看它的自述,只认自己跑出来的结果。
> 九查里最容易被跳过、也最致命的是第 5 条:**你必须自己造一次证据**;最容易走过场的是第 9 条:目标回看。


| # | 查什么 | 命令 | 通过标准 |
|---|---|---|---|
| 1 | diff 边界 | `git diff --stat <base>..HEAD` | 只含授权文件 |
| 2 | 测试是否被削弱 | `git diff <base>..HEAD -- '*test*'` | 只增不减,断言未放宽 |
| 3 | 数字能否推出 | 按仓库里的基准表重算 | 与报告一致 |
| 4 | 台账/看板是否被动 | `git diff -- <plan/contract file>` | 审核者之外无人改 |
| 5 | 自己造一次证据 | 复跑测试 / 自己打包 / 自写探针 | 结果与报告一致 |
| 6 | 环境事实 | ① 中文路径/非 ASCII 文件名逐条列出 ② 每个文本文件严格 UTF-8 试解,失败即按 GBK 复核 ③ 每个 `.ps1` 查前三字节 `EF BB BF`;三条可直接跑的命令见下节「第 6 条」 | 三类都有命令输出:非 ASCII 路径清单、非 UTF-8 文件清单、`.ps1` BOM 清单;GBK 文件必须显式按 936 解码后再读;`.ps1` 有一个不带 BOM 即判红;grep 类门禁不假绿 |
| 7 | 不可逆前置 | 工作树干净、远端一致、目标不存在 | 四行确认写给你 |
| 8 | 偏差是否显式 + 是否该升级 | 报告「偏离」小节 + 台账里同类偏离计数 | 有,且未触发升级(§3 第 9 步) |
| 9 | 做的是对的事吗 | 打开计划文件,读「目标」那一行原文 | 能指出这一轮推进了哪个词 |

## 第 6 条:三条命令,先跑再信

判据不是「注意编码」,是三条各自带 exit code 的检查。**命令本身要先在一个有样本的目录上跑红过一次**,再拿它判本仓库的绿 —— 没跑红过的命令,绿了也不说明任何事(这就是「假绿」)。

三行都在 Windows PowerShell 5.1 与 PowerShell 7 通用;`CodePagesEncodingProvider` 用 `try` 包住,.NET Framework 下自动跳过。改 `$root` 就能指向别的目录。

**① 中文路径 / 非 ASCII 文件名**

```powershell
$root='.'; $p=@(Get-ChildItem -LiteralPath $root -Recurse -File | Where-Object { $_.FullName -match '[^\x00-\x7F]' }); "non-ASCII paths: $($p.Count)"; $p.FullName; if ($p.Count) { exit 1 } else { exit 0 }
```

有命中 → exit 1,**不是文件坏了**,是要求你逐条确认:这些路径必须按字面量传(`-LiteralPath`、显式引号),不要拼进通配符再交给 `-Path`。

**② 编码:GBK 还是 UTF-8**

```powershell
$root='.'; try{[Text.Encoding]::RegisterProvider([Text.CodePagesEncodingProvider]::Instance)}catch{}; $strict=[Text.UTF8Encoding]::new($false,$true); $bad=@(); Get-ChildItem -LiteralPath $root -Recurse -File | Where-Object { $_.Extension -match '^\.(txt|md|csv|log|ps1)$' } | ForEach-Object { $f=$_; try{[void]$strict.GetString([IO.File]::ReadAllBytes($f.FullName))}catch{$bad+=$f.FullName} }; "non-UTF-8: $($bad.Count)"; $bad; if ($bad.Count) { exit 1 } else { exit 0 }
```

列出来的文件不是「坏了」,是 **GBK(CP936)**。用 `[Text.Encoding]::GetEncoding(936).GetString([IO.File]::ReadAllBytes($f))` 读它,并在报告里写明「此文件非 UTF-8,按 936 解码」。报告 §5.2:3570 次工具错误中 16 次(0.45%)是编码失败,全部落在中文路径/中文内容文件上 —— 这是工具层问题,不要写成「模型不懂中文」。

**③ `.ps1` 是否带 BOM**

```powershell
$root='.'; $f=@(Get-ChildItem -LiteralPath $root -Recurse -File -Filter *.ps1); $b=@($f | Where-Object { $x=[IO.File]::ReadAllBytes($_.FullName); -not ($x.Length -ge 3 -and $x[0] -eq 0xEF -and $x[1] -eq 0xBB -and $x[2] -eq 0xBF) }); "ps1=$($f.Count) no-BOM=$($b.Count)"; $b.FullName; if ($b.Count) { exit 1 } else { exit 0 }
```

PowerShell 5.1 对无 BOM 的脚本按系统 ANSI 解码,中文会被截断成 `The string is missing the terminator`(M4 实测)。`ps1=0` 时本条**不适用**,不要当成通过。

## 判分写法

```
判定:通过 / 驳回
依据:① <命令> exit 0 ② <计数> = <值> ③ diff 仅 <文件> ④ 目标「<目标原文>」→ 本轮推进「<词>」
驳回理由(如驳回):<具体差异> + <复跑命令>
```

**不接受**:"基本完成"、"看起来没问题"、"应该可以"。

## 第 9 条怎么答才算数

```
目标原文:「站内所有相对链接可解析,CI 能拦住新坏链。」
本轮推进的词:「拦住」——之前是坏链存在但 CI 不报警,现在 CI 会红。
```

**算数**:引用了原文,并指出具体是哪个词、为什么。
**不算数**:「完成了 M3 的目标」「让项目更健康」——这类回答是转述,转述就是漂移的开始。
**答不出**:不置 ✅。要么驳回,要么承认这张单子和目标无关,回看计划。
