# ECC 使用案例 / erlang_migrate

> 本文是 erlang_migrate 独立仓库的可复制 ECC 场景库。每个案例的 A/B/C 是三种独立工作模式，执行时只复制其中一种。
>
> **使用约定**
> - 先核对当前仓库 HEAD、分支、工作树、未提交改动和远端状态；保留用户已有 WIP。
> - 修改前阅读 README.md、AGENTS.md、CLAUDE.md（若存在）、CHANGELOG.md、真实源码、测试与 CI。
> - 本仓库是 Erlang/OTP 数据库迁移库；数据库行为以实际驱动代码和真实数据库测试为准，不从 golang-migrate 的相似 API 推导未实现保证。
> - 默认不执行生产数据库写入，不运行真实环境的 up/down/goto/force/drop，不 commit、push、合并或发布；需要这些操作时另行取得明确授权。
> - 不得通过跳过测试、扩大 skip、伪造日志或只运行 mock 测试制造 PASS。
> - 报告真实命令、退出码、数据库版本、测试环境、结果、证据位置和未执行项。环境缺失必须标记 BLOCKED/NOT RUN。
> - 提示词中的源码路径是当前定位锚点，不是封闭清单；每次执行必须按当前 HEAD 重新定位。
>
> **全局案例编号：ECC-001 至 ECC-133。** 本仓库维护 ECC-126。

## 本仓库范围

本文件包含 erlang_migrate 数据库迁移场景 1 个：ECC-126。

## 案例清单

| 编号 | 案例 | A 新增功能 | B 优化复审 | C 独立测试 |
|---|---|---:|---:|---:|
| ECC-126 | 数据库迁移执行安全、版本治理与跨驱动一致性 | 90 分钟 | 75 分钟 | 60 分钟 |

时间是单次执行预算，不是完成保证。遇到真实数据库、权限、外部服务或产品决策缺口时应停在 BLOCKED，不得为满足预算而跳过验收。

## 数据库迁移

### ECC-126 · 数据库迁移执行安全、版本治理与跨驱动一致性

**场景：** 新增数据库驱动、改进迁移执行、修复迁移状态/锁/事务问题，或独立核验 PostgreSQL、MySQL、SQLite 的行为一致性。

**权威定位锚点：**
- 核心编排：src/erlang_migrate.erl
- 来源扫描：src/erlang_migrate_source.erl
- 驱动契约：src/erlang_migrate_driver.erl
- 数据库驱动：src/erlang_migrate_pg.erl、src/erlang_migrate_mysql.erl、src/erlang_migrate_sqlite.erl
- 单元测试：test/erlang_migrate_tests.erl、test/erlang_migrate_source_tests.erl、test/erlang_migrate_pg_tests.erl、test/erlang_migrate_mysql_tests.erl、test/erlang_migrate_sqlite_tests.erl
- 真实数据库测试：test/erlang_migrate_pg_integration_tests.erl、test/erlang_migrate_mysql_integration_tests.erl、test/erlang_migrate_sqlite_integration_it.erl
- CI：.github/workflows/ci.yml、test/integration/run.sh、test/integration/docker-compose.yml

**必须保护的设计边界：**
1. 每个迁移按 dirty=true → 执行 SQL → dirty=false 记账；异常中断留下 dirty 状态，不能擅自自动清除或自动猜测迁移已完成。
2. PostgreSQL 迁移文件可使用事务整体回滚；MySQL DDL 可能隐式提交，不能声称多语句迁移文件可整体回滚；SQLite 的事务行为以实际驱动实现和集成测试为准。
3. PostgreSQL/MySQL 使用数据库侧互斥机制；SQLite 使用 OTP global:set_lock，仅提供同一 Erlang 节点内互斥，不提供独立 VM 之间的分布式互斥。
4. Strict 模式的 strict_bootstrap 默认 backfill 会假设当前版本以下的迁移均已应用；若历史文件可能后合入，必须评估 strict_bootstrap => fail，不能把 backfill 说成无风险自动识别。
5. force/2 是显式修复记账状态，不会自动执行 SQL 来修复数据库结构；drop 是破坏性操作。
6. 迁移文件以合法的正整数版本和 .up.sql 扫描规则为准；非法 .up.sql 文件名应明确报错，不能静默跳过。
7. 三个数据库的 SQL、锁、事务和驱动错误必须分别验证，不得用 mock 结果代替真实数据库保证。

