# 五问：not-contagion-just-time（2026-12-04） <!-- 来源: 用户本轮指令；题面唯一载体 `.agent-memory/prompts/five-questions.md` -->

题面唯一载体：`.agent-memory/prompts/five-questions.md:12-56`（来源: 该文件）；骨架：`gsm8k-self-evolve/notes/five-questions-2026-12-04.md:1-98`（来源: 该文件）；机器层基线 `.agent-memory/five-questions/not-contagion-just-time.md:3-25` 记信号分 `95.8`、级别 `auto`（来源: 该文件）。

本轮**只审不改**：未动源码/数据/配置，未 commit/push。`git -C not-contagion-just-time status --porcelain` 无输出，`git -C not-contagion-just-time rev-parse --short=12 HEAD` → `99e9f5fbbaea`（来源: 两条命令输出）。

底物探测：不是「数据/论文袋」，而是 Python 脚本仓库——`FILES_ALL=9 FILES_PROD_EVAL=8 FILES_TEST=1`、`LINES_TOTAL=2191 LINES_PROD_EVAL=2088 LINES_TEST=103`（来源: `nice -n 10 timeout 120s python3 /tmp/fq_nc_audit.py not-contagion-just-time` 输出）。结果 JSON/图不入库，README 自述「scripts only」（`README.md:8-15`、`:148-176`，来源: 该文件）。跑前 `nice -n 10 timeout 120s python3 scripts/resource-guard.py --check` → `EXIT=1`（预期，仅记录；来源: 命令输出），故重活全部 `nice -n 10` + `timeout ≤120s`。

## verifier（本轮实跑：命令原文 + 关键输出） <!-- 来源: 下列各行命令本身 -->

- `nice -n 10 timeout 120s python3 scripts/resource-guard.py --once --json` → `"level":"warn"`、原因 `"/ 已用 90.89% > 90.0%（剩 49.54G）"`；本机 `mem_avail_gb=4.26`、`cpu_temp=74.375`、`gpu_util=7.0`（来源: 该命令输出）。
- `cd not-contagion-just-time && nice -n 10 timeout 120s python3 -m pytest tests/ -q` → `14 passed in 0.05s`，`PYTEST_EXIT=0`；`python3 -m pytest --version` → `pytest 7.4.4`；`python3 -V` → `Python 3.12.3`（来源: 三条命令输出）。
- `cd not-contagion-just-time && nice -n 10 timeout 120s python3 eval/run_cases.py` → `20/20 cases passed`，`EVAL_EXIT=0`；同目录 `--selftest` → `19/20 cases passed`、`metrics/ece: 1 条 —— CC-01`、`SELFTEST_EXIT=0`（来源: 两条命令输出）。
- `nice -n 10 timeout 120s python3 -m py_compile not-contagion-just-time/*.py not-contagion-just-time/eval/*.py not-contagion-just-time/tests/*.py` → `COMPILE_EXIT=0`（来源: 命令输出）。
- `git -C not-contagion-just-time status --porcelain` → 无输出；`git -C not-contagion-just-time log -1 --oneline` → `99e9f5f chore(lint,hygiene): 清理未用导入/无占位 f-string（ruff F401/F541）+ 修 F821/F811 真缺陷；补 .gitattributes/.editorconfig/dependabot`（来源: 两条命令输出）。
- `nice -n 10 timeout 120s python3 /tmp/fq_nc_audit.py not-contagion-just-time` → `DEFS_PROD_EVAL=67 ZERO_NAME_USE=0 ZERO_LIST=[]`、`DUP_GROUPS=12 DUP_DEF_LINES=965`（来源: 该命令输出；`/tmp/fq_nc_audit.py` 为本轮临时只读 AST 脚本，非项目文件）。
- `nice -n 10 timeout 120s python3 /tmp/fq_nc_repro.py not-contagion-just-time` → `R1 calls=0 ece_final=0.5000 rate_limit_abort=False warn_lines=150`；`R2 IndexError: too many indices for array: array is 1-dimensional, but 2 were indexed`；`R3 ... conf=0.5 norm='42' correct42=True`（来源: 该命令输出）。
- `cd not-contagion-just-time && nice -n 10 timeout 120s python3 -m timeit -s 'import numpy as np; from cc_full_experiment import calc_ece,calc_mce,calc_brier; c=list(np.linspace(0,1,500)); a=[1 if i%2 else 0 for i in range(500)]' 'calc_ece(c,a)'` → `180 usec per loop`；同 `-s` 下 `calc_mce(c,a)` → `147 usec per loop`、`calc_brier(c,a)` → `35.3 usec per loop`（来源: 三条命令输出）。
- `cd not-contagion-just-time && /usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' nice -n 10 timeout 120s python3 eval/run_cases.py --json >/dev/null` → `wall=0.23 s user=0.80 sys=0.04 maxrss=35992 KB`（来源: 命令输出）。
- `nice -n 10 timeout 120s /usr/bin/time -f 'wall=%e s user=%U sys=%S maxrss=%M KB' python3 -c pass` → `wall=0.05 s user=0.03 sys=0.01 maxrss=12320 KB`（来源: 命令输出）。
- `python3 -c 'import os; print({k: bool(os.environ.get(k)) for k in ("DMXAPI_KEY","DEEPSEEK_API_KEY")})'` → `{'DMXAPI_KEY': False, 'DEEPSEEK_API_KEY': False}`（来源: 命令输出）。
- `grep -nE 'flock|fcntl|threading|multiprocessing|os\.chmod|sudo' not-contagion-just-time/*.py not-contagion-just-time/eval/*.py not-contagion-just-time/tests/*.py` → `NO_MATCH`（来源: 命令输出）。

