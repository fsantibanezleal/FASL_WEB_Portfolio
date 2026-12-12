---
title: 'BlastFrag, Blast-Fragmentation Forecast Review Package'
titleEs: 'BlastFrag, Paquete de Revisión de Pronósticos de Fragmentación'
slug: blastfrag
date: 2026-12-08
category: mining-optimization
family: mining
excerpt: 'A published Python package for reviewing blast-fragmentation forecasts against measured blasts. Version 0.6.0 adds two proposed transfer methods and keeps their site-held-out limits visible.'
excerptEs: 'Paquete Python publicado para revisar pronósticos de fragmentación frente a tronaduras medidas. La versión 0.6.0 agrega dos métodos de transferencia propuestos y mantiene visibles sus límites al evaluar sitios no vistos.'
icon: tabler:bomb
tags: [mining, drill-and-blast, blast-fragmentation, forecasting, decision-support, python]
proprietary: false
featured: false
github: 'https://github.com/fsantibanezleal/CAOS_BlastFrag'
website: 'https://pypi.org/project/blastfrag/'
publication: 'https://github.com/fsantibanezleal/CAOS_BlastFrag/releases/tag/v0.06.000'
challenge: 'A forecast that performs on blasts from a familiar site may fail on a new operation. Planning teams need comparisons that expose site transfer limits before relying on a forecast.'
challengeEs: 'Un pronóstico que funciona en tronaduras de un sitio conocido puede fallar en una operación nueva. Los equipos de planificación necesitan comparaciones que expongan los límites de transferencia entre sitios antes de confiar en un pronóstico.'
approach: 'BlastFrag 0.6.0 packages classical and learned fragmentation methods and compares them across random, published-holdout and leave-one-site-out protocols. It adds proposed shrunk-anchor and shrunk-anchor-transfer methods; their scores do not establish broad cross-site superiority.'
approachEs: 'BlastFrag 0.6.0 reúne métodos clásicos y aprendidos de fragmentación y los compara con protocolos aleatorio, de holdout publicado y dejando un sitio fuera. Agrega los métodos propuestos shrunk-anchor y shrunk-anchor-transfer; sus puntajes no demuestran superioridad general entre sitios.'
businessContext: 'The package supports a practical review question: what evidence travels to a site the model has not seen? Its protocol makes the transfer test explicit and keeps proposed methods separate from validated claims.'
businessContextEs: 'El paquete apoya una pregunta práctica: ¿qué evidencia se transfiere a un sitio que el modelo no ha visto? Su protocolo hace explícita la prueba de transferencia y separa métodos propuestos de afirmaciones validadas.'
strategicValue: 'A versioned, reproducible comparison tool for product and planning teams evaluating fragmentation forecasts. Current site-held-out results remain bounded and do not establish general transfer performance.'
strategicValueEs: 'Herramienta versionada y reproducible de comparación para equipos de producto y planificación que evalúan pronósticos de fragmentación. Los resultados actuales al dejar sitios fuera siguen acotados y no demuestran desempeño general de transferencia.'
kpis: []
metrics:
  - label: 'Release'
    labelEs: 'Versión'
    value: '0.6.0 · PyPI'
    valueEs: '0.6.0 · PyPI'
  - label: 'Evidence base'
    labelEs: 'Base de evidencia'
    value: '97 measured blasts across 10 campaigns; three split protocols'
    valueEs: '97 tronaduras medidas en 10 campañas; tres protocolos de partición'
  - label: 'Proposed transfer methods'
    labelEs: 'Métodos de transferencia propuestos'
    value: 'Two new variants; available evidence does not establish broad cross-site superiority'
    valueEs: 'Dos variantes nuevas; la evidencia disponible no demuestra superioridad general entre sitios'
stack: [Python, NumPy, scikit-learn, PyPI]
---

BlastFrag is a published Python package used by the Fragmenta product. Release 0.6.0 adds two proposed transfer methods and a portable-form workflow. The package evaluates 97 measured blasts across 10 campaigns under three split protocols. In the reported site-held-out comparison, the proposed variants score above the cited comparators, but uncertainty spans zero; this does not establish broad cross-site superiority.

![BlastFrag evaluation split protocols](/images/projects/blastfrag_protocols.svg)

[PyPI package](https://pypi.org/project/blastfrag/) · [Source and release](https://github.com/fsantibanezleal/CAOS_BlastFrag/releases/tag/v0.06.000) · [Fragmenta product](https://fragmenta.fasl-work.com)
