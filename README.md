# OpenHarness 源码架构深度分析报告

> 分析目标：`thu-nmrc/OpenHarness` | 来源：清华大学 NMRC 实验室 | Stars：66 | 更新：2026-04-06

---

## 一、项目概览

| 项目 | 信息 |
|------|------|
| **名称** | OpenHarness |
| **定位** | 面向 OpenClaw 的 24/7 自主 Agent 执行框架 |
| **基于** | Harness Engineering（安全带工程）理念 |
| **作者** | 清华大学 NMRC 实验室（syycy2021@gmail.com） |
| **Stars** | 66 |
| **语言** | Python |
| **许可** | BSL 1.1（学术研究免费，商业需单独授权） |
| **发布时间** | 2026-03-31 首次发布，2026-04-01 重大更新 |

---

## 二、核心定位：解决什么问题

### 市场痛点

| 框架 | 问题 |
|------|------|
| AutoGPT | 无限循环、上下文爆炸、自认证完成 |
| BabyAGI | 向量数据库混乱、记忆丢失 |
| OpenHarness ✅ | 机械约束 + 外部审计 + 100% 可追溯 |

### 核心设计哲学

> **"绝对可靠性 > 涌现智能"（Absolute Reliability over Emergent Intelligence）**

OpenHarness 的核心假设：每次 Agent 执行都是一个**有限时长的会话**，但任务可能跨越多个会话。因此需要"跨会话记忆"机制，使每次执行都能从上一个断点继续。

---

## 三、十大核心组件映射

| # | Harness Engineering 组件 | OpenHarness 实现 | 职责 |
|---|-------------------------|-----------------|------|
| 1 | 机器可验证合约 | `mission.md` + `eval_criteria.md` | 定义"什么算完成" |
| 2 | 知识作为系统记录 | `playbook.md` + `knowledge/*.md` | 步骤指南 + 主题知识 |
| 3 | Agent 感官与肢体 | `playbook.md` 中的工具定义 | 赋予特定工具 |
| 4 | 解决长期遗忘 | 三层记忆架构 | 跨会话状态恢复 |
| 5 | 外部验证反馈循环 | `eval_criteria.md` + `harness_eval.py` | 不允许自认证 |
| 6 | 约束沙箱与熵控制 | `harness_cleanup.py` | 日志压缩 + 知识修剪 |
| 7 | 失败级联防止 | `harness_boot.py` 中的断路器 | 机械阻止无限重试 |
| 8 | 离线记忆整合 | `harness_dream.py`（KAIROS 梦境模式） | 空闲时段记忆巩固 |
| 9 | 并行任务执行 | `harness_coordinator.py` | 文件系统 IPC |
| 10 | Prompt 成本优化 | 缓存感知读取顺序 | 静态先于动态 |

---

## 四、三层自愈记忆架构

### 架构图

```
┌─────────────────────────────────────────────────────────┐
│                    LLM Context                           │
│  ┌─────────────────────────────────────────────────┐    │
│  │  L1: heartbeat.md（指针索引，< 2KB）              │    │
│  │  → 系统状态 | 执行指针 | 知识索引 | 活跃告警       │    │
│  └─────────────────────────────────────────────────┘    │
│           ↑ 成功后更新指针                              │
└───────────┼─────────────────────────────────────────────┘
            │
            │ 按需加载
            ▼
┌─────────────────────────────────────────────────────────┐
│  L2: knowledge/*.md（主题知识文件，最大 500 行）         │
│  → 按需从磁盘加载，一个主题一个文件                      │
└─────────────────────────────────────────────────────────┘
            │
            │ grep 专用访问
            ▼
┌─────────────────────────────────────────────────────────┐
│  L3: logs/execution_stream.log（仅追加日志）            │
│  → 永远不完整读取，仅通过 grep 搜索                      │
│  → 由 harness_cleanup.py 自动轮转                        │
└─────────────────────────────────────────────────────────┘
```

### 写入纪律

> **严格规则**：L1 指针只能在 `harness_eval.py` 外部验证成功后才能更新

---

## 五、运行时生命周期

### 执行循环

```
┌──────────────────────────────────────────────────────────┐
│  1. harness_boot.py      状态检查 + 断路器 + 卡死检测     │
│  2. [如果 blocked/tripped] → STOP（停止执行）           │
│  3. harness_heartbeat.py start   标记开始，记录到 L3    │
│  4. 读取 mission.md       理解目标（静态，缓存友好）      │
│  5. 读取 eval_criteria.md 理解验证规则（静态）           │
│  6. 读取 playbook.md     获取执行步骤（半静态）           │
│  7. 读取 heartbeat.md     找到断点指针（动态）            │
│  8. 加载相关 knowledge/*.md  按需加载 L2                 │
│  9. 从断点执行 playbook 步骤                             │
│  10. 记录重要事件      harness_memory.py stream        │
│  11. 成功 → harness_heartbeat.py done + learn          │
│  12. 失败 → harness_heartbeat.py fail                  │
│  13. harness_eval.py    外部验证                         │
│  14. harness_cleanup.py 熵控制（每 10 次运行）          │
│  15. 全部完成 → harness_heartbeat.py mission_complete  │
└──────────────────────────────────────────────────────────┘
```

