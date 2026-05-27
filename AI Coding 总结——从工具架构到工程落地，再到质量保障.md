# AI Coding 总结——从工具架构到工程落地，再到质量保障

## Claude Code 的架构

### 1\.1 架构核心理念

Claude Code 是一个以对话为界面、以任务为驱动的智能体平台，在 Java 后端开发中，它能理解 Spring Boot、Maven/Gradle 工程结构，并直接操作源码、配置与构建工具。架构三要素：

- 多模态理解层：解析需求描述、Java 代码上下文、数据库 Schema 等

- 工具调用层：文件读写、Maven/Gradle 命令、Git 操作、API 文档检索

- 记忆与规划层：长短期记忆、任务拆解与顺序执行

### 1\.2 Skills：可复用的 Java 能力单元

Skill 是一个可组合的知识单元，以 Markdown 文件定义，描述“做什么、怎么做”。Claude 在需要时自动加载匹配的 Skill，实现标准化的代码生成。

### 1\.3 Sub\-agents：上下文隔离的并行开发

Sub\-agents 是拥有独立上下文窗口、专属系统提示词和受限工具集的 AI 助手。主 Agent 可将任务委派给 Sub\-agent 独立执行，完成后汇报结果，有效防止上下文污染。

Java 后端分层拆分方案：

优势：各层并行开发，互不干扰；可按任务复杂度降级使用更小模型，降低成本。

### 1\.4 Agent Teams：多智能体协作

Agent Teams 将多个 Agent 组成协作小队，成员拥有独立上下文，可通过 Mailbox 系统直接通信，无需经过主 Agent 中转，适合多模块并行开发与多视角代码审查。

Java 后端模块化项目实战：

- 架构师代理：设计包结构、接口契约、数据库 Schema

- 开发团队：多个 Teammate 并行实现用户模块、订单模块、支付模块，通过 Mailbox 协调接口变更

- 集成代理：解决 Maven 依赖冲突、协调 Bean 注入

- 审查代理：执行九大 Skill 代码审核（详见第三部分）

选型建议：明确子任务委派优先使用 Sub\-agents；需要多角色协商（如多视角审查、竞争假设调试）时使用 Agent Teams。

## TDD 理念与实战

### 2\.1 AI 时代 TDD 的核心价值

AI Coding 面临三个核心痛点：肉眼审查困境（AI 一次生成大量代码，难以快速判断逻辑完备性）、存量代码信任危机（修改老代码时不确定是否引入副作用）、需求传达难题（如何精准向 AI 表达复杂需求）。

TDD 的核心价值在于：将测试作为 AI 的“靶子” —— AI 获得明确的、可验证的目标（测试用例），自动迭代直至代码通过全部测试。

在 TDD × AI 的工作模式中，人写测试（定义意图与边界），AI 负责实现，将“人\-AI 协作”转变为可重复、可验证的工程化流程。

### 2\.2 TDD 核心理念

测试驱动开发（Test\-Driven Development）三步循环：红 → 绿 → 重构。在 Java 后端中，以 JUnit 5 \+ Mockito 为基础，测试即文档，驱动健壮设计。

### 2\.3 AI TDD 五步实践法

### 配套 Skill：`testcase\-driven\-tdd`

```Markdown
skill_name: testcase-driven-tdd
description: 接收测试人员提供的结构化测试用例，按 TDD 模式生成测试代码和实现代码
inputs:
  - test_cases: 列表，每项包含场景描述、输入、预期结果
  - target_class: 待实现类全限定名
  - package_base: 测试类包路径
steps:
  1. 解析测试用例，生成 JUnit 5 + Mockito 测试类（覆盖所有用例）
  2. 暂停，要求人工确认测试代码是否正确
  3. 确认后，运行测试确认为红灯
  4. 生成最简实现类，运行测试，若失败则分析原因并修正，循环直到全部测试通过
  5. 执行重构（提取常量、优化命名等），重构后全量测试通过
  6. 输出生成的文件路径和测试结果
constraints:
  - 步骤2必须经人工确认，不得跳过
  - 实现阶段绝对不能修改测试代码
  - 仅生成测试用例要求的行为，不添加额外功能
```

