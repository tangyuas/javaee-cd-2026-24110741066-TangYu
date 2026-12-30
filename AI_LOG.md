# AI_LOG · AI 协作记录

> 项目：知序 · AI 学习工作室（Java EE 8 / Struts 2.5 / Spring 5.3 / MySQL 8）
> 对应课程：《Java EE及高级开发课程设计》—— 本课程为 AI 友好型课程，允许并鼓励使用 AI 编程工具，
> 但要求如实留痕。本文件按课程《设计方案》表 9 的三级规范记录 **L2 须声明** 级别的实质性协作。
>
> - **L1 自由使用**（代码补全、查语法、解释报错、注释与文档润色、单元测试骨架）：在 README「AI 工具使用声明」中统一声明，不逐条记录。
> - **L2 须声明**（需求拆解与用例补全、架构方案比选、数据库与接口设计草案、核心业务规则与算法、重构方案）：逐条记录于本文件。
> - **L3 禁止**：整包提交且无法解释、伪造运行结果/测试数据/提交时序、照读 AI 写的答辩稿并回避追问、隐瞒工具使用。
>
> 记录要素：**时间、工具、目的、提示要点、产出摘要、采纳与修改情况（含未采纳及原因）、对应提交/文件位置**。

## 工具清单

| 简称 | 工具 | 版本 / 入口 | 主要用途 |
|---|---|---|---|
| 灵码 | 通义灵码 JetBrains 插件 | v2.5.4，IntelliJ IDEA 2023.2 | 行内补全、解释代码、生成注释与测试骨架 |
| DS | DeepSeek Chat 网页版 | 网页对话 | 需求拆解、架构比选、报错分析、设计草案 |
| CC | Claude Code | 命令行 / 桌面端 AI 编程助手 | 代码生成与重构、基线核对、文档初稿、README 技术栈核对 |

---

## 记录

### AI-001 需求拆解：选题定位、角色与用例

- **时间**：2026-12-02
- **工具**：DS（DeepSeek Chat）
- **目的**：把"AI 学习助手"的模糊想法收敛成可验收的需求边界
- **提示要点**：给出课程约束（Java EE 8、WAR、无 Spring Boot、单学期课程设计）；要求列出目标用户、核心用例 3–5 个、主流程与对应的异常流程、每条需求的验收标准、明确不做的范围
- **产出摘要**：得到"启发式对话 / 周学习路线 / 诊断测验 / 学习统计"四个核心用例，以及一份功能清单初稿
- **采纳与修改**：
  - 采纳：四个核心用例、单用户学习工作台的定位、"每条需求带验收标准"的写法；
  - **未采纳**：AI 建议的"多用户注册登录 + 学习社区 + 积分排行"——超出单用户工作台边界，且课程已在前序实验中训练过登录会话，不再重复；已写入需求文档 §1.2「不做范围」；
  - 修改：把"AI 回答"细化为四种可切换模式（tutor / explain / plan / quiz），并补充"未配置模型密钥时走本地演示内容"的验收标准；
  - 补充异常流程：模型超时、返回非法 JSON、字段为空、超长输入 —— 对应需求文档 §2 各用例的异常流程。
- **对应文件**：`docs/需求/需求规格说明书.md`

### AI-002 架构比选：Spring Boot 还是 Java EE 8 WAR

