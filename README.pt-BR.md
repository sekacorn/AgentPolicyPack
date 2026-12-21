# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <strong>Português (Brasil)</strong> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Regras de governança portáveis, determinísticas e com negação por padrão (fail-closed) para agentes de IA.**

> Este documento é um resumo traduzido do [README](README.md) em inglês; em caso de divergência, vale a versão em inglês. Última sincronização: 2026-12-21. Melhorias de falantes nativos são bem-vindas.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Versão mais recente: [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## Visão geral

AgentPolicyPack permite definir uma vez as regras de governança dos agentes de IA e testá-las e levá-las entre modelos, frameworks, provedores e ambientes de implantação. Oferece um formato de pacote de políticas neutro em relação a fornecedores, um avaliador com negação por padrão, testes de políticas, simulação, comparação, uma API Python e uma CLI (`agentpolicy`). Ele apenas devolve decisões; aplicá-las cabe a sistemas externos.

Este projeto faz parte do ecossistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) e pode ser usado de forma independente. Linux of AI é um projeto independente e não é afiliado, endossado nem patrocinado pela Linux Foundation.

## Recursos

- Pacotes de políticas em YAML e JSON carregados com parsers seguros, que rejeitam campos desconhecidos e não aceitam âncoras, aliases nem tags explícitas de YAML
- Correspondência por sujeito, ação, recurso, ferramenta, modelo, provedor e ambiente, com uma linguagem de condições estruturada e de aninhamento limitado
- Estratégias de conflito: `deny_overrides` (padrão), `allow_overrides`, `first_applicable`, `highest_priority` e `only_one_applicable`
- Efeitos: `allow`, `deny`, `require_review`, `limit`, `redact` e `log_only`; obrigações e agregação do limite mais restritivo, com custos em `Decimal` exato
- Normalização, digests, IDs de decisão e relatórios determinísticos
- Testes de políticas embutidos e sua cobertura, simulação em lote offline, comparação de dois pacotes e classificação conservadora de mudanças (relaxamento, endurecimento, possível quebra, informativa)

## Instalação

```bash
python -m pip install agentpolicypack
```

## Início rápido

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

## Limitações

- As decisões precisam ser aplicadas por sistemas externos; quem chama deve decidir com base em `Decision.effective_decision` ou `Decision.allowed`.
- Não inclui integração com provedores de identidade, gestão de segredos, firewall de rede nem sandbox do sistema operacional.
- As políticas não garantem o comportamento do modelo e não são uma certificação legal ou regulatória.
- Obrigações personalizadas são preservadas, mas não executadas.
- A classificação de mudanças é conservadora e baseada em regras; a cobertura de testes de políticas não é cobertura de código.
- O formato dos pacotes pode mudar antes da 1.0.

## Segurança

Nenhum aviso de segurança foi publicado.

Para relatar uma vulnerabilidade, use **Report a vulnerability** na aba Security (relato privado de vulnerabilidades do GitHub), não uma issue pública. Veja [SECURITY.md](SECURITY.md).

## Documentação completa (em inglês)

Os comandos, a configuração, a API e a lista completa de limitações estão no [README](README.md) em inglês.

## Licença

Distribuído sob a [Apache License 2.0](LICENSE).