### Prompt 缓存优化读取顺序

```
mission.md → eval_criteria.md → playbook.md → heartbeat.md → knowledge/*.md
[   静态（不变）    ] [  半静态  ] [  动态（每轮变化）  ]
     ↑ 高缓存命中率                              ↑ 低缓存命中率
```

---

## 六、断路器模式（Circuit Breaker）

### 问题背景

> 据泄露的某领先 AI 编码代理源码记录，一次失控重试循环曾在生产环境浪费 **25 万次 API 调用/天**

### 机制

```
状态机：
idle ──[执行成功]──→ idle（等待下次触发）
  │                   │
  │                   └──[连续失败 ≥ N]──→ blocked（需人工介入）
  │
  └──[检测到卡死状态]──→ idle + 失败计数 +1

断路器：
off ──[连续失败 ≥ N]──→ tripped ──[人工重置]──→ off
```

---

## 七、KAIROS 梦境模式

### 四阶段执行

```
Phase 1: 分析 L3 执行流 → 提取重复模式（错误、恢复策略）
Phase 2: 整合 L2 主题文件 → 去重、合并条目
Phase 3: 修剪 L1 指针 → 删除已删除/空主题的引用
Phase 4: 更新 playbook.md → 注入提炼的最佳实践
```

### 推荐调度

> 每日凌晨 3:00 通过 cron 独立触发（**不是主任务触发**）

---

## 八、多 Agent 协调器

### 文件系统 IPC 协议

```
Coordinator
    ├── dispatch → worker-1/inbox/task_xxx.md
    ├── dispatch → worker-2/inbox/task_yyy.md
    └── dispatch → worker-3/inbox/task_zzz.md
                    │
                    ▼
              Worker 执行
                    │
                    ▼
            worker-N/outbox/result_xxx.md
                    │
                    ▼
    Coordinator collect → 汇总结果 → archive
```

---

## 九、脚本清单

| 脚本 | 核心功能 |
|------|---------|
| `harness_boot.py` | 初始化 + 状态检查 + 断路器 |
| `harness_heartbeat.py` | 状态读写 + 进度跟踪 |
| `harness_eval.py` | 外部验证 |
| `harness_cleanup.py` | 熵控制 + 日志轮转 |
| `harness_memory.py` | 三层记忆管理 |
| `harness_dream.py` | KAIROS 梦境整合 |
| `harness_coordinator.py` | 多 Agent 协调 |

---

## 十、反模式清单（15 条）

| # | 反模式 | 正确做法 |
|---|--------|---------|
| 1 | 不读 heartbeat.md 从头开始 | 从记录的断点继续 |
| 2 | 自认证完成 | 必须运行 harness_eval.py |
| 3 | 吞掉异常 | 用 `harness_heartbeat.py fail` 记录 |
| 4 | 无限重试不断路器 | 断路器触发后禁止绕过 |
| 5 | 修改 mission.md | mission.md 是用户宪法，只读 |
| 6 | progress.md 无限膨胀 | 定期运行 harness_cleanup.py |
| 7 | playbook 只读一次 | 每次都要重新读取最新版本 |
| 8 | L1 写入原始日志 | L1 是指针索引，详情写到 L2/L3 |
| 9 | 完整读取执行流 | L3 只能 grep |
| 10 | 活跃执行期运行梦境 | 仅在空闲时段运行 |
| 11 | Worker 修改共享文件 | Worker 仅读写自己的 inbox/outbox |

---

## 十一、总结

### 核心价值

1. **机械约束 > 主观判断**：外部验证和断路器保证可靠性
2. **跨会话记忆**：三层记忆架构 + 精确断点恢复
3. **零人工干预**：用户只需描述想法，框架全自动执行
4. **KAIROS 梦境**：空闲时段自动整合知识

### 与我们架构的互补性

| 我们的组件 | OpenHarness | 关系 |
|-----------|-------------|------|
| **Skills** | Agent 能力定义 | ✅ 重叠 |
| **graph-memory** | 三层自愈记忆 | ✅ 功能相似，graph-memory 用向量检索 |
| **MemOS** | 对话记忆 + 语义搜索 | ✅ 互补 |
| **MAGMA** | 意图路由 | ✅ 互补，MAGMA 做决策，OpenHarness 做执行 |

---

## 参考资料

- 源码仓库：https://github.com/thu-nmrc/OpenHarness
- 清华大学 NMRC 实验室