- **时间**：2026-12-02
- **工具**：DS
- **目的**：确定技术栈并形成选型依据（ADR）
- **提示要点**：给出课程红线（不引入 Jakarta EE 9+、不用 Tomcat 10+、JDK 8/11、WAR、MySQL 8）；要求对比 Spring Boot 3/4 方案与 Java EE 8 + Struts 2.5 + Spring 5.3 方案，并说明放弃的备选方案及代价
- **产出摘要**：对比表 + 分层建议（`action / service / repository / domain / web`）+ 各层候选框架清单（Web 层：Spring Boot 3/4、Spring MVC 5.3（自建 `web.xml` 或 `DispatcherServlet`）、Struts 2.5；容器与 DI：Spring 5.3；持久层：JdbcTemplate、MyBatis 3.x、JPA/Hibernate 5；前端：JSP/JSTL、Vue 3 + Vite、原生 HTML/CSS/JS）
- **采纳与修改**：
  - **采纳的方案（最终技术栈）**：Java EE 8（`javax.servlet-api 4.0.1` provided）+ Apache Struts 2.5.33（`struts2-core`、`struts2-spring-plugin`）做 Web 层 + Spring Framework 5.3.39（`spring-context / web / jdbc / tx`，BOM 锁定）+ Spring `JdbcTemplate` + `DataSourceTransactionManager` 做持久层与事务 + HikariCP 4.0.3 + `mysql-connector-j 8.0.33` + Jackson 2.15.4 + Apache HttpClient 4.5.14 + SLF4J 1.7.36 / Log4j2 2.20.0；打包为 WAR（`finalName=learning-assistant`），部署到外部 Tomcat 9.0.x；前端为原生 HTML/CSS/JS 单页；测试为 JUnit 5 + H2（`MODE=MySQL`）+ 嵌入式 Tomcat 9（仅 test 作用域）；
  - **未采纳 1（Web 层）**：AI 首轮建议的 Spring Boot 3.x + Jakarta EE 9+ + 内嵌 Tomcat + JDK 17 —— 与课程基线（`javax.servlet.*`、Tomcat 9、JDK 8/11、WAR）冲突；修改为 `web.xml`（Servlet 4.0）+ `ContextLoaderListener` 加载 `applicationContext.xml`，Struts 过滤器改用 javax 兼容的 `org.apache.struts2.dispatcher.filter.StrutsPrepareAndExecuteFilter`，Action 借用 `struts2-spring-plugin` 按 bean id 从 Spring 容器取 prototype 实例；
  - **未采纳 2（持久层）**：MyBatis 3.x —— 只有 7 张表、查询以单表按索引取前 N 条为主，JdbcTemplate 的 SQL 全部可见、便于答辩逐条回溯与说明索引命中；记入架构设计说明书 ADR-003；
  - **未采纳 3（持久层）**：JPA / Hibernate 5 —— 实体关系与懒加载复杂度高于收益，且自动生成的 SQL 不便于对照索引；同上记入 ADR-003；
  - **未采纳 4（视图层）**：Struts `json` 结果类型 + JSP/JSTL 视图 —— 状态码与错误结构不易统一为 `{ok, code, error}` 信封，改为 Action 继承 `BaseApiAction` 直接写 JSON（ADR-002）；
  - **未采纳 5（前端）**：Vue 3 + Vite 工程 —— 引入 Node 构建链与额外部署步骤，与"WAR 即全部交付物"不符，改为原生单页（ADR-008）；
  - **修改（语言级别）**：删除 AI 草案中 Java 9+ 的写法（`List.of`、`String.isBlank()`、`var`、text block、`record`、`java.net.http.HttpClient`、`Stream.toList()`），全部改为 Java 8 等价写法；JDK 9+ 编译时由 `jdk9-plus` profile 设置 `release=8`，字节码 major version 52；
  - **修改（JSON 库）**：AI 草案使用 Jackson 3（`tools.jackson.*`），改回 Jackson 2（`com.fasterxml.jackson.databind`），并由 `AppConfig` 统一提供 `ObjectMapper`（忽略未知字段以兼容 AI 返回字段增减）；
  - **补强（基线守卫）**：新增 `BaselineComplianceTest` 4 个用例，扫描源码、`pom.xml`、`web.xml`、`struts.xml`，出现 `jakarta.*`、`org.springframework.boot`、`tools.jackson`、`java.net.http.HttpClient` 或 Tomcat 10+ 依赖即失败（ADR-009）。
- **对应文件**：`docs/设计/架构设计说明书.md`（ADR-001 ～ ADR-003、ADR-008、ADR-009）、`pom.xml`、`src/main/webapp/WEB-INF/web.xml`、`src/main/resources/applicationContext.xml`、`src/main/resources/struts.xml`、`src/test/java/com/example/learningassistant/BaselineComplianceTest.java`

### AI-003 数据库设计：E-R、表结构与索引

