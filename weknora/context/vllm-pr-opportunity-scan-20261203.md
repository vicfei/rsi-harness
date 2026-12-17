# vllm-project/vllm PR 机会探测（新加坡节点，2026-12-03 16:47–17:10 CST）

探测人：zcode 续接窗口（sg 交接卡）｜方法：WeKnora R93-R95 打磨版（权威查重=issue timeline cross-refs、群组配对率、合并延迟/身份分布）｜保质期 2h（至 ~19:10 CST）

## 一、主干 vllm-project/vllm：短期无我方可攻窗口

- 规模：98k 星、3167 开放 issue、**8556 开放 PR**（PR 池>issue 池，评审注意力是绝对瓶颈）、issue 吞吐 ~15/小时（#71531=探测时 9 分钟前）
- 合并动态双轨制：近 60 合并中 44 当日/14 次日——**快车道只给圈内人**：11-25 以来 40 张合并 PR 的作者关联分布 MEMBER 12/COLLABORATOR 5/CONTRIBUTOR 23/**NONE 0**——无战绩新面孔零合并记录
- 狼群密度：12-01 创建的 bug 群 8 件中 6 件已有 cross-ref PR（75%@2天）；高热 bug（10👍 级）全是 GPU 硬件件（TP 死锁/MTP 崩溃/Blackwell FP4）且多数已 stale 循环数月
- 硬约束：本节点无 GPU——主干 bug 基本都需 GPU 复现，本地不可验证；仅 Python 静态层可做，但该层同样被 75% 配对率覆盖
- 楔子候选核查：#36456（GGUF qwen35，10👍）唯一 PR #36740 已由作者关闭——**GGUF 支持已于 2026-03（#39612）迁出主干进官方插件**，修复面不在主干；#47194（Qwen3.6 工具调用泄漏）有活跃竞品 #51769；#12131（xgrammar 缺口）维护者 keep-open 停车场

## 二、真实入口：vllm-project/vllm-gguf-plugin（Qwen/DSH 域楔子仓）

- 画像：13 开放 issue / 30 开放 PR；**单守门人批处理合并**（hmellor，近三批 11-11/10-24/09-24=周-月节奏）；外部贡献者稳定进账（Isotr0py/big-yellow-duck/masab009/axiom-of-choice）
- 无主件（timeline cross-refs 全查）：
  - **#25（2026-06-16）"missing config files for GGUF serving"**——正是主干 #36456 里 "hf-config 被静默忽略" 的病根所在；旧修 PR #78 已死=**接盘窗口**；Python 路径 CPU 可测；修好可回主干 issue 评论跨仓闭环（10👍 流量）
  - **#11（2026-05-11）"Misleading server logs during GGUF model loading"**——五个月无人理的日志小修，**完美首投件**（零风险、建立贡献者身份）
  - **#151（2026-11-09）Qwen3.5-2B GDN（K==V）GGUF NaN logits**——无 PR 深水件；数值修需要 GPU 验证，纯 CPU 只能做分析；与 dsh-research M3（vLLM 剖析）研究线重合，可作为"研究带动贡献"的长期标的
- 已配对弃：#155（三 PR 竞争）/#114（PR#126）/#163（PR#162）/#156（PR#159）/#88（PR#125 在途）
- 另：#142（捆绑 llama.cpp 内核钉老版本 b2899）内核件需 GPU，弃

## 三、结论与打法（待用户裁定）

1. **短期**：插件仓 #11（首投立身份）→ #25（接盘+跨仓闭环主干 #36456）——两者都是 CPU 可测的 Python 路径，我们的 Qwen 域知识直接可用
2. **中期**：以插件仓战绩换 CONTRIBUTOR 关联，再评估主干入场（快车道身份门槛）
3. **研究协同**：#151 深水件与 dsh-research M3（vLLM internals）合并推进——上游实作是最好的学习材料
4. 风险提示：插件仓合并节奏周-月级（非 WeKnora 当日体制），预期管理需调整；对外动作（issue 评论/PR）照例需用户批准
