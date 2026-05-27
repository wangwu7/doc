# AI Coding 总结——从工具架构到工程落地，再到质量保障

> “AI 生成了 200 行代码，你敢直接合入主分支吗？”
> 
> 

AI 写代码越来越快，但工程落地中我们遇到了三个扎心的痛点：

1. 肉眼审查困境：AI 一次抛出海量代码，根本看不过来，逻辑漏洞全靠猜；

2. 存量代码信任危机：改老代码时，不知道它会不会悄悄引入副作用；

3. 需求传达难题：复杂业务规则如何精准告诉 AI？口头描述总漏边界。

这三个问题指向同一个根因：AI 能写，但没人保证它对。

于是我们构建了三道工程化闸门：架构分工、TDD 把关、代码审查兜底。

---

## 架构：让 AI 像团队一样分工

### 1\.1 核心问题：单一 Agent 的上下文困境

让一个通用 Agent 包揽所有事——它会记混、串话、遗忘。我们需要的不是“全栈超人”，而是 三种可组合的组织形态。

### 1\.2 三种形态速查

### 1\.3 实战：订单模块拆分

我们怎么用这套体系？一张图看懂：

text

架构师 Agent → 定义包结构、接口契约、数据库 Schema    │    ▼┌──────────────────────────────┐│ 并行开发 Sub\-agents         ││  Controller \| Service \| Mapper│└──────────────────────────────┘    │    ▼集成 Agent → 解决 Maven 冲突、Bean 注入    │    ▼审查 Agent → 触发九大 Skill 自动审查

效果：原本串行开发需要一整天，现在 3 个 Agent 并行，加上自动审查，一上午收口，接口一致性零偏差。

选型口诀：

- 任务明确可委派 → Sub\-agent

- 需要多角色协商博弈 → Agent Team

---

## TDD：让 AI 拥有可验证的目标

### 2\.1 三个痛点的解：测试即靶心

面对“肉眼审不过来、存量代码不敢改、需求传不到位”，我们找到的共同解是—— 把测试当成 AI 的靶子。

TDD × AI 的本质：

- 人写测试 → 定义意图与边界

- AI 实现代码 → 自动迭代直到全部测试通过

- 信任建立在绿色测试上，而不是“代码看起来挺好”

### 2\.2 AI TDD 五步闭环

1. 测试人员编写结构化测试用例（场景 \+ 输入 \+ 预期）

2. AI 生成 JUnit 5 \+ Mockito 测试代码 → 必须暂停，人工确认

3. 确认后运行测试，必须看到红灯（失败）

4. AI 生成最简实现代码，循环直到全绿

5. AI 执行重构（提取常量、优化命名），全量测试再次通过

两条铁律：

- 第 2 步的人工确认绝不可跳过

- 实现阶段绝对不能修改测试代码

### 2\.3 Before / After 对比

> 我们基于 Claude Code 的 `/tdd` 命令，封装了 Java 专用 Skill `testcase\-driven\-tdd`，团队可复用（详见附录 A）。
> 
> 

---

## 代码审查：让 AI 互相把关

### 3\.1 新挑战：人工 Review 跟不上 AI 产出

当 Sub\-agent 团队每天提交大量 PR 时，人肉审查就瘫痪了。Java 后端涉及分层、数据库、中间件、安全等众多维度，单靠人极易遗漏。

我们的对策：打造一个 java\-code\-reviewer Agent，内聚十大审查 Skill，并加入成本控制设计。

### 3\.2 核心设计：变更域感知路由

九个 Skill 全跑一遍既贵又慢。我们在 Agent 中加入了智能调度层，根据 git diff 内容按需触发：

示例：

- 只改了 `application\.yml` → 仅触发 `config\-review` \+ `security\-review`

- 改了 Mapper XML → 触发 `database\-review` \+ `performance\-review`

- 改了 logback\-spring\.xml → 强制深度 `logging\-review`

- 动了核心 Service → 触发 `functional\-logic\-review` \+ `security\-review`

效果：单次 PR 审查 Token 消耗下降 70%，拦截率保持不变。