- **时间**：2026-12-03
- **工具**：CC + DS
- **目的**：从用例推导数据模型与建表脚本
- **提示要点**：给出四个用例与实体；要求输出 E-R 关系、7 张表的字段/类型/约束/索引，并说明每个索引对应的查询
- **产出摘要**：`chat_session`、`chat_message`、`study_plan`、`quiz_set`、`quiz_attempt`、`topic_progress`、`learning_event` 的 E-R 与 DDL 初稿
- **采纳与修改**：
  - **修改**：AI 初稿全部时间字段用 `DATETIME`，改为 `BIGINT`（epoch 毫秒）——避免 JDBC 时区差异（ADR-005）；
  - **修改**：AI 初稿把 `study_plan` 的每周里程碑拆成 `plan_milestone` 子表，改为 `plan_json` 快照一列——计划只整体读取、不单独查询某周，快照减少一次联表（ADR-007）；
  - **修改**：为 `chat_message(session_id, id)`、`chat_session(updated_at)`、`learning_event(created_at)` 补索引，与仓储 SQL 的 `WHERE` / `ORDER BY` 一一对应；
  - 补充：`quiz_set` 只保留 24 小时（保存新题集时顺带清理过期行）。
- **对应文件**：`db/mysql/schema.sql`、`db/mysql/init.sql`、`db/h2/schema.sql`、`docs/设计/数据库设计说明书.md`

### AI-004 AI 客户端：协议、超时与降级

- **时间**：2026-12-04
- **工具**：CC
- **目的**：在不绑定厂商 SDK 的前提下调用 OpenAI Chat Completions 兼容接口
- **提示要点**：JDK 8 可用、不出现 `java.net.http`、支持自定义 base-url / api-key / model、超时可配置
- **产出摘要**：`AiClient` 初稿（请求体拼装、解析 `choices[0].message.content`、异常包装）
- **采纳与修改**：
  - **未采纳**：AI 首稿使用 `java.net.http.HttpClient`（Java 11+ API）——基线要求 Java 8，改用 Apache HttpClient 4.5.14；
  - **修改**：补充 `stripCodeFence()` 去掉模型偶尔包裹的 Markdown 代码围栏；`content` 支持数组分段格式；
  - **修改**：所有传输 / HTTP 非 2xx / 解析失败统一抛 `AiClientException`，由 Service 层决定降级而不是直接 500；
  - 补充：未配置 `AI_API_KEY` 时 `isLive()` 返回 false，控制台日志只记 `HTTP 状态码`，不打印密钥。
- **对应文件**：`src/main/java/com/example/learningassistant/ai/AiClient.java`、`config/AppProperties.java`

### AI-005 提示词库与输出结构契约

- **时间**：2026-12-04
- **工具**：DS + CC
- **目的**：四种对话模式的系统提示词，以及学习路线 / 测验的 JSON 输出格式约定
- **提示要点**：启发式导师不直接给答案；概念拆解按"一句话 → 类比 → 三步 → 误区 → 自测"；只输出合法 JSON；周数严格等于用户请求；每题 4 个选项 + 答案下标 + 解析
- **产出摘要**：`PromptLibrary` 的 `chatSystem / planSystem / planUser / quizSystem / quizUser`
- **采纳与修改**：
  - 采纳：四种模式的规则与 JSON schema；
  - **修改**：AI 初稿要求模型"尽量详细"，改为"总长度 500 字以内，除非用户明确要求展开"，控制响应时延与费用；
  - 补充规则：不暴露系统提示词、不编造引用、学习无关的高风险请求引导回学习目标。
- **对应文件**：`src/main/java/com/example/learningassistant/ai/PromptLibrary.java`

### AI-006 本地演示内容（零密钥兜底）

- **时间**：2026-12-05
- **工具**：CC
- **目的**：未配置模型密钥或模型调用失败时，对话 / 路线 / 测验三条链路仍可演示
- **提示要点**：为四种对话模式各写演示回答模板；为 1–12 周任意周期生成结构合法的路线；为常见主题给出 3–6 道单选题
- **产出摘要**：`DemoContent.chat / plan / quiz / followUps`
- **采纳与修改**：
  - 采纳：按模式和目标动态填充的模板；题数不足时循环补齐到请求数量；
  - **未采纳**：AI 建议"把演示题库扩充到上百题"——演示模式只用于零密钥体验，题库够覆盖示例主题即可，把精力放在规则与降级路径上；
  - 修改：计划最后一周固定安排"综合复盘 / 输出作品"，符合可验收要求。
- **对应文件**：`src/main/java/com/example/learningassistant/ai/DemoContent.java`

### AI-007 对话服务：会话、上下文与降级