---

## 1. 把这段代码的性能提升 100 倍 <!-- 来源: 题面 `.agent-memory/prompts/five-questions.md:29` -->

**裁决：不采纳。** 本轮只审不改，实测提升 `0` 倍（来源: `git -C not-contagion-just-time status --porcelain` 无输出；报告文件是本轮唯一新增产物）。

- 端到端可离线基线：`python3 eval/run_cases.py --json` → `wall=0.23 s user=0.80 sys=0.04 maxrss=35992 KB`（来源: verifier 中 `/usr/bin/time` 命令输出）。题面目标 `100` 倍换算为约 `2.3 ms`（来源: `wall=0.23 s` 除以题面 `.agent-memory/prompts/five-questions.md:29` 的 `100`），低于同机解释器中位启动 `wall=0.05 s`（来源: `python3 -c pass` 的 `/usr/bin/time` 输出），端到端 `100` 倍不成立。
- 纯函数基线：`calc_ece` → `180 usec per loop`、`calc_mce` → `147 usec per loop`、`calc_brier` → `35.3 usec per loop`，输入为 `500` 点等间隔置信度 + 交替正反例（来源: verifier 中 `python3 -m timeit` 三条命令输出）。瓶颈在 `cc_full_experiment.py:95-121`（来源: 该文件）：每次调用新建 numpy 数组并逐 bin 做 10 次掩码扫描（`cc_full_experiment.py:98-104`，来源: 该文件），`100` 倍即约 `1.8 usec`（来源: `180 usec` 除以题面目标 `.agent-memory/prompts/five-questions.md:29`），未实施任何优化。
- 付费主实验未做基准：两把 API key 均不存在（来源: `python3 -c 'import os; print(...)'` 输出 `{'DMXAPI_KEY': False, 'DEEPSEEK_API_KEY': False}`），且 `README.md:17,40-43` 明说 `--dry-run` 仍打真实 API（来源: 该文件）；不花钱跑 `100,500` 次调用（数字来源: `README.md:8,64`，该数字为论文声明而非本仓可复算）不在本轮范围。
- 真实可达收益：**未测量**；本轮 `0` 倍（来源: 工作树状态与上述基线命令）。任何「缓存后能快 N 倍」的写法都无实测，不写成收益。

## 2. 删掉一半代码，同时保留所有功能 <!-- 来源: 题面 `.agent-memory/prompts/five-questions.md:33` -->

**裁决：不采纳。** 可证安全删除量为 `0` 行（来源: `python3 /tmp/fq_nc_audit.py not-contagion-just-time` 输出 `ZERO_NAME_USE=0 ZERO_LIST=[]`；报告文件之外工作树无变更）。