### 3\.3 十大 Skill 一览表

我们对 Skill 做了一轮精炼：合并重叠项，补强安全与测试缺失，最终形成十大审查 Skill。

> 第 9 项 `security\-review` 默认 BLOCKER 级别，安全问题直接阻断合入。
> 
> 

### 3\.4 案例：Logback 日志救火

线上事故：服务日志同步写盘，未配滚动策略，导致磁盘打满。
我们将规则加入 `logging\-review` Skill，之后任何 PR 动到日志配置，都会自动检查：

- ❌ 禁止 `System\.out` 和 `e\.printStackTrace\(\)`

- ✅ 必须使用 `logback\-spring\.xml`，配置 `AsyncAppender`，`neverBlock=true`

- ✅ 必须配置 `SizeAndTimeBasedRollingPolicy`，限制总大小

- ✅ 必须在拦截器注入 `traceId` 到 MDC

效果：该规范上线后，日志配置类线上问题 0 发生。

---

## 收尾：定义规则，而非堆砌代码

回顾三道闸门：

- 架构分工 → 定义协作规则（谁干什么）

- TDD 把关 → 定义意图规则（代码应该是什么样）

- 代码审查兜底 → 定义质量规则（代码不能是什么样）

AI Coding 的未来，不是取代开发者，而是让我们从“写代码的人”变成“定义规则与架构的人”。

---

## 附录 A：`testcase\-driven\-tdd` Skill 范式

yaml

skill\_name: testcase\-driven\-tdddescription: 接收测试人员提供的结构化测试用例，按 TDD 模式生成测试代码和实现代码inputs:  \- test\_cases: 列表，每项包含场景描述、输入、预期结果  \- target\_class: 待实现类全限定名  \- package\_base: 测试类包路径steps:  1\. 解析测试用例，生成 JUnit 5 \+ Mockito 测试类（覆盖所有用例）  2\. 暂停，要求人工确认测试代码是否正确  3\. 确认后，运行测试确认为红灯  4\. 生成最简实现类，运行测试，若失败则分析原因并修正，循环直到全部测试通过  5\. 执行重构（提取常量、优化命名等），重构后全量测试通过  6\. 输出生成的文件路径和测试结果constraints:  \- 步骤2必须经人工确认，不得跳过  \- 实现阶段绝对不能修改测试代码  \- 仅生成测试用例要求的行为，不添加额外功能

---

## 附录 B：`java\-code\-reviewer` Agent 定义（含变更域感知路由）

yaml

agent\_name: java\-code\-reviewerrole: Java 后端代码审查专家context:  \- 阿里巴巴 Java 开发手册  \- Spring Boot 最佳实践  \- 项目 claude\.mdtools: \[read\_file, list\_files, git\_diff, run\_shell\]trigger: Git PR/MR 提交事件change\_aware\_routing:  description: 根据 git diff 变更文件与内容，动态筛选需执行的 Skill，控制成本  rules:    *\# functional\-logic\-review*    \- if: \&\#34;变更文件涉及 Service 层或核心业务状态机\&\#34;      trigger\_skills: \[functional\-logic\-review\]    \- if: \&\#34;变更仅涉及 Controller/DTO 或纯配置文件\&\#34;      skip\_skills: \[functional\-logic\-review\]    *\# api\-design\-review*    \- if: \&\#34;变更涉及 Controller 或接口定义类\&\#34;      trigger\_skills: \[api\-design\-review\]    *\# java\-style\-review \(含 Javadoc/注释\)*    \- if: \&\#34;变更包含 \.java 文件\&\#34;      trigger\_skills: \[java\-style\-review\]    *\# database\-review*    \- if: \&\#34;变更涉及 Mapper XML, Repository, Entity\&\#34;      trigger\_skills: \[database\-review\]    *\# middleware\-review*    \- if: \&\#34;代码 diff 出现 RabbitTemplate/RedisTemplate/RestHighLevelClient 等\&\#34;      force\_trigger: \[middleware\-review\]    *\# performance\-review*    \- if: \&\#34;变更涉及循环体、并发、批量处理\&\#34;      trigger\_skills: \[performance\-review\]    *\# config\-review*    \- if: \&\#34;变更包含 \.yml/\.properties/\.xml 配置文件\&\#34;      trigger\_skills: \[config\-review\]    *\# logging\-review \(分级触发\)*    \- if: \&\#34;变更文件为 logback\-spring\.xml 或 logback\.xml\&\#34;      force\_trigger: \[logging\-review\(深度Logback审查\)\]    \- if: \&\#34;Java 代码中新增/修改 Logger 使用\&\#34;      trigger\_skills: \[logging\-review\(基础SLF4J审查\)\]    *\# security\-review \(强制\)*    \- if: \&\#34;任何 Java 文件或配置文件变更\&\#34;      force\_trigger: \[security\-review\]    *\# test\-coverage\-review*    \- if: \&\#34;变更涉及 Service 层或核心业务方法\&\#34;      trigger\_skills: \[test\-coverage\-review\]report\_format:  severity: \[BLOCKER, CRITICAL, MAJOR, MINOR, INFO\]  location: \&\#34;文件路径:行号\&\#34;  rule\_id: \&\#34;违规规则编号\&\#34;  description: \&\#34;具体问题与根因\&\#34;  suggestion: \&\#34;修复建议及代码示例\&\#34;