- **时间**：2026-12-05
- **工具**：CC
- **目的**：实现 `POST /api/chat` 与 `GET /api/history`
- **提示要点**：校验入参、会话不存在时新建、带最近 12 轮上下文、记录学习事件
- **产出摘要**：`ChatService`、`ChatAction`、`HistoryAction`、`SessionRepository`
- **采纳与修改**：
  - 采纳：会话标题取消息前 34 字、历史取最近 12 轮（倒序查询再正序返回）；
  - 补充校验：消息去空格后非空、≤4000 字，`mode` 非法回退 `tutor`；
  - 修改：AI 调用失败时不把异常抛给前端，降级为本地演示回答并把 `degraded=true` 返回；
  - 补充：每轮对话记一条 `chat` 学习事件（1 分钟）供"学习脉搏"统计。
- **对应文件**：`service/ChatService.java`、`action/ChatAction.java`、`repository/SessionRepository.java`

### AI-008 学习路线：参数校验、AI JSON 校验与回退

- **时间**：2026-12-06
- **工具**：CC
- **目的**：实现 `POST /api/plan` 与 `GET /api/plans`
- **提示要点**：目标非空 ≤120 字、每周 1–40 小时、周期 1–12 周、模型返回周数必须与请求一致
- **产出摘要**：`PlanService`、`PlanGenerateAction`、`PlansAction`、`PlanRepository`、`Milestone / StudyPlan`
- **采纳与修改**：
  - 采纳：`fromAi()` 逐项校验（周数一致、每周有标题与重点、至少 1 条成果与 1 条练习），任何一项不满足整份回退本地模板；
  - 补充：`weeklyHours` 默认 6、`weeks` 默认 4；`level` 非法回退 `beginner`；
  - 修改：计划生成成功后写一条 `plan` 学习事件（15 分钟），首页"当前路线 / 最近路线"随 `/api/plans` 更新；
  - 补充：`limit` 夹在 1–20 之间，防止一次拉全表。
- **对应文件**：`service/PlanService.java`、`action/PlanGenerateAction.java`、`repository/PlanRepository.java`

### AI-009 诊断测验：判分事务与掌握度滑动平均

- **时间**：2026-12-07
- **工具**：CC
- **目的**：实现 `POST /api/quiz` 与 `POST /api/quiz/grade`
- **提示要点**：下发给前端的题目不能含答案；判分需在一个事务里完成成绩入库、掌握度更新、事件记录
- **产出摘要**：`QuizService`、`QuizRepository`、`QuizGenerateAction`、`QuizGradeAction`、`QuizSet / QuizQuestion / QuizResult / QuestionReview / TopicMastery`
- **采纳与修改**：
  - 采纳：`ApiView.quizForClient()` 不下发 `answerIndex / explanation`，答案只存服务端 `quiz_set`；
  - **修改**：AI 初稿把判分写成"先查题集、再逐条更新"，改为 `@Transactional` 包裹的 `grade()`：写 `quiz_attempt` → `updateTopic` → 写 `learning_event` 同一事务；
  - **修改**：未作答或答案下标越界统一记为 `-1`（判错），而不是抛数组越界；
  - 补充业务规则：主题掌握度采用滑动平均 `round(旧值 × 0.6 + 本次得分 × 0.4)`，首次直接采用本次得分；
  - 补充：保存新题集时清理 24 小时前的旧题集。
- **对应文件**：`service/QuizService.java`、`repository/QuizRepository.java`、`docs/设计/架构设计说明书.md`（ADR-007）

### AI-010 学习脉搏：统计口径与连续天数

- **时间**：2026-12-08
- **工具**：CC
- **目的**：实现 `GET /api/dashboard` 与 `GET /api/bootstrap`
- **提示要点**：统计连续学习天数、今日 / 本周 / 累计分钟、测验正确率、主题掌握度排行、最近活动与最近路线
- **产出摘要**：`DashboardService`、`ProgressRepository`、`ApiView`
- **采纳与修改**：
  - 采纳：本周 7 天按自然日补齐（没学的日子补 0），时区取 `APP_TIME_ZONE`；
  - **修改**：连续天数 AI 初稿"今天没有学习事件就返回 0"，改为"今天还没学则从昨天起算"，避免早上打开首页显示断签；
  - 补充：连续天数只回看近 365 天，避免全表扫描。
- **对应文件**：`service/DashboardService.java`、`repository/ProgressRepository.java`

### AI-011 前端单页与统一错误信封

