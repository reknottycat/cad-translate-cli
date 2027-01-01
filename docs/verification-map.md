# cad-translate-cli 验证地图（Verification map）

本文件记录当前绑定的验证入口、固定正/负例与未核边界，供改动前后定位回归范围。
它是文档，不改变既有行为、验收合同或授权；如与源码/测试不一致，以仓库当前实现与独立审查为准。

## 1. 版本绑定

| 项 | 值 |
| --- | --- |
| 仓库 | `reknottycat/cad-translate-cli`（GitHub） |
| 默认分支 | `main` |
| 地图绑定 commit | `d2db229bf6d4112a1378ce028ef9ee85ce7cd2a8` |
| 平台读回日期（UTC） | 2027-01-01T09:49:33Z |
| 可见性与资料边界 | public；不得提交真实 `.env`、API key 或客户图纸 |

CAD 图纸翻译 CLI（配置引导、DXF/DWG 流水线、翻译表/回填、项目与发布辅助）；真实 DWG 转换与真实 LLM 不在离线测试范围。

## 2. 核心用户行为、入口与可观察结果

| 核心行为 / 模块 | 具体入口 | 可观察结果 / 当前事实 | 错误 / 取消 / 边界 |
| --- | --- | --- | --- |
| 配置与引导 | `cad-translate onboard`、`config show/get/set`、`config llm init/show/test` | 非交互初始化、嵌套配置读写与校验（单测覆盖） | 非法 provider/格式/缺参应明确报错；项目配置优先；真实厂商连接须单独授权 |
| DXF/DWG 流水线 | `cad-translate pipeline convert/extract/translate-excel/apply`；`lib/`、`cli/` | 帮助与纯逻辑路径、提取/回填项目的单元测试（见下） | 不支持扩展名/缺文件/错任务/路径逃逸应拒绝；DWG 转换器或 LLM 不可用须显式失败 |
| 项目/任务与发布辅助 | `claude/project`、`release build/smoke/info` | 项目新建/保存/读回、任务摘要、发布帮助及构建产物测试 | 删除不存在任务应报错；缺打包依赖失败；不发布真实包或 PyPI |
| 转换器路径桥接 | `cli/utils/backend_bridge.py`、`lib/functions/dwg_converter.py` | 路径解析与转换器定位单测 | 真实 Windows COM/ODA/浩辰/中望/LibreDWG 进程未启动 |
| 技能入口 | `skill/SKILL.md` | 说明与 CLI 帮助一致（只读核对） | 未在真实 Agent 会话中运行，不把帮助输出当端到端翻译完成 |

## 3. 已记录的隔离验证（绑定上述 commit）

在精确绑定提交的隔离副本中，使用 Python 3.13.17 venv、离线/临时目录，未调用真实 LLM 或外部 CAD：

| 命令（隔离副本） | 退出码 | 实际结果 | 说明 |
| --- | ---: | --- | --- |
| `python -B -m pytest -q cli/tests/test_core.py cli/tests/test_dwg_converter_paths.py`（首次） | 1 | 37 passed, 1 failed：发布构建用例因环境缺 `build` 模块失败 | 保留的环境失败 |
| 安装 `build/wheel/setuptools` 后重跑 `python -B -m pytest -q cli/tests/test_core.py cli/tests/test_dwg_converter_paths.py` | 0 | 38 passed | 环境补齐后通过，未修改源码 |
| `python -B -m pytest -q cli/tests/test_full_e2e.py` | 0 | 2 passed, 2 skipped | 跳过项因未附样本 DXF/DWG，不计入通过 |

- 仓库中没有 CI workflow；本次本地 pytest 通过不等于平台必需 CI 绿。

## 4. 固定负例与预期

- 不支持的扩展名、删除不存在任务、缺失或非法 LLM 配置 → 应拒绝/报错，测试替身不得证明真实服务可用。
- 缺依赖的发布构建 → 真实失败；补齐环境后才可通过，不能跳过错例。
- 待补真实环境负例：损坏/空 DXF、只读目标、覆盖保护、DWG 转换器缺失/取消/超时、路径穿越/文件名注入、并发编辑与崩溃恢复。
- 真实翻译质量、版式/字体及回填完整性必须用固定 DXF fixture 与可见输出复核，不能由 pytest 代替。

## 5. 未验证 / 限制（必须保留）

- 真实 DWG→DXF→翻译→回填、Windows 桌面转换器、真实 LLM 翻译质量、复杂图纸、并发/恢复；2 个 e2e skip 仍是缺口。
- 无 CI workflow；本文件注册为 draft 文档，不是合并或发布授权。
- CI 状态：仓库树中未见 `.github/workflows`；本地/隔离检查即使通过，也不代表平台必需 CI 绿。
- 真实外部系统、生产、真实设备/模型/客户数据不因本文件获得授权或验证。

## 6. 维护

- `cli/**`、`lib/**`、`skill/SKILL.md`、`pyproject.toml`、`requirements.txt`、测试样本、转换器版本或 `main` head 变化时。
- 维护触发：`main` head 变化，或上述入口/测试/依赖/政策变化时，重新运行并更新绑定 commit 与证据。
- 维护者：仓库所有者/维护者；本文件不是生产验收、合并或发布授权。