- 功能保全判据：`pytest tests/ -q` → `14 passed in 0.05s`（来源: verifier 命令输出）；`eval/run_cases.py` → `20/20 cases passed`，`--selftest` → `19/20` 且红在 `CC-01`（来源: verifier 命令输出）。未删测试、未放宽断言（来源: `git -C not-contagion-just-time status --porcelain` 无输出）。
- 规模：`LINES_TOTAL=2191 LINES_PROD_EVAL=2088 LINES_TEST=103`（来源: `python3 /tmp/fq_nc_audit.py not-contagion-just-time` 输出）；机器层基线 `2191 行` 与本轮一致（来源: `.agent-memory/five-questions/not-contagion-just-time.md:5-6`）。
- 死符号：生产/评测侧 `DEFS_PROD_EVAL=67 ZERO_NAME_USE=0`（来源: 同一 AST 脚本输出）。测试侧 `14` 个 `test_*` 函数被 pytest 按名发现、不靠符号引用，故不计「零引用」（来源: `tests/test_cc.py:20-99` 与 `pytest` 输出）。
- 重复定义的**上限**：`DUP_GROUPS=12 DUP_DEF_LINES=965`，其中 `main` 组 `372` 行、`run_cond` 组 `252` 行是不同实验入口，不算可删重复；余下 `api/parse/norm/correct/calc_ece/calc_brier/wilcoxon/cohens_d/build_sync/build_per_q_sync` 共 `341` 行（来源: `965 - 372 - 252`，三项均来自 `/tmp/fq_nc_audit.py not-contagion-just-time` 输出）。`341/2191 ≈ 15.6%`（来源: 前述 `341` 与 `2191`，同一脚本输出）远低于半数，且归并需新增共享模块并改 `6` 个脚本的 import（来源: `api` 组 `copies=6` 等位置清单，同一脚本输出），属于第 4 条的方案改动，不是「删一半」的合法来源。
- 重复版本并非逐字相同：审计输出中 `api` 的六份跨 `11-13 行`、`parse` 跨 `8-10 行`、`calc_ece` 跨 `10-11 行`、`norm` 跨 `7-9 行`（来源: `nice -n 10 timeout 120s python3 /tmp/fq_nc_audit.py not-contagion-just-time` 输出各 `lines=` 字段）；盲目去重会改变行为，本轮不动。

## 3. 找出所有潜在的边界条件和逻辑漏洞 <!-- 来源: 题面 `.agent-memory/prompts/five-questions.md:37-40` -->

**裁决：采纳。** 六类已枚举，真漏洞 `3` 条：R1（失败注入）、R2（资源上限/输入域）、R3（输入域），均可复现；本轮不修，列待办。「所有」不可证，故只报可复现项与已查判据（来源: 下方三条复现输出与六类判据行）。

六类枚举（每类写「查了什么 → 结论」）：

- **输入域**：查 `parse/norm/correct` 与 `--reps` 取值；R3 的非法 confidence、R2 的负 `--reps` 均可复现为真漏洞（来源: `/tmp/fq_nc_repro.py` 输出 `R2 ...`、`R3 ... correct42=True`）；`conf=1.0` 的 bin 闭区间由 `CC-03` 钉住（来源: `eval/cases.jsonl:3` 与 `20/20` 输出）。
- **并发**：查锁/线程/多进程原语，`grep -nE 'flock|fcntl|threading|multiprocessing|os\.chmod|sudo' ...` → `NO_MATCH`（来源: 命令输出）；主循环顺序执行 `cc_full_experiment.py:355-364`（来源: 该文件）。同 cid 双进程写同一 ckpt 的覆盖风险**未复现**，不计真漏洞，列待办（来源: `cc_full_experiment.py:186-198,270-271` 的读写点，该文件）。
- **失败注入**：查 HTTP 403/401 与重试；R1 复现文档承诺的 fail-closed 未触发（来源: `/tmp/fq_nc_repro.py` 输出 `rate_limit_abort=False warn_lines=150`）。`api()` 对 `5` 次尝试一律重试（来源: `cc_full_experiment.py:127-136`），README 称无 key 时每次 `401`（来源: `README.md:17,40-43`）。
- **资源上限**：查 `--reps` 范围、API 超时、sleep；`--reps` 无下界（来源: `cc_full_experiment.py:332`），R2 在聚合阶段崩溃（来源: 复现输出 `R2 IndexError: ...`）；超时写死 `90s`、每次调用后 `0.3s`、每 rep 后 `2.0s`（来源: `cc_full_experiment.py:131,238,274`）。
- **时序**：查 rate-limit 判定与断点续跑；唯一「计时式」保护是 403 字符串 + 成功计数，已由 R1 证伪（来源: `cc_full_experiment.py:243-245` 与复现输出）；续跑用 `len(all_ece)` 而非时间戳（来源: `cc_full_experiment.py:195`），无其他可复现时序漏洞。
- **权限**：查 env key、系统路径写、CI 权限；key 仅从 `os.environ` 读取（来源: `cc_full_experiment.py:24`、`README.md:93-98`），`grep` 无 `sudo`/`chmod` 命中（来源: 命令输出 `NO_MATCH`），CI `permissions: contents: read`（来源: `.github/workflows/ci.yml:13-14`）；无命中。