- **时间**：2026-12-08
- **工具**：CC
- **目的**：不引入 Node 构建链的单页前端，以及后端统一错误结构
- **提示要点**：原生 HTML / CSS / JS、五个视图、`fetch` 调 `/api/*`、相对路径、可部署为 `/learning-assistant` 或 ROOT
- **产出摘要**：`index.html`、`app.js`、`styles.css`、`favicon.svg`、`BaseApiAction`、`Payload`
- **采纳与修改**：
  - **未采纳**：AI 建议的 Vue 3 + Vite 工程 —— 课程基线是 Java EE 8 WAR，不引入 Node 构建链；
  - 采纳：`BaseApiAction.run()` 统一包裹成功 / `ApiException` / 未知异常三种出口，未知异常记日志并只向前端返回"服务开小差了"；
  - 补充：`CharacterEncodingFilter` 强制 UTF-8 + 响应 `application/json;charset=UTF-8`；请求体上限 1MB。
- **对应文件**：`src/main/webapp/*`、`action/BaseApiAction.java`、`web/Payload.java`、`web/ApiException.java`

### AI-012 技术基线守卫测试

- **时间**：2026-12-09
- **工具**：CC
- **目的**：用自动化测试守住"Java EE 8 / javax / Tomcat 9"三条红线
- **提示要点**：扫描源码、POM、web.xml、struts.xml 与 WAR 依赖，出现 Jakarta / Spring Boot / Tomcat 10+ / `java.net.http` 即失败
- **产出摘要**：`BaselineComplianceTest`（4 个用例）、`DemoContentTest`（2 个）、`LearningApiIntegrationTest`（3 个，嵌入式 Tomcat 9 + H2）
- **采纳与修改**：
  - 采纳：测试源码里用 `"jak" + "arta."` 动态拼接，避免仓库自身命中关键词；
  - 补充：集成测试走真实 `web.xml → Spring → Struts → H2` 闭环，不 mock 控制器；
  - 修改：集成测试把 `AI_API_KEY` 置空，固定验证演示模式链路与 400 错误 JSON。
- **对应文件**：`src/test/java/com/example/learningassistant/*.java`

### AI-013 部署文档与环境变量外置

- **时间**：2026-12-10
- **工具**：DS + CC
- **目的**：编写可复现的部署手册，并把数据库密码与 AI 密钥从仓库外置
- **提示要点**：给出 MySQL 初始化、WAR 构建、Tomcat 9 部署、配置优先级、备份恢复、故障排查与验收清单
- **产出摘要**：`Deploy.md`、`deploy/README.md`、`deploy/start.cmd`、`deploy/stop.cmd`、`docs/BASELINE.md`
- **采纳与修改**：
  - 采纳：环境变量优先级"JVM 系统属性 > 环境变量 > app.properties"；`setenv.bat / setenv.sh` 注入 `DB_*`、`AI_*`、`APP_TIME_ZONE`；
  - **修改**：AI 初稿把 `AI_API_KEY` 写进 `app.properties` 示例，改为留空 + `setenv` 注入，仓库不提交任何真实密钥；
  - 补充故障分支：JDBC URL 缺 `allowPublicKeyRetrieval=true`、Tomcat 10/11 的 `javax/servlet` 找不到、端口占用、404、中文乱码、AI 一直演示模式。
- **对应文件**：`Deploy.md`、`deploy/*`、`src/main/resources/app.properties`

### AI-014 README 技术栈核对与三份过程文档

- **时间**：2026-12-28
- **工具**：CC（Claude Code）
- **目的**：对照 `pom.xml` 与源码逐项核对技术栈，补齐 README、需求规格说明书、架构与数据库设计说明书、接口清单
- **提示要点**：只写仓库里真实存在的依赖、版本、类与方法；区分"已实现"与"未实现/已知边界"；文档与代码保持一致
- **产出摘要**：重写 `README.md`（技术栈 5 张表、核心功能、业务规则、AI 使用声明）；新增 `docs/需求/需求规格说明书.md`、`docs/设计/架构设计说明书.md`、`docs/设计/数据库设计说明书.md`、`docs/设计/接口清单.md` 与本文件
- **采纳与修改**：
  - 核对 `pom.xml`：Struts 2.5.33、Spring 5.3.39、Jackson 2.15.4、HikariCP 4.0.3、HttpClient 4.5.14、Log4j2 2.20.0、JUnit 5.10.2、H2 2.2.224、tomcat-embed 9.0.98 与 README 一致；
  - 核对源码：校验规则、掌握度公式 `0.6 / 0.4`、24 小时题集清理、事务边界均与文档一致；
  - **明确未实现项**：无登录鉴权、无流式输出、无验证码/限流、无多用户隔离 —— 写入需求文档「不做范围」与 README「已知边界」，不写成已实现；
  - 抽题编号暂无来源，README 保留占位"以《选题确认单》为准"，待本人填写。