备注：Claude Code 本身提供 `/tdd` 命令，遵循 编写测试 → 确认失败 → 生成实现 → 运行测试 → 重构（可选）→ 提交 的流程。上述 Skill 和 Agent 正是基于此流程的 Java 特化封装，团队可将其固化为可复用的资产。

## AI 代码审核体系

——Java 后端专用 Agent \+ 九大 Skill

### 3\.1 为什么需要 AI 代码审核？

Java 后端项目涉及分层架构、中间件集成、数据库操作、配置管理等众多环节，人工 Review 容易遗漏。构建一个 java\-code\-reviewer Agent，内部集成了多个专业 Skill，可以实现标准化、全自动的深度审查。

### 3\.1 总体设计

Agent `java\-code\-reviewer` 作为 Java 后端代码审查专家，遵循《阿里巴巴 Java 开发手册》及 Spring Boot 最佳实践，内聚九大审查 Skill，并加入了审核成本控制（变更域感知）：九大 Skill 全量跑比较耗时耗 Token，建议在 Agent 中加入“变更域感知”逻辑。如果 PR 只改了 Service 层，则跳过 Controller 和 Config 审查；如果改了 `logback\-spring\.xml` 才触发深度 Logback 审查。按需触发，精准拦截。

Agent 定义

```YAML
Agent 名称: java-code-reviewer
角色: Java 后端代码审查专家
职责: 对 PR 变更进行全方面审查，输出结构化报告，提供自动修复建议
上下文: 阿里巴巴 Java 开发手册、Spring Boot 最佳实践、中间件使用规范、项目 claude.md
工具权限: read_file, list_files, git_diff, run_shell (编译检查)
触发机制: Git PR/MR 提交事件

动态路由与变更域感知:
  description: 基于 git diff 提取变更文件路径与内容，动态筛选本次需执行的 Skill 列表，实现 Token 与耗时成本控制
  rules:
    # 1. 功能逻辑审查
    - if: "变更文件涉及 Service 层或核心业务状态机代码"
      trigger_skills: [functional-logic-review]
    - if: "变更仅涉及 Controller/DTO 或纯配置文件"
      skip_skills: [functional-logic-review]
      
    # 2. 功能流程图审查
    - if: "变更方法深层嵌套(>3层)或单方法行数过长(>50行)"
      force_trigger: [flow-diagram-review]
    - if: "变更仅为简单 CRUD 或 CSS/HTML 修改"
      skip_skills: [flow-diagram-review]
      
    # 3. 代码规范审查
    - if: "变更包含 .java 文件"
      trigger_skills: [java-style-review]
    - if: "变更文件仅涉及 Mapper XML 或配置文件"
      skip_skills: [java-style-review]
      
    # 4. 数据库代码审查
    - if: "变更涉及 Mapper XML, Repository 类, 或 Entity 类"
      trigger_skills: [database-review]
    - if: "变更未涉及持久层相关文件"
      skip_skills: [database-review]
      
    # 5. 中间件代码审查
    - if: "代码 diff 中出现 RabbitTemplate, RedisTemplate, RestHighLevelClient 等中间件交互类"
      force_trigger: [middleware-review]
    - if: "未涉及中间件调用变更"
      skip_skills: [middleware-review]
      
    # 6. 代码性能审查
    - if: "变更涉及循环体、并发容器、同步块、Stream API 链式调用或大数据量处理"
      trigger_skills: [performance-review]
    - if: "变更仅为简单字段新增或静态文案修改"
      skip_skills: [performance-review]
      
    # 7. 配置文件审查
    - if: "变更包含 .yml, .properties, .xml 等配置文件"
      trigger_skills: [config-review]
    - if: "变更仅涉及 Java 源码"
      skip_skills: [config-review]
      
    # 8. 日志规范审查 (分级触发逻辑)
    - if: "变更文件包含 logback-spring.xml 或 logback.xml"
      force_trigger: [logging-review(深度Logback审查模式)]
    - if: "Java 代码中新增/修改 Logger 使用或日志打印语句"
      trigger_skills: [logging-review(基础SLF4J审查模式)]
    - if: "未涉及日志配置及 Logger 调用修改"
      skip_skills: [logging-review]
      
    # 9. 代码注释审查
    - if: "变更涉及新增/修改 public 方法或核心业务类"
      trigger_skills: [comment-review]
    - if: "变更仅为内部私有方法重构或配置文件修改"
      skip_skills: [comment-review]

技能列表: 
  - functional-logic-review
  - flow-diagram-review
  - java-style-review
  - database-review
  - middleware-review
  - performance-review
  - config-review
  - logging-review
  - comment-review

报告输出格式:
  - severity: [BLOCKER / CRITICAL / MAJOR / MINOR / INFO]
  - location: 文件路径:行号
  - rule_id: 违规规则编号
  - description: 具体问题与根因分析
  - suggestion: 修复建议及重构代码示例

```