**R1 — 403 失败不计数，fail-closed 闸门永不触发（失败注入，真漏洞）** — `cc_full_experiment.py:237` 只在成功时 `calls += 1`；`:241-247` 的失败分支不计数；`:243` 却以 `calls > 500` 作 403 中止条件；文档承诺见 `README.md:144-145`（来源: 各行对应文件）。复现：`nice -n 10 timeout 120s python3 /tmp/fq_nc_repro.py not-contagion-just-time` → `R1 calls=0 ece_final=0.5000 rate_limit_abort=False warn_lines=150`（来源: 命令输出）。后果：持续 403 时 `150` 个样本全部按 `conf=0.5, corr=0` 记入校准曲线，既不中止也不报错退出（来源: 同一输出与 `cc_full_experiment.py:246-247`）。修法：把计数移到每次 API 尝试前，或改用连续 403 计数器触发中止；验证：同一注入必须输出 `RATE_LIMIT_ABORT=True` 且不产生 `ERR` 记录（本轮未改，来源: 工作树状态）。

**R2 — `--reps -1` 通过 CLI，聚合阶段崩（资源上限/输入域，真漏洞）** — `cc_full_experiment.py:332` 的 `--reps` 无范围校验；`:283-303` 直接对空数组做 `mean(0)` 与 `[:,-1]`（来源: 该文件）。复现：`nice -n 10 timeout 120s python3 /tmp/fq_nc_repro.py not-contagion-just-time` → `R2 IndexError: too many indices for array: array is 1-dimensional, but 2 were indexed`（来源: 命令输出），并伴随 `RuntimeWarning: Mean of empty slice`（来源: 复现 stderr，指向 `cc_full_experiment.py:294`）。修法：argparse 拒绝 `<1` 并在统计前断言数组为二维；验证：`--reps -1` → exit 2 且不进入 `run_condition`（本轮未改，来源: 工作树状态）。

**R3 — confidence 非数值时静默吞掉原答案与置信度（输入域，真漏洞）** — `cc_full_experiment.py:138-147` 的 `json.loads` 成功后直接 `float(d.get("confidence",0.5))`，`ValueError` 被裸 `except` 吞掉，回退把整段 `resp[:50]` 当答案并给 `0.5`（来源: 该文件）；`norm` 再剔除非数字字符，使 JSON 文本里的 `42` 被判对（来源: `cc_full_experiment.py:149-163`）。复现：`nice -n 10 timeout 120s python3 /tmp/fq_nc_repro.py not-contagion-just-time` → `R3 parse='{"answer":"42","confidence":"high"}' -> ans='{"answer":"42","confidence":"high"}' conf=0.5 norm='42' correct42=True`（来源: 命令输出）；反例 `answer:"43"` 仍 `correct42=False`（来源: 同一输出）。后果：置信度字段畸形时答案仍计分、置信度被钉成 `0.5`，直接污染 ECE/Brier（来源: `cc_full_experiment.py:232-253` 的计分路径，该文件）。同一 helper 在 `6` 个脚本各有一份（来源: `/tmp/fq_nc_audit.py` 输出 `parse: copies=6`），修一次必须同步六处；验证：两条 R3 输入都不得被计为 `conf=0.5` 的正确样本，且 `pytest` 仍 `14 passed`（来源: verifier 输出与本轮未改状态）。