---

## 附录 C：十大 Skill 详细范式

### Skill 1：functional\-logic\-review

yaml

skill\_name: functional\-logic\-reviewdescription: 确保核心业务逻辑正确，无流程漏洞、线程安全问题；复杂方法自动生成流程图trigger: PR 涉及 Service 层或核心业务代码steps:  1\. 提取变更方法的输入/输出与状态变化  2\. 对照需求文档或接口注释，检查边界条件覆盖  3\. 验证异常路径处理是否遗漏  4\. 检查并发场景下的线程安全性（锁、原子操作）  5\. 若方法圈复杂度 \&gt;10 或嵌套 \&gt;3 层，自动生成 Mermaid 流程图并校验  6\. 标记逻辑脆弱点，给出重构建议output:  severity: 阻塞/警告  location: 类名\.方法名  description: 具体问题与修复示例

### Skill 2：api\-design\-review

yaml

skill\_name: api\-design\-reviewdescription: 确保 REST API 设计符合规范，统一返回体与参数校验trigger: 新增或修改 Controller、DTO 类steps:  1\. 检查 URL 是否使用复数名词，路径层次合理  2\. 验证 HTTP 方法语义：GET 查询、POST 创建、PUT/PATCH 更新、DELETE 删除  3\. 检查返回类型是否统一封装为 Result\&lt;T\&gt;（含 code, message, data）  4\. 检查 Controller 入参是否使用 @Valid 或 @Validated 校验  5\. 检查是否有 API 版本管理或废弃标记output:  severity: MAJOR  location: 类名\.方法名  suggestion: 修正示例

### Skill 3：java\-style\-review

yaml

skill\_name: java\-style\-reviewdescription: 遵循《阿里巴巴 Java 开发手册》及团队补充规范，包含命名、OOP、集合处理、Javadoc 注释tools\_required: \[read\_file, run\_shell\]steps:  1\. 扫描变更的 \.java 文件  2\. 按规则集逐项检查（命名风格、代码格式、控制语句）  3\. 检查所有 public 类/方法是否有完整 Javadoc  4\. 检查魔法值是否用常量代替并注释  5\. 输出违规项位置、规则编号和修复建议

### Skill 4：database\-review

yaml

skill\_name: database\-reviewdescription: 保障 SQL 性能、安全及 ORM 使用规范trigger: 变更涉及 Mapper XML、Repository、Entitysteps:  1\. 提取所有 SQL 语句（XML 或注解）  2\. 检查是否使用 SELECT \*，强制指定列名  3\. 验证参数绑定方式（*\#\{\} 防止注入，$\{\} 需说明理由）*  4\. 分析事务传播行为及回滚策略  5\. 检测循环中数据库操作，建议批量改写  6\. 输出 Explain 建议与修复方案

### Skill 5：middleware\-review

yaml