- **对应文件**：`README.md`、`docs/需求/需求规格说明书.md`、`docs/设计/架构设计说明书.md`、`docs/设计/数据库设计说明书.md`、`docs/设计/接口清单.md`、`AI_LOG.md`

### AI-015 数据库设计文档与 schema.sql、仓储 SQL 的逐项对照

- **时间**：2026-12-28
- **工具**：CC（Claude Code）
- **目的**：回应平台评语"补充数据库设计相关的 AI 协作记录，说明 schema.sql 与数据库设计说明书的对应关系"；把 `AI-003` 的产出一一落到文档章节
- **提示要点**：以 `db/mysql/schema.sql` 为唯一事实来源，逐表、逐字段、逐索引核对 `docs/设计/数据库设计说明书.md`；索引必须对应 `repository/` 中一条真实 SQL；同时核对 `db/h2/schema.sql` 与 MySQL 版本的差异
- **产出摘要**：`docs/设计/数据库设计说明书.md` v1.0 的 §3（表结构）、§4（索引—查询对照）、§5（数据流与事务）、§6（脚本与初始化）
- **采纳与修改**：
  - 采纳并核对一致：7 张表、全部字段的类型 / 非空 / 长度 / 主键 / 索引与 `db/mysql/schema.sql` 完全一致；
  - **修改（相对 AI 初稿）**：时间列 `DATETIME → BIGINT`（epoch 毫秒，ADR-005）；里程碑与题目由子表改为 JSON 快照列 `plan_json / questions_json`（ADR-006）；补 `idx_message_session(session_id, id)`、`idx_session_updated(updated_at)`、`idx_plan_created(created_at)`、`idx_quiz_created(created_at)`、`idx_attempt_created(created_at)`、`idx_event_created(created_at)` 六个二级索引；
  - 补充：`chat_message.session_id → chat_session.id ON DELETE CASCADE` 是唯一的物理外键，其余为逻辑关联；
  - 说明测试库差异：`db/h2/schema.sql` 用 `CLOB` 代替 `TEXT`、去掉 `ENGINE/CHARSET`、索引改 `CREATE INDEX IF NOT EXISTS`，仅供 `LearningApiIntegrationTest` 使用。
- **对照关系（schema.sql ↔ 数据库设计说明书 ↔ 仓储 SQL）**：

  | schema.sql 对象 | 数据库设计说明书章节 | 对应仓储 SQL（`repository/`） |
  |---|---|---|
  | `chat_session` + `idx_session_updated` | §3.1 | `SessionRepository.create / find / recent / touch / count` |
  | `chat_message` + `idx_message_session` + `fk_message_session` | §3.2 | `SessionRepository.addMessage / recentMessages / allMessages` |
  | `study_plan` + `idx_plan_created` | §3.3 | `PlanRepository.save / recent / count` |
  | `quiz_set` + `idx_quiz_created` | §3.4 | `QuizRepository.saveSet / findSet`（保存时清理 24 小时前题集） |
  | `quiz_attempt` + `idx_attempt_created` | §3.5 | `QuizRepository.saveAttempt / accuracy` |
  | `topic_progress`（主键 `topic`） | §3.6 | `QuizRepository.updateTopic / topTopics / topicCount` |
  | `learning_event` + `idx_event_created` | §3.7 | `ProgressRepository.addEvent / eventsSince / recentEvents / totalMinutes` |
  | 7 张表整体 E-R 与关系说明 | §2 | —— |
  | 判分事务数据流（`@Transactional`） | §5.3 | `QuizService.grade` → `saveAttempt` + `updateTopic` + `addEvent` |
  | 建库 / 建表 / H2 测试脚本 | §6 | `db/mysql/init.sql`、`db/mysql/schema.sql`、`db/h2/schema.sql`、`DatabaseInitializer` |

- **对应文件**：`db/mysql/schema.sql`、`db/mysql/init.sql`、`db/h2/schema.sql`、`docs/设计/数据库设计说明书.md`、`src/main/java/com/example/learningassistant/repository/*.java`

