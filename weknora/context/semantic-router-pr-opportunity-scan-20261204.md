# vllm-project/semantic-router PR 机会探测（新加坡节点，2026-12-04 15:17–15:40 CST）

方法：四补丁齐装（timeline cross-refs + **评论区 /accept 认领必读** + 版本号 token + 符号名搜 PR）｜保质 2h（至 ~17:40）

## 一、池面

- 6.6k 星（2025-08 建，活跃当日）；**422 开放 issue / 291 开放 PR**；周新件 93（~13/天）
- 语言：**Go 30MB 主仓** + Python 21MB + TS 9MB（Dashboard）——Go 是我方主场
- 合并延迟：近 20 张 **13 当日**/5 两日内——快门仓（对照 gguf-plugin 的周-月）
- 身份门槛：近 30 天 40 合并 NONE=0（vLLM 系组织统一门风）——但治理标签体系完备：needs-acceptance → accepted → **ready-for-dev（官方明牌可认领池）** → in-progress
- 认领文化：**评论区 `/accept` 斜杠命令**——纯评论认领在 timeline cross-refs 不可见（第四补丁即为此立），本仓所有候选都靠读评论区定生死

## 二、候选清点（近 3 天全量 + ready-for-dev 全池）

- 近 3 天 ~40 件新 issue：除 needs-acceptance 外几乎全部已 /accept 或 in-progress（wg 内部消化速度极快）
- ready-for-dev 全池仅 4 件：#7833/#7829（Zi-Yi-Ming 已 /accept）、#7979（PR #7986 已在队）——**#7973 为唯一真无主件**

## 三、唯一窗口：#7973（T1）

- 标签：bug + accepted + **ready-for-dev** + wg/enterprise-environment；2026-12-03 立；零评论零 cross-ref 零 assignee
- 内容：Helm chart ext_proc 模式下改 `service.grpc.targetPort` 只改了 Services/容器端口/probes，**没改 Router 命令行 `-port` 旗标** → Router 默认回落 50051 → 升级后端口错位
- 可验证性：报告人给的复现即 `replicaCount=0` + helm 模板检视——**纯 CPU，`helm template` 本地可红绿**，无需集群无需 GPU
- 域匹配：Helm 模板（Go template）+ 启动脚本旗标传递——WeKnora 之外的 Go 生态主场延伸
- 攻击协议（本仓规矩）：先评论 `/accept` 认领 → 复现（helm install/template）→ 修 chart → helm template 红绿 + 仓内 chart 测试（如有）→ PR

## 四、结论

单窗口仓：**#7973 一枚 T1**，官方明牌可认领+零竞争+CPU 可验证+我方 Go 域。其余全池被 wg 文化和 /accept 高速消化，无第二落点。身份门槛（NONE=0）提示首投质量须过硬——本仓合并快，好牌走得也快。
