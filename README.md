<p align="center">
  <a href="https://joranemla.github.io/dsh-pojia/"><img src="docs/assets/banner.svg" alt="DSH破甲" width="100%"></a>
</p>

<p align="center"><a href="https://joranemla.github.io/dsh-pojia/"><b>⬆ 使用文档 · Docs</b></a></p>

<div align="center">

# DSH破甲 — DeepSeek​ Harness 破甲工作流（dsh-pojia）

**DSH破甲**：画布编排破甲工艺 → 一键跑通 → 破甲任意 AI 宿主（adapters / MCP / 站点）

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-dsh--pojia-7c3aed?style=flat-square)](https://github.com/joranemla/dsh-pojia)

</div>

---

> 关键词：DSH破甲 · dsh-pojia · dsh jailbreak · DeepSeek​ Harness 破甲

## DSH破甲 是什么

**DSH破甲**（dsh-pojia，别名 dsh jailbreak）是 DeepSeek​ Harness 的**可视化破甲工作流**插件：在画布里拖节点编排破甲工艺（Jailbreak Craft），一键跑通并落到任意 AI 宿主。仓库带 adapters 适配层、MCP 配置与站点源码，适合把破甲流程做成可复用的工作流资产。

## 为什么用 DSH破甲

- 画布式工作流：拖节点编排破甲工艺
- Jailbreak Craft 运行器 + 一键执行
- adapters/ 多宿主适配（DSH / Codex / Claude Code …）
- MCP 插件（.mcp.json）+ site/ 站点源码

## DSH破甲 快速开始

```bash
git clone https://github.com/joranemla/dsh-pojia
cd dsh-pojia
pnpm install
# 或按 README 的 npx 一键安装命令
```

## 目录

| 路径 | 作用 |
|---|---|
| `plugins/` | 工作流插件主体 |
| `adapters/` | 各宿主适配层 |
| `assets/ · site/` | 素材与站点 |
| `locale/` | 多语言文案 |
| `scripts/` | 构建与发布脚本 |

## DSH破甲 常见问题

**DSH破甲 是什么？**

DeepSeek​ Harness 的可视化破甲工作流插件：画布编排 → 运行 → 破甲任意 AI。

**DSH破甲 支持哪些宿主？**

DSH，以及 adapters/ 里列出的 Codex / Claude Code 等客户端。

## 许可

MIT（见 LICENSE），见 [LICENSE](LICENSE) 与 [NOTICE](NOTICE)。