## 4. 假设有无限时间，重新审视整个技术方案 <!-- 来源: 题面 `.agent-memory/prompts/five-questions.md:41-47` -->

**裁决：采纳 1 个真该改的方向（共享 helper + 机器可读的最小证据），不采纳整体重写。**

- 当前最贵的决定：六个实验脚本各自复制 `api/parse/norm/correct/calc_ece`，并把结果 JSON 完全排除在仓库外。代价是重复 helper 上限 `341` 行（来源: `/tmp/fq_nc_audit.py` 输出中 `965 - 372 - 252`）、R3 一类 bug 要修 `6` 份（来源: 同输出 `parse: copies=6`），以及 `100,500 API calls` 与所有 ECE 数字本仓不可复算（来源: `README.md:8-15,64,165-176`，该文件）。
- 如果今天重做：抽出单一 `cc_common.py` 承载纯函数与「畸形响应哨兵值」，六个 runner 只保留条件字典与流程；额外提交一份**合成数据**的最小 result JSON + checksum，让 `pytest`/`eval/run_cases.py` 能离线验证管线，论文真实结果仍留在仓外（来源: `README.md:148-176` 的现有 data policy 与 `eval/cases.jsonl:1-20` 的验收题结构）。
- 迁移成本与回滚点：影响 `6` 个实验脚本 + `cc_analysis_figures.py` + `tests/test_cc.py` + `eval/run_cases.py` + `CI`，底物共 `2191` 行（来源: `/tmp/fq_nc_audit.py` 输出 `FILES_ALL=9 ... LINES_TOTAL=2191`）；回滚点是单个 commit `99e9f5fbbaea` 且工作树干净（来源: `git -C not-contagion-just-time rev-parse --short=12 HEAD` 与 `status --porcelain` 输出）。人力/墙钟**未测量**，不写估算。
- 真该改 vs 更优雅：真该改 = 共享 helper（消 R3 的六处漂移）+ R1/R2 的输入/失败边界 + CI 真跑测试；更优雅 = 把四个 `run_cond` 合成一个大 CLI，会抹掉各实验脚本与论文条件的逐一对齐（来源: `README.md:52-62,77-89` 的条件—脚本映射，该文件），不采纳。
- 与第 1/2 条交叉：去重只改变维护成本，不产生 `100` 倍（来源: 第 1 条 `wall=0.23 s` 基线与 `status` 无变更）；去重也凑不出「删一半」，因为可归并上限只有 `341` 行且版本不一致（来源: 第 2 条 AST 输出）。

## 5. 以顶级工程师的标准打磨一遍 <!-- 来源: 题面 `.agent-memory/prompts/five-questions.md:45-48` -->

**裁决：采纳（列出 4 项有判据的差距；本轮只审不改，改动列待办）。**

