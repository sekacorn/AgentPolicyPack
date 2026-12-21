# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.ar.md">العربية</a>
</p>

**Portable, deterministische Governance-Regeln mit Standardablehnung (fail-closed) für KI-Agenten.**

> Dieses Dokument ist eine übersetzte Zusammenfassung der englischen [README](README.md); maßgeblich ist die englische Fassung. Zuletzt abgeglichen: 2026-12-21. Verbesserungen von Muttersprachlern sind willkommen.

Beta · Apache-2.0 · Python 3.11 bis 3.13 · Neueste Version: [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## Überblick

Mit AgentPolicyPack definieren Organisationen Governance-Regeln für KI-Agenten einmal und können sie über Modelle, Frameworks, Anbieter und Einsatzumgebungen hinweg testen und mitnehmen. Es bietet ein anbieterneutrales Format für Richtlinienpakete, einen Evaluator mit Standardablehnung, Richtlinientests, Simulation, Vergleiche, eine Python-API und eine CLI (`agentpolicy`). Es liefert nur Entscheidungen; durchgesetzt werden sie von externen Systemen.

Dieses Projekt gehört zum Ökosystem [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) und ist auch einzeln nutzbar. Linux of AI ist ein unabhängiges Projekt und steht in keiner Verbindung zur Linux Foundation; es wird von ihr weder unterstützt noch gesponsert.

## Funktionen

- Richtlinienpakete in YAML und JSON, geladen mit sicheren Parsern, die unbekannte Felder ablehnen und keine YAML-Anker, -Aliase oder expliziten Tags zulassen
- Abgleich nach Subjekt, Aktion, Ressource, Werkzeug, Modell, Anbieter und Umgebung, mit einer strukturierten Bedingungssprache mit begrenzter Verschachtelung
- Konfliktstrategien: `deny_overrides` (Standard), `allow_overrides`, `first_applicable`, `highest_priority` und `only_one_applicable`
- Effekte: `allow`, `deny`, `require_review`, `limit`, `redact` und `log_only`; Auflagen (Obligations) und Zusammenführung zum strengsten Limit, Kosten als exakte `Decimal`-Werte
- Deterministische Normalisierung, Digests, Entscheidungs-IDs und Berichte
- Eingebettete Richtlinientests samt Abdeckung, Offline-Stapelsimulation, Vergleich zweier Pakete und vorsichtige Einstufung von Änderungen (Lockerung, Verschärfung, möglicherweise inkompatibel, informativ)

## Installation

```bash
python -m pip install agentpolicypack
```

## Schnellstart

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

## Grenzen

- Entscheidungen müssen von externen Systemen durchgesetzt werden; Aufrufer sollten sich auf `Decision.effective_decision` oder `Decision.allowed` stützen.
- Keine Anbindung an Identitätsanbieter, keine Geheimnisverwaltung, keine Netzwerk-Firewall und keine Sandbox auf Betriebssystemebene.
- Richtlinien garantieren kein Modellverhalten und sind keine rechtliche oder regulatorische Zertifizierung.
- Eigene Auflagen werden aufbewahrt, aber nicht ausgeführt.
- Die Einstufung von Änderungen ist regelbasiert und vorsichtig; die Abdeckung von Richtlinientests ist keine Code-Abdeckung.
- Das Paketformat kann sich vor 1.0 noch ändern.

## Sicherheit

Es wurden keine Sicherheitshinweise veröffentlicht.

Melden Sie eine Schwachstelle über **Report a vulnerability** im Security-Tab (private Schwachstellenmeldung von GitHub), nicht über ein öffentliches Issue. Siehe [SECURITY.md](SECURITY.md).

## Vollständige Dokumentation (Englisch)

Befehle, Konfiguration, API und die vollständige Liste der Grenzen stehen in der englischen [README](README.md).

## Lizenz

Veröffentlicht unter der [Apache License 2.0](LICENSE).
