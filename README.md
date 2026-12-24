# H2 忆阻器仿真-实测对齐公开基准集 · 千界花园（H 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-benchmark/commits/main) · **千界花园 H2 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

把「仿真默认参数 ≠ 你的器件」做成公共品：一套公开的**实测分布数据格式 + 对齐协议 + 参考实现**，任何团队用自己的器件分布替换 aihwkit/MemTorch 默认值后重跑基准，得到可比较的结论。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利模板判定：可立模板 —— 基准集构建与「注入后统计一致性判定」的方法/系统类专利模板（突出数据格式+对齐判据+自动化比对的技术特征）

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 忆阻器仿真-实测对齐公开基准集 |
| 所属体系 | 千界花园 H2 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 26 次提交 / 2026-12-15 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `SECURITY.md` `docs/` `examples/` `ledger/` `patents/` `schema/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 状态与许可

- **状态**：🟢 活跃 —— GitHub `archived=false`，默认分支 `main`。上表「提交 / 最近推送」是 2026-12-15 的快照，之后每次提交都会改变它。
- **许可**：双许可，以 [LICENSE](LICENSE) 为准 —— 文档与模板（README、`docs/`、`templates/` 等）**CC BY 4.0**；源代码、脚本与测试（`tools/validate_schema.py`）**MIT**。GitHub 许可证识别结果为 Other（自定义双许可文本），不是单一 SPDX 许可证。
- **归属与安全**：体系归属与署名见 [NOTICE.md](NOTICE.md)；漏洞请按 [SECURITY.md](SECURITY.md) 私下报告，不要开公开 issue。

## 目录说明

| 目录 | 用途 |
|---|---|
| `schema/` | 测量分布 schema（JSON Schema v1） |
| `examples/` | 可校验的示例分布数据 |
| `tools/` | `validate_schema.py`：零依赖 JSON 校验器，只做门禁级检查（required / additionalProperties / enum / pattern / 数值边界），不是完整 JSON Schema 实现 |
| `docs/` | 立项说明书、外协任务书、数据纪律、复用矩阵 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写（当前仅表头，无判定行） |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# schema 校验（与 CI 一致）
python3 tools/validate_schema.py schema/measurement-distribution-v1.schema.json examples/example_distribution.json

# 语法自检
python3 -m compileall -q .
```

已在本机（Linux，Python 3.13）跑通：示例数据校验输出 `schema validation OK`。完整 JSON Schema 校验需另装 `jsonschema` 库（见 `tools/validate_schema.py` 文件头说明）。CI 另有 structure 一步，见 `.github/workflows/ci.yml`。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-memristor](https://github.com/YIMENGLAOSHI/garden-memristor) | 实测分布来源 |
| [garden-gatekeeper](https://github.com/YIMENGLAOSHI/garden-gatekeeper) | 验收检查 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