### 3\.2 九大 Skill 定义

### 九大 Skill 详细定义与范式

#### Skill 1：功能逻辑审查（functional\-logic\-review）

目标：确保代码实现与需求一致，逻辑无漏洞。

审查点：

- 核心业务流程是否完整（如订单状态流转）

- 异常路径处理是否遗漏

- 并发场景下的线程安全性

- 死循环、空指针等潜在缺陷

Skill 范式：

```YAML
skill_name: functional-logic-review
trigger: PR 涉及 service 层或核心业务代码
steps:
  1. 提取变更方法的输入/输出与状态改变
  2. 对照需求文档或接口注释，判断边界条件覆盖
  3. 检查是否存在未处理的异常分支
  4. 标记逻辑脆弱点，给出重构建议
output:
  - severity: 阻塞/警告
  - location: 类名.方法名
  - description: 具体问题与修复示例
```

#### Skill 2：功能流程图审查（flow\-diagram\-review）

目标：验证代码复杂度与可读性，要求复杂逻辑必须有流程图或状态图说明。

审查点：

- 圈复杂度 \&gt; 10 的方法是否提供了流程图注释或文档

- 状态机是否与设计图一致

- 代码分支是否能还原为清晰的流程

Skill 范式：

```YAML
skill_name: flow-diagram-review
steps:
  1. 分析方法的控制流
  2. 自动生成文字版流程图（如 Mermaid 语法）
  3. 对比需求文档中的流程，或提示人工补充流程图
  4. 若复杂度超标且无注释，标记为警告
```

#### Skill 3：代码规范审查（java\-style\-review）

目标：严格遵循《阿里巴巴 Java 开发手册》及团队补充规范，涵盖接口规范。

审查点：

- 命名风格、代码格式、OOP 规约、集合处理、控制语句

- 接口规范：

    - RESTful URL 使用复数名词（如 `/users` 而非 `/getUser`）

    - HTTP 方法语义正确（GET 查询、POST 创建、PUT/PATCH 更新、DELETE 删除）

    - 统一返回结构（`Result\&lt;T\&gt;` 含 code、message、data）

    - Controller 参数必须使用 `@Valid` 或 `@Validated` 校验

    - API 版本管理及废弃接口标注

Skill 范式：

```YAML
skill_name: java-style-review
tools_required: [read_file, run_shell]
steps:
  1. 扫描变更的 .java 文件
  2. 按规则集逐项检查（包括接口规范）
  3. 针对 Controller 核对 URL 路径、HTTP 方法与返回结构
  4. 输出违规项位置、规则编号和修复建议
```

#### Skill 4：数据库代码审查（database\-review）

目标：保障 SQL 性能、安全及 ORM 使用规范。

审查点：

- 禁止 `SELECT \*`

- 多表关联索引、SQL 注入防护（`\#\{\}` 与 `$\{\}`）

- 事务传播行为合理性

- 避免循环中执行数据库操作

Skill 范式：

```YAML
skill_name: database-review
steps:
  1. 提取 Mapper XML 或 Repository 方法中的 SQL
  2. 使用 Explain 计划分析性能
  3. 检查参数绑定方式、批量操作
  4. 验证事务边界与异常回滚
```

#### Skill 5：中间件代码审查（middleware\-review）

目标：确保 RabbitMQ、Redis、Elasticsearch 等使用规范。

审查点：

- RabbitMQ：消息确认、死信队列、幂等性

- Redis：缓存防护、过期时间、禁止 `keys \*`

- Elasticsearch：深分页限制、索引映射、查询性能

- 连接资源释放、连接池配置

