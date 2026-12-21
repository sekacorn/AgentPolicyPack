# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <strong>日本語</strong> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**AI エージェントのための、ポータブルで決定論的、フェイルクローズドなガバナンスルール。**

> この文書は英語版 [README](README.md) の翻訳による要約です。内容は英語版が優先されます。最終同期日：2026-12-21。ネイティブ話者による改善を歓迎します。

Beta · Apache-2.0 · Python 3.11〜3.13 · 最新版：[![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## 概要

AgentPolicyPack は、AI エージェントのガバナンスルールを一度定義し、モデル・フレームワーク・プロバイダ・デプロイ環境をまたいでテストし持ち運べるようにします。ベンダー中立のポリシーバンドル形式、フェイルクローズドな評価器、ポリシーテスト、シミュレーション、差分比較、Python API と CLI（`agentpolicy`）を提供します。判定を返すだけで、実際の強制は外部システムが行います。

このプロジェクトは [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) エコシステムの一部で、単独でも利用できます。Linux of AI は独立したオープンソースプロジェクトであり、Linux Foundation との提携・承認・後援の関係はありません。

## 機能

- 安全なパーサで読み込む YAML / JSON のポリシーバンドル。未知のフィールドを拒否し、YAML のアンカー・エイリアス・明示タグは使えません
- 主体、操作、リソース、ツール、モデル、プロバイダ、環境によるターゲット照合と、ネストの深さを制限した構造化条件言語
- 競合解決戦略：`deny_overrides`（デフォルト）、`allow_overrides`、`first_applicable`、`highest_priority`、`only_one_applicable`
- 効果：`allow`、`deny`、`require_review`、`limit`、`redact`、`log_only`。義務（obligations）と最も厳しい上限の集約、コストは正確な `Decimal` で処理
- 決定論的な正規化、ダイジェスト、判定 ID、レポート
- 組み込みのポリシーテストとカバレッジ、オフラインの一括シミュレーション、2 つのバンドルの比較、保守的な差分分類（緩和、強化、互換性を壊す可能性、情報のみ）

## インストール

```bash
python -m pip install agentpolicypack
```

## クイックスタート

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

## 制限事項

- ポリシーの判定は外部システムが強制する必要があります。呼び出し側は `Decision.effective_decision` または `Decision.allowed` で可否を判断してください。
- ID プロバイダ連携、シークレット管理、ネットワークファイアウォール、OS サンドボックスは含みません。
- ポリシーはモデルの振る舞いを保証せず、法的・規制上の認証でもありません。
- カスタムの義務は保持されますが、実行はされません。
- 差分の分類はルールベースで保守的です。ポリシーテストのカバレッジはコードカバレッジではありません。
- 1.0 までにバンドル形式が変わる可能性があります。

## セキュリティ

公開済みのセキュリティアドバイザリはありません。

脆弱性は Security タブの **Report a vulnerability**（GitHub の非公開脆弱性報告）からご報告ください。公開 issue は使わないでください。詳しくは [SECURITY.md](SECURITY.md) をご覧ください。

## 完全なドキュメント（英語）

コマンド、設定、API、制限事項の全体は英語版 [README](README.md) をご覧ください。

## ライセンス

[Apache License 2.0](LICENSE) で提供されています。
