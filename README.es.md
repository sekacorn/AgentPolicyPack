# AgentPolicyPack

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.ko.md">한국어</a> ·
  <strong>Español</strong> ·
  <a href="README.pt-BR.md">Português (Brasil)</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.ar.md">العربية</a>
</p>

**Reglas de gobernanza portables, deterministas y con denegación por defecto (fail-closed) para agentes de IA.**

> Este documento es un resumen traducido del [README](README.md) en inglés; en caso de diferencia, prevalece la versión en inglés. Última sincronización: 2026-12-21. Se agradecen mejoras de hablantes nativos.

Beta · Apache-2.0 · Python 3.11 a 3.13 · Última versión: [![agentpolicypack](https://img.shields.io/pypi/v/agentpolicypack.svg?label=agentpolicypack)](https://pypi.org/project/agentpolicypack/)

## Resumen

AgentPolicyPack permite definir una vez las reglas de gobernanza de los agentes de IA y probarlas y llevarlas entre modelos, frameworks, proveedores y entornos de despliegue. Ofrece un formato de paquete de políticas neutral respecto al proveedor, un evaluador con denegación por defecto, pruebas de políticas, simulación, comparación, una API de Python y una CLI (`agentpolicy`). Solo devuelve decisiones; aplicarlas corresponde a sistemas externos.

Este proyecto forma parte del ecosistema [Linux of AI](https://github.com/sekacorn/Linux-of-Ai) y se puede usar por separado. Linux of AI es un proyecto independiente y no está afiliado, respaldado ni patrocinado por la Linux Foundation.

## Funciones

- Paquetes de políticas en YAML y JSON cargados con analizadores seguros, que rechazan campos desconocidos y no admiten anclas, alias ni etiquetas explícitas de YAML
- Coincidencia por sujeto, acción, recurso, herramienta, modelo, proveedor y entorno, con un lenguaje de condiciones estructurado y de anidamiento limitado
- Estrategias de conflicto: `deny_overrides` (por defecto), `allow_overrides`, `first_applicable`, `highest_priority` y `only_one_applicable`
- Efectos: `allow`, `deny`, `require_review`, `limit`, `redact` y `log_only`; obligaciones y agregación del límite más restrictivo, con costes en `Decimal` exacto
- Normalización, digests, identificadores de decisión e informes deterministas
- Pruebas de políticas integradas y su cobertura, simulación por lotes sin conexión, comparación de dos paquetes y clasificación conservadora de cambios (relajación, endurecimiento, posible ruptura, informativo)

## Instalación

```bash
python -m pip install agentpolicypack
```

## Inicio rápido

```bash
agentpolicy evaluate examples/tool_governance/policy.yaml --request examples/tool_governance/allow-search-request.yaml
agentpolicy test examples/tool_governance/policy.yaml
agentpolicy coverage examples/tool_governance/policy.yaml
```

## Limitaciones

- Las decisiones las deben aplicar sistemas externos; quien llama debe decidir según `Decision.effective_decision` o `Decision.allowed`.
- No incluye integración con proveedores de identidad, gestión de secretos, cortafuegos de red ni sandbox del sistema operativo.
- Las políticas no garantizan el comportamiento del modelo y no son una certificación legal ni regulatoria.
- Las obligaciones personalizadas se conservan, pero no se ejecutan.
- La clasificación de cambios es conservadora y basada en reglas; la cobertura de pruebas de políticas no es cobertura de código.
- El formato de los paquetes puede cambiar antes de la 1.0.

## Seguridad

No se ha publicado ningún aviso de seguridad.

Para informar de una vulnerabilidad, usa **Report a vulnerability** en la pestaña Security (informe privado de vulnerabilidades de GitHub), no un issue público. Consulta [SECURITY.md](SECURITY.md).

## Documentación completa (en inglés)

Los comandos, la configuración, la API y la lista completa de limitaciones están en el [README](README.md) en inglés.

## Licencia

Distribuido bajo la [Apache License 2.0](LICENSE).