- **5.1 PR 门禁可能全绿而不跑测试。** 证据：`.github/workflows/pr-checks.yml:14` 用 Python `3.11`，`:16` 的 `compileall ... || true`、`:19` 的 `pip install ... || true`，`:20` 在 pytest 缺失时打印 `no pytest` 并以 `0` 结束；而 `README.md:118-120` 称 CI 是 Python `3.12` 且装 `requirements.txt`（来源: 这四个文件/行）。改法：去掉两处 `|| true`，固定 `3.12`，加 `python3 eval/run_cases.py`。验证：注入一个失败断言后 PR 检查必须红；本轮基线 `pytest` `14 passed`、`eval` `20/20`（来源: verifier 命令输出）。
- **5.2 README 的 CI 描述与实际 ci.yml 不符。** 证据：`README.md:88,118-120` 写「CI: Python 3.12, deps from requirements.txt」，但 `.github/workflows/ci.yml:24-57` 只有 `compileall` + Markdown 链接检查，无 `pip install`、无 pytest（来源: 两文件对应行）。改法：要么在 ci.yml 真装依赖并跑测试，要么把 README 改为「ci.yml 只做编译/链接，pr-checks.yml 跑测试」；验证：按 README 命令在新 checkout 可复跑且 CI 日志有对应步骤（本轮未改，来源: 工作树状态）。
- **5.3 验收器把题库数据当代码执行且无完整性校验。** 证据：`eval/run_cases.py:85-98` 对 `eval/cases.jsonl` 的 `verify` 字段直接 `exec(compile(...))`，`eval/cases.jsonl:1` 起每行确为可执行 Python 串；README 还鼓励用户跑它（`README.md:243-247`，来源: 这些文件/行）。改法：为 `cases.jsonl` 固定 sha256 并在执行前校验，或改用 AST 白名单只识别赋值表达式；验证：篡改任一 `verify` 串必须在 `exec` 前 fail-closed（本轮未改，来源: 工作树状态）。
- **5.4 fail-closed 文案强于实现。** 证据：`README.md:144-145` 称 403 且 `calls > 500` 会保存并中止，但 R1 复现 `rate_limit_abort=False warn_lines=150`（来源: 该文件与 `/tmp/fq_nc_repro.py` 输出）。改法：先按 R1 修计数，再把「连续 403 阈值」写进 README；验证：同一注入必须中止且 clean reps 落盘（来源: R1 复现命令；本轮未改）。
- 有对照的好做法（不是差距）：`ci.yml:58-113` 给 compileall 门做了注入违规必须红的 mutation-control；`eval/run_cases.py:112,118-119,154-155` 的 `--selftest` 也实测 `19/20` 变红（来源: 两文件对应行与 verifier 输出）。

---

## 收尾：五条裁决 / 未做清单 / 一句话

五条裁决（来源: 上文各节裁决行与其引用的命令输出）：

1. **性能 ×100：不采纳** —— 实测 `0` 倍，端到端基线 `0.23 s` 的 `100` 倍 `2.3 ms` 低于启动 `0.05 s`（来源: 第 1 节 verifier 命令输出）。
2. **删一半：不采纳** —— 可证安全删除 `0` 行，重复 helper 上限 `341/2191 ≈ 15.6%` 且版本不全相同（来源: `/tmp/fq_nc_audit.py` 输出）。
3. **边界与漏洞：采纳** —— 六类枚举，真漏洞 `3` 条 R1/R2/R3，均未修（来源: `/tmp/fq_nc_repro.py` 输出）。
4. **方案重审：采纳** —— 共享 helper + 合成数据最小证据；回滚点 `99e9f5fbbaea`（来源: `git -C not-contagion-just-time rev-parse --short=12 HEAD` 输出）。
5. **顶级打磨：采纳** —— `4` 项有判据差距 5.1–5.4，均未改（来源: 第 5 节各证据行）。

未做 / 做不到清单：

- **未做（只审不改）**：R1/R2/R3 三个真漏洞；5.1–5.4 的 CI/文档/题库完整性修补；第 4 条的共享 helper 与合成 result JSON（来源: `git -C not-contagion-just-time status --porcelain` 无输出）。建议顺序：先把 R3 的畸形响应哨兵写进测试，再按共享 helper 同步 `6` 份，然后修 R1/R2，最后改 CI（来源: `parse: copies=6` 与 R1–R3 复现输出）。
- **做不到**：`100` 倍实测（无 API key，来源: `{'DMXAPI_KEY': False, 'DEEPSEEK_API_KEY': False}` 的 env 探测输出）、「所有边界」的穷尽证明（六类已枚举，来源: 第 3 节）、付费实验数字复核（结果 JSON 未入库，来源: `README.md:8-15,165-176`）。
- **未复现风险**：同 cid 双进程写 ckpt 互相覆盖（来源: `cc_full_experiment.py:186-198,270-271` 的无锁读写与 `grep` 的 `NO_MATCH`），本轮不计真漏洞。
- **没做**：未改源码/数据/配置，未 commit/push（来源: 工作树状态与本轮只审不改指令）。

一句话总结：先修 R1 的 403 不计数与 R3 的畸形 confidence 静默计分，并把六份重复 helper 收成一处——它们会让校准曲线在「调用失败」或「模型格式跑偏」时悄悄变成看似正常的数字（来源: R1/R3 复现输出与 `/tmp/fq_nc_audit.py` 的 `parse: copies=6`）。