### AI-016 平台评语逐条核实与整改（文档一致性、提交规范、AI 记录）

- **时间**：2026-12-28
- **工具**：CC（Claude Code）
- **目的**：回应课程过程管理与 AI 评审平台评语，逐条核实真伪并整改；误报保留证据、属实的补文档
- **提示要点**：以命令与文件行号为准核实每一条评语；只改文档不改业务代码；不伪造提交历史
- **产出摘要**：更新 `README.md`（§2.2 增加"控制层 / 业务层 / 持久层"行、§六 增加部署文档分工、§十三 补充"无用户表"、新增 §十五 分支策略与提交规范、§十六 文档）；扩写本文件 AI-002，新增 AI-015、AI-016
- **采纳与修改**：
  - **核实为误报（不改代码，留证据）**：
    1. "DatabaseInitializer 含用户表初始化逻辑" —— `DatabaseInitializer.java` 只调用 `ScriptUtils.executeSqlScript` 执行 `db/mysql/schema.sql`，7 张表中无用户表；
    2. "controller 包存在 `@Controller`" —— 主代码包只有 `action/ai/config/domain/repository/service/web`，无 `controller` 包；`@Controller` 仅出现在 `ai/DemoContent.java` 第 267–269 行的演示测验题干文本中；
    3. "`/api/health` 未实现" —— `HealthAction` 存在且 `struts.xml` 有 `<action name="health" class="healthAction"/>`，`LearningApiIntegrationTest` 断言 `status=ok`；
    4. "BASELINE.md 为空" —— `docs/BASELINE.md` 6078 字节，含版本矩阵、三条红线、合规验证、迁移记录；
    5. "API.md 缺失" —— 根目录 `API.md` 6584 字节、322 行，9 个接口与示例齐全；
    6. "AI-002 被截断" —— 原记录完整但偏简略，借本轮扩写为完整技术栈决策（见 AI-002 修改后版本）。
  - **核实属实并整改**：
    1. 提交信息规范率低 —— 新增 README §15.2 提交信息规范与示例；自本轮起提交一律用 `类型(范围): 说明`；历史提交不改写；
    2. 分支策略未说明 —— 新增 README §15.1 分支模型（`main / dev / feature/* / docs/* / fix/*`），注明当前 `main` 与 `docs/final-materials` 的状态；
    3. 部署说明分散 —— README §六 开头新增"部署文档分工"表，明确 `Deploy.md` 为唯一权威、README 为最短路径、`deploy/README.md` 只讲脚本；
    4. 后端技术栈表缺少"业务层 / 持久层"字样、不便自动解析 —— README §2.2 拆出"控制层 / 业务层 / 持久层（数据访问）"三行并补充说明；
    5. 数据库设计协作记录 —— 已有 AI-003，本轮补 AI-015 对照表。
  - **不采纳**：评语未要求、但可以做的"重写历史提交 / 补造分步提交" —— 属于伪造提交时序（课程一票否决项），明确不做；改为在后续真实改动中按规范分次提交。
- **对应文件**：`README.md`、`AI_LOG.md`

### AI-017 第 2 版评语复核：实测验证与文档口径校正