**A · 新增功能 · product-capability + contract-first + tdd-workflow + test-collaboration**

~~~text
$product-capability $contract-first $tdd-workflow $test-collaboration

业务场景：erlang_migrate 数据库迁移执行安全、版本治理与跨驱动一致性。本次需求：[填写新增驱动、迁移能力、状态机行为或缺陷修复目标]。目标数据库：[PostgreSQL / MySQL / SQLite / 新驱动]。

任务：在 erlang_migrate 中新增指定能力。

先核对当前 HEAD、工作树、README.md、AGENTS.md、CHANGELOG.md、src/、test/ 和 .github/workflows/ci.yml。优先检查 erlang_migrate.erl、erlang_migrate_source.erl、erlang_migrate_driver.erl 与三个现有驱动，明确当前 API、回调、锁生命周期、dirty 状态机、事务边界、Strict 历史和 CLI 行为。不得直接按 golang-migrate 的接口名称推断本项目已经具备相同实现或保证。

先写能力契约和失败测试，再做最小实现。若新增驱动，必须明确：
- 必需回调和可选回调，尤其 applied_versions/2 与 Strict 模式的兼容关系；
- 锁资源标识、获取超时、跨进程/跨节点范围、异常退出释放和连接断开行为；
- tracking table 的版本/dirty 表示、并发读写和初始化语义；
- 单条迁移 SQL 的事务边界、DDL 隐式提交限制、多语句执行和 COMMIT 失败处理；
- up/down/goto/version/force/drop/dry_run 对该驱动的完整行为；
- 驱动错误如何映射为稳定、可诊断的返回值。

保持版本号为正整数、迁移文件命名与扫描语义、dirty=true → SQL → dirty=false 状态机。不得自动清理 dirty、自动执行 force、重排已发布迁移或修改历史迁移文件。不得宣称 SQLite global:set_lock 可跨独立 VM 互斥；不得宣称 MySQL DDL 具备 PostgreSQL 式文件级事务回滚。

测试必须覆盖正常迁移、重复 up、部分 down、goto 双向、dirty 中断与 force 恢复、锁超时/并发、坏文件名、重复版本、缺失 down、事务失败和驱动差异。SQLite NIF 测试按 CI 的独立 VM 方式执行；PG/MySQL 必须使用隔离测试数据库，禁止连接生产数据库。

完成后运行与改动相关的 EUnit、真实数据库集成测试、compile、Dialyzer 和 CI 等价门禁。报告每种数据库实际执行的命令、版本、退出码和未覆盖项。只修改本次批准范围，不 commit、不 push、不合并、不发布、不执行生产迁移。
~~~

**B · 优化现有功能 / 新模型复审旧 AI 代码 · brownfield-retrospective + security-review + test-collaboration + verification-loop**

~~~text
$brownfield-retrospective $security-review $test-collaboration $verification-loop

业务场景：erlang_migrate 数据库迁移执行安全、版本治理与跨驱动一致性。复审范围：[填写具体模块、驱动、迁移状态机或缺陷]。

任务：由新一代 AI 模型独立复审现有实现，优先发现旧 AI 代码中的事务、锁、状态记账、错误处理和测试盲区；允许实施明确且行为保持的最小修复。

先核对当前 HEAD、工作树和 WIP，阅读 README.md、AGENTS.md、CHANGELOG.md、核心源码、驱动源码、测试及 CI。重建实际调用链：文件扫描 → 版本排序 → 获取锁 → 检查 dirty/current version → 写 dirty=true → 执行 SQL → 更新版本/Strict history → 释放锁。逐步检查异常分支和 after 清理逻辑。

