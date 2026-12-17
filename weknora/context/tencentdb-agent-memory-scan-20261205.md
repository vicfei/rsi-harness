# TencentCloud/TencentDB-Agent-Memory PR 机会探测（新加坡节点，2026-12-05 18:14–18:35 CST）

方法：五补丁全装（cross-refs+评论认领+版本 token+符号搜+仓方测试基建意识）｜保质 2h

## 一、池面

- **31.4k 星**（2026-04 建，8 个月）、TypeScript 主仓（MemoryCore/Proxy/Panel/Knowledge 四模块+adapters）；323 开放 issue / **539 开放 PR**
- **月合并仅 ~10 张**（COLLABORATOR 9+CONTRIBUTOR 1，NONE=0）——539 积压对 10/月，评审瓶颈极端；唯一外部合并 #1960 走 3 天（先例存在）
- 周新件 ~1.6/天但**报告质量极高**（源码取证级：版本钉定+行号锚+影响面）；评论区零认领文化（无 /accept 制）
- 活跃开发分支疑为 `feat/server_team`（issue 多钉该分支与 v2.0.4 tag）

## 二、配对矩阵（14 候选 cross-ref）

已配对弃：#2073/#2072（菜单件被抢）/#2070/#2069/#2068/#2055。**八件无主**。

## 三、分层

| 件 | 内容 | 判定 |
|---|---|---|
| **#2071**（kingscx，12-01） | 菜单×2：embedding 配置变更后 `reindexAll()` 无任何调用入口（存量记忆失语义向量）+ 配置缺项静默降级且 .env.example 不暴露（锚：memory-store.ts:409-477/reindexAll@2168、config.ts:531-610） | **T1 首攻**：TS+vitest CPU 全可测；注意 lihanyu…-afk 已在评论区核对分支（part2 部分已修于 feat/server_team）——需对 dev 分支重验+竞争风险中 |
| **#2057**（finch-poi，11-26） | **安全类**：proxy sqlite 明文存 user_key 原值+注入块全文，宿主库文件 0644 | **T1（条件）**：finch-poi 用 dsh 0.2.2-rc.5+MemoryProxy baseURL 接入——**疑我方生态自家 issue**（待用户确认）；修法=脱敏/加密+收紧权限，CPU 可测 |
| #2059/#2065/#2016 | 死配置项/L1 会话泄漏 UI/README 记录不存在的端点 | T2 小单件（备胎） |
| #2058（finch-poi） | 鉴权缺归属维度——但报告人自证"系有意设计选择" | 低：wontfix 风险（#9011 同型） |
| #2029 | scoreThreshold 失效——报告人**自附已验证修复实现** | 弃：自配对在即 |
| #2056 | 抽取故障不自愈+217 万次自旋 | 深水，工作量与评审风险双高 |

## 四、结论

两枚 T1（#2071 无条件、#2057 待 finch-poi 身份确认），T2 备胎三件。**风险提示**：该仓吞吐 10/月——即便完美 PR 也可能长坐冷板凳，EV 低于 verl/plugin 线；但 issue 报告质量普遍取证级，修复确定性高。**finch-poi 是否用户本人/我方窗口——待用户裁定（影响 #2057 打法与 #2058 弃留）。**
