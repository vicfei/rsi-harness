# verl-project/verl PR 机会探测（新加坡节点，2026-12-03 22:33–22:50 CST）

探测人：zcode 续接窗口｜方法：vLLM 扫描同款（timeline cross-refs 权威查重+符号名搜 PR+版本号 token）｜保质期 2h（至 ~00:50）

## 一、池面

- 规模：24.4k 星、696 开放 issue、903 开放 PR（PR:issue≈1.3，评审约束型）；**周新 issue 仅 15 件**（成熟稳态，对照：WeKnora ~90/周、vLLM ~2400/周）
- 合并动态：近 60 合并 34 当日/8 次日，尾巴到 13 天——快车道存在；**11-25 后 49 合并中 NONE（首次贡献者）=0**（COLLABORATOR 11+CONTRIBUTOR 38）——与 vLLM 同款身份门槛
- 15 件新件配对 11/15；good-first-issue 池仅 2 件且全有主

## 二、无主真件（timeline cross-refs + 符号名双查重过）

| 件 | 内容 | 判定 |
|---|---|---|
| **#8913**（11-29，4 天无主） | `ActorRolloutRefWorker.update_weights` naive 分支缺 `finally: set_expandable_segments(True)` 守卫（非 naive 分支有、naive 没有；main 实锤：函数尾裸调用无 try/finally，中途抛错→expandable_segments 永久关闭） | **T1 首投件**：小修、报告人根因完备、mock 可单测 |
| **#8902**（11-29，4 天无主） | `AgentLoopWorkerTQ._run_prompt`（agent_loop_tq.py:112-154）`except Exception` 漏 `CancelledError`（3.8+ 属 BaseException）——取消的 prompt 不结算子任务、队列状态留 `running` | **T1 首投件**：asyncio 单测可离线覆盖 |
| #8976（12-02） | colocate_async 权重同步传冻结权重（Megatron 深水，报告人根因极深） | 出局：多 GPU 才能验证 |
| #8945（RFC） | 弃 BSHD 路径 | 出局：RFC |

符号搜雷：`expandable_segments` 2 PR / `CancelledError` 5 PR 均为无关特性件——两候选真无主。

## 三、子仓生态（verl-project org）

- **verl-omni**：月合并 104 张（COLLABORATOR 16+CONTRIBUTOR 14，零 NONE）——高吞吐门，进阶位
- verl-recipe 9/30d、verl-ascend-recipe/verl-SpeCo/verl-hardware-plugin 更小
- 主仓无主件优先于子仓（直接建 verl CONTRIBUTOR 身份）

## 四、建议

1. **先攻 #8913 + #8902**（可一波双 PR，asyncio+mock 单测 CPU 全覆盖；报告人根因齐全=工作量小）
2. 中期以主仓战绩换 CONTRIBUTOR 后再评估 verl-omni 高吞吐门
3. 风险：verl 评审带 area 标签路由（PR 需选 trainer/rollout 等域标签）；需读 CONTRIBUTING 确认测试门槛
