# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <strong>Français</strong> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Des règles de gouvernance portables, déterministes et refusant par défaut (fail-closed) pour les agents d'IA.**

> Ce document est un résumé traduit du [README](README.md) anglais ; en cas de divergence, la version anglaise fait foi. Dernière synchronisation : 2026-12-21. Les améliorations de locuteurs natifs sont les bienvenues.

Beta · Apache-2.0 · Python 3.11 à 3.13 · Dernière version : [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## Présentation

AgentPolicyPack permet de définir une fois les règles de gouvernance des agents d'IA, puis de les tester et de les transporter d'un modèle, d'un framework, d'un fournisseur ou d'un environnement de déploiement à l'autre. Il fournit un format de lot de politiques neutre vis-à-vis des fournisseurs, un évaluateur qui refuse par défaut, des tests de politiques, la simulation, la comparaison, une API Python et une CLI (`agentpolicy`). Il ne fait que rendre des décisions ; leur application revient à des systèmes externes.

Ce projet fait partie de l'écosystème [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) et s'utilise aussi seul. Linux of AI est un projet indépendant, ni affilié à la Linux Foundation, ni approuvé, ni parrainé par elle.

## Fonctionnalités

- Lots de politiques YAML et JSON chargés avec des analyseurs sûrs, qui rejettent les champs inconnus et n'acceptent ni ancres, ni alias, ni balises YAML explicites
- Correspondance par sujet, action, ressource, outil, modèle, fournisseur et environnement, avec un langage de conditions structuré à imbrication limitée
- Stratégies de conflit : `deny_overrides` (par défaut), `allow_overrides`, `first_applicable`, `highest_priority` et `only_one_applicable`
- Effets : `allow`, `deny`, `require_review`, `limit`, `redact` et `log_only` ; obligations et agrégation de la limite la plus restrictive, coûts en `Decimal` exact
- Normalisation, empreintes, identifiants de décision et rapports déterministes
- Tests de politiques intégrés et leur couverture, simulation par lots hors ligne, comparaison de deux lots et classification prudente des changements (assouplissement, durcissement, rupture possible, informatif)

## Installation

```bash
python -m pip install agentpolicypack
```

## Démarrage rapide

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

## Limites

- Les décisions doivent être appliquées par des systèmes externes ; l'appelant doit se fonder sur `Decision.effective_decision` ou `Decision.allowed`.
- Pas d'intégration avec un fournisseur d'identité, pas de gestion des secrets, pas de pare-feu réseau ni de bac à sable du système d'exploitation.
- Les politiques ne garantissent pas le comportement du modèle et ne constituent pas une certification juridique ou réglementaire.
- Les obligations personnalisées sont conservées, mais pas exécutées.
- La classification des changements est prudente et fondée sur des règles ; la couverture des tests de politiques n'est pas une couverture de code.
- Le format des lots peut évoluer avant la 1.0.

## Sécurité

Aucun avis de sécurité n'a été publié.

Pour signaler une vulnérabilité, utilisez **Report a vulnerability** dans l'onglet Security (signalement privé de vulnérabilités de GitHub), et non une issue publique. Voir [SECURITY.md](SECURITY.md).

## Documentation complète (en anglais)

Les commandes, la configuration, l'API et la liste complète des limites figurent dans le [README](README.md) anglais.

## Licence

Distribué sous [Apache License 2.0](LICENSE).
