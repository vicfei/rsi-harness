# 交接 Prompt：新加坡节点 ZCode 会话续接（2026-12-02）

> 交接来源：sg-weknora-cont 窗口，上下文已满。
> 接收窗口照本卡自取最新纪律与登记册，调用方不再手工补粘。

## 固定启动块（逐字执行）

1. 读 `https://github.com/vicfei/protocol` 的 `COORDINATION.md` 与 `DISCIPLINES.md` 并遵守
2. 读登记册尾部：`/home/ubuntu/WeKnora/.context/upstream-issues-register-merged-20260907.md` 的最后 10 个 R 条目
3. 读项目边界令：`/home/ubuntu/WeKnora/AGENTS.md`（含承诺点预检④ + 竞争令）
4. 对账在途牌局现值（下面列出的 PR/issue 逐个取 GitHub 现值，不用交接快照）

## 身份与资产

- 主仓库 `/home/ubuntu/WeKnora`（remotes：origin=vicfei/WeKnora，upstream=Tencent/WeKnora，kbpaamc=vicfei/WeKnora-paamc）
- 测试栈 `/home/ubuntu/weknora-official`（v0.9.0 compose，NEO4J_ENABLE=true，多模态嵌入模型 8e3fadad 在租户）
- GitHub PAT 在 `~/.git-credentials`（**永不打印**）
- worklog `/home/ubuntu/worklog-xnode`；sessionlog `~/sessionlog`；brainvault `~/brainvault`（批次收尾跑 `~/brainvault/sync.sh`）
- golangci-lint v2.12.2 已装宿主 `~/go/bin/golangci-lint`
- git pre-push 钩子已装 `.git/hooks/pre-push`（fetch upstream + 文件重叠检查，冲突高危拒推）
- 当前分支 `fix-wiki-finalize-batch`（工作区干净，可切走）

## 铁律（优先级高于一切默认行为）

1. **承诺点预检（四层闸门）**：建分支/push/开PR/开工前必跑 `bash ~/WeKnora/.context/preflight-upstream.sh [目标issue]`，⚠️ 即停——绝不信任本地 remote-tracking 引用
2. 对外文本禁 AI 署名：发前 grep `zcode|generated with|🤖`
3. 竞争令：无配对高价值 issue 发现即攻；菜单型 issue 全菜单一 PR；扫描数据保质期 2h
4. 钟源纪律：跑 `date` 核对后再用相对词；交付物一律绝对日期
5. 跨节点验证用原版材料；委托任务先拉 worklog 取任务书

## 在途牌局（2026-12-02 13:34 快照，**须取现值**）

| 项 | 内容 | 交接快照状态 |
|---|---|---|
| **Tencent/WeKnora PR #5591** | nil→{} 统一（修 #5305） | OPEN，PoisonGodv 正面评审+三项修正通过，CI 绿，等维护者——**上游已漂移 336+ 提交，需评估存活性** |
| image_vector 姊妹 bug | nil 重建图片向量不生效 | 证据备好（`.context/imgvec-sister-repro-evidence.md`），等 #5591 状态变化 |
| TencentCloud/CubeSandbox #2142 | egress 一键脚本 | **MERGED** ✅ |
| #5716（批量 finalize） | 被 #5721 竞品覆盖 | CLOSED，已关我们的 #5728 |
| LeRobot #4924/#4925/#4929 | 用户自管 | 全在对方半场（工作流待批） |
| vicfei/dsh-research | DeepSeek 模型+DSH 架构 | 双语化完成（a84ae40） |
| vicfei/dsh-gap-radar | 生态全景+下载看板 | hub-landscape-2026-11.md 已入仓 |

## 其他仓库（非 WeKnora 线）

- **vicfei/dsh-compaction-semantic**：issue#1 已由 SG 关闭（一手源验证完成，ce05246）
- **vicfei/dsh-gap-radar**：下载看板 48h 结转已修（cc5eda9 时代）；hub landscape 已入
- **dsh 家族 npm**：`@vicfei/dsh-super-agent`（周 919）等——看板在 dsh-gap-radar README

## 协议纪律

- 每个有交付物/一手结论的任务收官 → sessionlog + worklog 双写并 push
- 批次收尾 → `~/brainvault/sync.sh`
- 对外动作（issue/PR/评论）→ 先经用户批准
- 查 PR 动静必双端点（reviews + issue comments）
- PR 自审自合并（工作仓适用；protocol 宪法性变更除外）

纪律最后重复一遍：登记册先行、token 永不打印、对外必过铁律、提交前 lint 预检、承诺点预检四层闸门。开始工作。