Skill 范式：

```YAML
skill_name: middleware-review
trigger: 代码中出现 RabbitTemplate、RedisTemplate、RestHighLevelClient 等
steps:
  1. 识别使用的中间件类型
  2. 按最佳实践清单逐项核对
  3. 验证异常重试与降级策略
  4. 输出风险项及改进建议
```

#### Skill 6：代码性能审查（performance\-review）

目标：识别可能引起性能瓶颈的代码写法。

审查点：

- 循环内频繁创建对象

- 字符串拼接使用 `StringBuilder`

- Stream API 滥用、数据库 N\+1 问题

- 不必要同步块、循环中调用外部服务

- 大数据量集合未指定初始容量

Skill 范式：

```YAML
skill_name: performance-review
trigger: 涉及循环、并发、数据库操作的代码
steps:
  1. 扫描循环体，检测对象创建和 IO 调用
  2. 分析 Stream 链，提示重构点
  3. 检查关联查询配置，防止 N+1
  4. 评估同步代码块影响范围
  5. 输出性能风险及优化方案
output_schema:
  severity: WARN
  file: 路径
  line: 行号
  message: 性能问题描述
  suggestion: 推荐写法示例
```

#### Skill 7：配置文件审查（config\-review）

目标：配置文件安全、合理。

审查点：

- 敏感信息加密存储

- 环境差异化配置隔离

- 线程池、连接池参数合理

- 无用配置项清理

Skill 范式：

```YAML
skill_name: config-review
steps:
  1. 扫描变更的配置文件
  2. 检查 password/secret/key 等硬编码
  3. 检查 spring.profiles.active 设置
  4. 对可疑配置项提出警告
```

#### Skill 8：日志规范审查（logging\-review）

目标：日志级别、内容、框架配置符合线上排障要求，强制遵循 Logback 规范。

审查点：

1. 基础规范：使用 SLF4J 门面，禁止 `System\.out`；日志级别正确；关键出入口与第三方调用打点。

2. Logback 框架规范【新增】：

    - 配置文件：必须使用 `logback\-spring\.xml` 而非 `logback\.xml`，以支持 Spring Profile 环境差异化。

    - 异步日志：生产环境必须配置 `AsyncAppender`，且须设置 `neverBlock=true` 防止日志阻塞业务线程，配置合理的队列容量与丢弃策略。

    - MDC 链路追踪：在网关或拦截器中注入 traceId 至 MDC，并在 `pattern` 中输出，确保分布式链路日志可串联。

    - 滚动策略：必须配置基于时间与大小的滚动策略 `SizeAndTimeBasedRollingPolicy`，设置最大保留天数/总大小上限防磁盘打满。

    - 异常堆栈：禁止 `e\.printStackTrace\(\)`，必须使用 `log\.error\(\&\#34;desc\&\#34;, e\)` 确保完整堆栈进入日志文件。

Skill 范式：

```YAML
skill_name: logging-review
trigger: 代码中出现 Logger 声明或配置文件变更为 logback 相关
steps:
  1. 搜索 Logger 使用，检查是否使用 private static final 及 SLF4J 门面
  2. 扫描代码中的 System.out/printStackTrace 并标记为 BLOCKER
  3. 读取 logback-spring.xml，校验 Profile 区分、AsyncAppender 配置（neverBlock/queueSize）与滚动策略
  4. 检查关键业务方法是否缺失 MDC traceId 注入点
  5. 校验日志占位符与参数匹配，防止抛出异常影响主流程
  6. 输出规范报告，提供 logback 配置优化模板

```

#### Skill 9：代码注释审查（comment\-review）

目标：关键位置必须有清晰注释。

审查点：

- public 类和方法必须有 Javadoc

- 复杂逻辑需要行内注释说明“为什么”

- 魔法值用常量代替并注释

- 注释与代码同步更新

Skill 范式：

```YAML
skill_name: comment-review
steps:
  1. 提取新增/修改的 public API
  2. 检查 Javadoc 完整性
  3. 在圈复杂度高的代码段判断是否有解释性注释
  4. 报告缺失注释的位置，生成注释模板建议
```



**AI Coding 的未来，不是取代开发者，而是让我们从“写代码的人”变成“定义规则与架构的人”。**