重点独立审查：
- 获取锁后进程崩溃、连接断开、unlock 失败、锁超时和不同节点并发；
- SQL 执行成功但版本写入失败、版本写入成功但 COMMIT 失败、进程在 dirty 状态中断；
- PostgreSQL 文件级事务与 MySQL DDL 隐式提交之间的真实差异；
- SQLite 同节点 global lock 与跨 VM 文件写入之间的保证边界；
- down(N) 是否保留正确的前序版本，goto 的升降级路径是否完整；
- Strict history 回填、out-of-order 检测、strict_bootstrap=backfill/fail、force 重建及 dry_run；
- 非法迁移文件名、重复版本、孤立 down 文件、缺失 down 文件和 SQL 文件读取错误；
- 测试是否只 mock 驱动、是否缺少真实连接/真实锁/真实事务反例。

每个发现提供文件/函数/行号、可复现步骤、当前实际行为、风险、最小修复和对应回归测试。不要信任注释、旧模型自评或单测名称；以源码和执行证据为准。先记录改动前基线，再写失败测试，最后实施最小修复。

涉及默认 Strict 策略、迁移文件格式、已发布迁移、force/drop 行为或公共 API 语义时先请求确认。所有破坏性数据库实验只能使用新建的隔离测试库。禁止执行生产迁移、真实数据回滚或 drop。

运行 compile、相关 EUnit、SQLite 独立 VM 集成、可用的 PG/MySQL 集成、Dialyzer 和 CI 对应门禁。没有数据库服务或凭据时标 BLOCKED，不得把 mock 通过写成真实数据库通过。不 commit、不 push、不合并、不发布。
~~~

**C · 测试现有功能 / 独立验收 · test-collaboration + ai-regression-testing + verification-loop**

~~~text
$test-collaboration $ai-regression-testing $verification-loop

业务场景：erlang_migrate 数据库迁移执行安全、版本治理与跨驱动一致性。测试范围：[填写 API、驱动、迁移目录或缺陷]。

任务：不先修改业务实现，独立验证现有实现及旧 AI 生成代码。建立“需求/不变量 → 测试资产 → 命令 → 证据”矩阵。

先核对 HEAD、工作树、README.md、AGENTS.md、源码、全部测试入口和 CI。盘点已有 mock 测试、SQLite 真库测试、PostgreSQL/MySQL 集成测试；明确哪些会因环境变量未设置而跳过，哪些由 CI service container 执行。

至少检查：
- up/1、up/N、down/1、down/N、goto/2、version/1、force/2、drop/1、dry_run；
- dirty 标记前后、SQL 中途失败、版本更新失败、COMMIT 失败、进程中断后的状态；
- 并发迁移、锁超时、锁释放、不同连接和不同 Erlang VM 的互斥边界；
- PostgreSQL 整文件事务回滚、MySQL DDL 隐式提交、SQLite 事务和锁行为；
- Strict history、out-of-order、首次 bootstrap backfill/fail、force 重建；
- 文件名非法、版本重复、无 up 的 down、缺失 down、空文件、多语句、UTF-8 和目录不可读。

优先运行：
- rebar3 compile
- rebar3 as test eunit
- rebar3 as test eunit --module=erlang_migrate_sqlite_integration_it，并按 CI 设置 EM_SQLITE_IT=1
- 配置隔离 PostgreSQL/MySQL 服务后运行真实集成测试
- rebar3 as dev dialyzer

实际命令以当前 CI 和 rebar.config 为准，不得照抄后假设通过。逐项记录退出码、测试数、数据库版本、服务端日志和证据位置。无真实数据库环境时对应项标 BLOCKED/NOT RUN；不能把 mock、跳过或未执行算作 PASS。

发现缺陷先给最小复现和修复建议，不修改业务代码，不降低测试阈值，不扩大 skip，不执行生产 up/down/goto/force/drop，不 commit、不 push、不合并、不发布。
~~~

## 维护说明

- 本文件只维护 erlang_migrate 的 ECC-126；全局编号和跨仓入口由 Backend 主仓统一索引维护。
- 案例编号一经分配不随文件移动而变化；新增案例必须先确认全局编号未占用。
- 本文提示词不是测试结果或生产安全证明；验收必须绑定当前 commit、实际数据库版本、命令和原始执行证据。