skill\_name: middleware\-reviewdescription: 确保 RabbitMQ、Redis、Elasticsearch 等中间件使用规范trigger: 代码中出现 RabbitTemplate、RedisTemplate、RestHighLevelClient 等steps:  1\. 识别使用的中间件类型  2\. 按最佳实践清单核对：     \- RabbitMQ：消息确认机制、死信队列、消费幂等     \- Redis：缓存穿透/击穿防护、设置过期时间、禁止 keys \* 命令     \- Elasticsearch：深分页限制、索引映射、查询性能优化  3\. 验证连接资源释放及连接池配置  4\. 输出风险项及改进建议

### Skill 6：performance\-review

yaml

skill\_name: performance\-reviewdescription: 识别可能导致性能瓶颈的代码写法trigger: 涉及循环、并发、数据库批量操作steps:  1\. 扫描循环体，检测对象创建、IO 调用和数据库访问  2\. 分析 Stream 链，提示是否有简化或短路机会  3\. 检查关联查询，防止 N\+1 问题  4\. 评估同步块范围是否过大  5\. 检查集合类是否指定初始容量  6\. 输出优化方案及推荐写法

### Skill 7：config\-review

yaml

skill\_name: config\-reviewdescription: 配置文件安全、合理，无硬编码敏感信息trigger: 变更涉及 \.yml/\.properties/\.xml 配置文件steps:  1\. 扫描所有变更的配置文件  2\. 检查是否包含 password/secret/key 等硬编码  3\. 检查 spring\.profiles\.active 是否正确环境隔离  4\. 检查线程池、连接池参数合理性  5\. 提示无用或重复配置项

### Skill 8：logging\-review

yaml

skill\_name: logging\-reviewdescription: 日志级别、内容、框架配置符合线上排障要求，强制遵循 Logback 规范trigger: Java 代码中新增/修改 Logger 使用，或 logback 配置文件变更steps:  1\. 搜索 Logger 使用，检查是否使用 private static final 及 SLF4J 门面  2\. 扫描代码中的 System\.out/printStackTrace，标记为 BLOCKER  3\. 读取 logback\-spring\.xml，校验：     \- 必须使用 logback\-spring\.xml（支持 Profile）     \- 生产环境必须配置 AsyncAppender，neverBlock=true     \- 配置 SizeAndTimeBasedRollingPolicy，限制总大小     \- 日志 pattern 中包含 traceId（从 MDC 获取）  4\. 检查关键业务方法是否缺失 MDC traceId 注入  5\. 校验日志占位符与参数数量匹配  6\. 输出规范报告，提供 logback 配置优化模板

### Skill 9：security\-review（新增）

yaml

skill\_name: security\-reviewdescription: 覆盖常见 Web 安全漏洞，防止生产事故trigger: 任何 Java/配置文件变更，强制运行severity: BLOCKERchecks:  \- SQL 注入：检查 $\{\} 拼接、动态表名/列名白名单  \- 权限/越权：控制器方法缺失 @PreAuthorize 或资源归属校验  \- 敏感信息泄露：日志/响应体中打印手机号、身份证、token  \- 不安全反序列化：ObjectInputStream 或 fastjson autoType 滥用  \- 文件上传：未校验扩展名/MIME/大小，路径穿越  \- XSS/CSRF：富文本字段未转义，状态变更操作无 CSRF Tokenoutput:  must\_fix\_before\_merge: true

### Skill 10：test\-coverage\-review（新增）

yaml

skill\_name: test\-coverage\-reviewdescription: 确保新增代码有足够测试覆盖，断言有效trigger: PR 涉及 Service 层或核心业务方法变更steps:  1\. 检查新增/修改的 public 方法是否包含对应单元测试  2\. 计算行覆盖率 ≥70%，分支覆盖率 ≥60%（可配置）  3\. 分析断言质量：禁止只有 assertNotNull，需验证业务字段  4\. 检查 Mock 使用：不允许 mock 被测类自身的方法  5\. 若覆盖率不达标，返回详细缺失分支output:  severity: MAJOR  block\_on\_threshold: true

