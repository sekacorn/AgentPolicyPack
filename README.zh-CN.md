# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <strong>简体中文</strong> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**可移植、确定性、默认拒绝（fail-closed）的 AI 智能体治理规则。**

> 本文是英文 [README](README.md) 的翻译摘要，内容以英文版为准。最后同步：2026-12-21。欢迎母语使用者改进译文。

Beta 版 · Apache-2.0 · Python 3.11–3.13 · 最新版本：[![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## 概述

AgentPolicyPack 让组织把 AI 智能体的治理规则定义一次，并在不同模型、框架、提供商和部署环境之间测试和携带。它提供与供应商无关的策略包格式、默认拒绝的评估器、策略测试、模拟和差异比较，以及 Python API 和 CLI（`agentpolicy`）。它只给出决定，由外部系统负责执行。

本项目是 [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) 生态的一部分，可独立使用。Linux of AI 是独立的开源项目，与 Linux 基金会没有任何隶属、认可或赞助关系。

## 功能

- YAML 和 JSON 策略包，使用安全解析器加载，拒绝未知字段，不允许 YAML 锚点、别名或显式标签
- 按主体、操作、资源、工具、模型、提供商和环境匹配目标；结构化、嵌套深度受限的条件语言
- 冲突策略：`deny_overrides`（默认）、`allow_overrides`、`first_applicable`、`highest_priority`、`only_one_applicable`
- 效果：`allow`、`deny`、`require_review`、`limit`、`redact`、`log_only`；义务（obligations）与最严格限额聚合，成本使用精确的 `Decimal`
- 确定性的规范化、摘要、决定 ID 和报告
- 嵌入式策略测试与覆盖率、离线批量模拟、两个策略包的对比，以及保守的差异分类（放宽、收紧、可能破坏、信息性）

## 安装

```bash
python -m pip install agentpolicypack
```

## 快速开始

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

## 局限与边界

- 策略决定必须由外部系统执行；调用方应依据 `Decision.effective_decision` 或 `Decision.allowed` 放行。
- 不提供身份提供商集成、密钥管理、网络防火墙或操作系统沙箱。
- 策略不能保证模型行为；不是法律或监管认证。
- 自定义义务会被保留但不会被执行。
- 差异分类基于规则且偏保守；策略测试覆盖率不是代码覆盖率。
- 1.0 之前策略包格式可能变化。

## 安全

尚未发布任何安全公告。

报告漏洞：请在 Security 标签页使用 **Report a vulnerability**（GitHub 私密漏洞报告），不要提交公开 issue。详见 [SECURITY.md](SECURITY.md)。

## 完整文档（英文）

命令、配置、API 和全部局限说明请见英文 [README](README.md)。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)。