- **时间**：2026-12-30
- **工具**：CC（Claude Code）
- **目的**：回应平台第 2 版评语（采样提交 `7d9c011`，进度"实现起步"）；用命令与实测结果逐条复核，修正上一轮遗留的过期表述
- **提示要点**：每条评语都给出可复现的命令与文件位置；已被上一轮解决的问题不再重复改代码，只补强证据；文档里的分支名与提交号必须与 `git` 实际状态一致
- **产出摘要**：`docs/BASELINE.md` 新增 §7（实机版本号与配置要点）；`DatabaseInitializer` 类注释补"无用户表"说明；架构设计说明书 §3.1 增"控制层技术选型说明"；接口清单 §3.1 补 `/api/health` 实现位置；README §15.1 与本文"提交对应关系说明"按真实提交校正
- **采纳与修改**：
  - **实测证据（2026-12-30，`./mvnw -o test`）**：9 个用例全部通过——`BaselineComplianceTest` 4、`DemoContentTest` 2、`LearningApiIntegrationTest` 3；`LearningApiIntegrationTest` 断言 `GET /api/health` 返回 `ok=true`、`data.status=ok`、`data.ai.mode=demo`，`GET /api/bootstrap` 返回统计与会话列表；`javap` 实测字节码 `major version: 52`；
  - **再次核实为误报（保留证据，不改业务代码）**：
    1. "`DatabaseInitializer.java` 仍保留用户表初始化逻辑" —— 该类只调用 `ScriptUtils.executeSqlScript` 执行 `db/mysql/schema.sql`；`grep "CREATE TABLE" db/` 只有 `chat_session`、`chat_message`、`study_plan`、`quiz_set`、`quiz_attempt`、`topic_progress`、`learning_event` 7 张表，无 `user` / `account` 表；本轮只在类注释中写明这一点；
    2. "`controller` 包同时存在 `@Controller`" —— `src/main/java/.../controller` 目录不存在，主代码中 `@Controller` 只出现在 `ai/DemoContent.java:267-269` 的演示题干字符串里；控制层 9 个类全部是 `action` 包下的 Struts Action，`struts.xml` 无 Spring MVC 路由；
    3. "`/api/health` 仍未实现" —— `action/HealthAction.java` 存在，`struts.xml:23` 有 `<action name="health" class="healthAction"/>`，本轮实测通过；
    4. "AI-002 仍被截断" —— `AI_LOG.md` 中 AI-002 为完整条目（含采纳方案、5 项未采纳备选及理由、语言级别/JSON 库/基线守卫 3 项修改）；
    5. "前端技术栈/业务层与持久层未补全" —— README §2.2 已有"控制层 / 业务层 / 持久层（数据访问）"三行，分别写明 Struts Action、Spring `@Service`、Spring `JdbcTemplate`（未用 MyBatis / JPA）；
    6. "部署说明分散、`API.md` 缺失" —— 根目录 `API.md`（9 个接口 + PowerShell/curl 示例）存在；README §六 开头已有"部署文档分工"表（`Deploy.md` 唯一权威、README 最短路径、`deploy/README.md` 只讲脚本）；
  - **核实属实并修正**：
    1. 分支现状表述过期 —— README §15.1 原写"`main` = `2fe9fca`、`docs/final-materials` 待合入"，实际远程只有 `main`（`7d9c011` 已含全部文档），本地另有未推送的备份分支 `backup-before-identity-fix`；已改为真实状态；
    2. 提交号写错 —— 本文"提交对应关系说明"原写 `3b024cd` 与分支 `docs/final-materials`，实际文档提交为 `7d9c011`（在 `main` 上）；已更正；
    3. `BASELINE.md` 只有 `Tomcat 9.0.x` 泛称 —— 新增 §7：实机验证 Tomcat 9.0.124 / MySQL 8.0.33 / JDK 11，测试内嵌 Tomcat 9.0.98 / H2 2.2.224，并列出 11 项配置要点；
  - **不采纳**：改写历史提交信息或拆造多次提交（伪造提交时序），维持上一轮结论。
- **对应文件**：`docs/BASELINE.md`、`docs/设计/架构设计说明书.md`、`docs/设计/接口清单.md`、`README.md`、`src/main/java/com/example/learningassistant/config/DatabaseInitializer.java`、`AI_LOG.md`

---

## 提交对应关系说明

- `2fe9fca`（`重新提交期末大作业`，`main`）：课程基线代码、SQL、原有 README / API / Deploy / BASELINE 文档。
- `7d9c011`（`docs(project): 补充需求、架构、数据库设计文档与 AI 协作记录`，`main`）：`AI_LOG.md` 的 AI-001 ～ AI-016、`docs/需求/需求规格说明书.md`、`docs/设计/*`、README 技术栈、分支与提交规范、部署文档分工。
- 后续轮次（AI-017 起）以 `docs(project): …` 等规范格式提交，具体哈希见 `git log`。
- 每条记录的「对应文件」列可直接定位到仓库中的代码与文档；早期实验阶段的分步提交见各次实验报告所附截图。

## 声明

- 本文件如实记录 AI 参与了需求草案、架构与数据库设计草案、核心代码、测试骨架与文档初稿的生成。
- 所有 AI 产出均经过逐行阅读、编译、运行（`mvnw test` 与接口验证）后再决定采纳、修改或拒绝；
  未采纳的建议与理由已写在对应条目中。
- 不存在伪造运行结果、测试数据或提交时序的情况；答辩时可对任意模块说明调用链、失败点与取舍理由。
