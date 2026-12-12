---
title: 'DinHot, Holography Studio for Programmable Light Fields'
titleEs: 'DinHot, Estudio Holográfico de Campos de Luz Programables'
slug: holographic-tweezers
date: 2026-12-08
category: computational-optics
family: optics
excerpt: 'A browser-based workbench for comparing optical-trap designs under stated assumptions. DinHot makes the case, method, modeled device and modeled output reviewable together.'
excerptEs: 'Un espacio de trabajo en el navegador para comparar diseños de trampas ópticas bajo supuestos explícitos. DinHot permite revisar en conjunto el caso, el método, el dispositivo modelado y el resultado modelado.'
icon: tabler:focus-2
tags: [optics, holography, product-engineering, simulation, browser-workbench]
proprietary: false
featured: false
assetPatterns: [dinhot_00_cover, dinhot_pain, dinhot_situation, dinhot_architecture, dinhot_method, dinhot_004_]
github: 'https://github.com/fsantibanezleal/CEFOP_DinHot'
demo: 'https://dinhot.fasl-work.com'
website: 'https://dinhot.fasl-work.com'

challenge: 'Comparing optical-trap designs is difficult when cases, device assumptions and measurement criteria vary between runs. The decision is how a design performs under a stated setup, what trade-offs appear, and which results are modeled rather than measured on physical equipment.'
challengeEs: 'Comparar diseños de trampas ópticas es difícil cuando los casos, los supuestos del dispositivo y los criterios de medición varían entre ejecuciones. La decisión es cómo se comporta un diseño bajo una configuración explícita, qué compensaciones aparecen y qué resultados son modelados en lugar de medidos en equipos físicos.'

approach: 'DinHot organizes a case, setup, method, seed and metric into a repeatable review workflow. Release 0.02.008 corrects the B1 method label in its technical report; benchmark data, bake and measured results are unchanged. The static browser workbench replays versioned evidence and re-runs only methods and cases admitted by its live-lane gate. It models the device and camera feedback; it does not control an SLM or camera.'
approachEs: 'DinHot organiza cada caso, configuración, método, semilla y métrica en un flujo de revisión reproducible. La versión 0.02.008 corrige la etiqueta del método B1 en el informe técnico; los datos del benchmark, el bake y los resultados medidos no cambian. El espacio de trabajo estático en el navegador reproduce evidencia versionada y vuelve a ejecutar solo métodos y casos admitidos por su compuerta del carril en vivo. Modela el dispositivo y la retroalimentación de cámara; no controla un SLM ni una cámara.'

businessContext: 'For teams assessing programmable-light designs, choosing an algorithm is only part of the work. They also need to see how setup assumptions, device limits and measurement criteria shape the result. DinHot gives that review a common case and comparison basis while keeping synthetic output distinct from evidence collected on a physical instrument.'
businessContextEs: 'Para los equipos que evalúan diseños de luz programable, elegir un algoritmo es solo una parte del trabajo. También necesitan ver cómo los supuestos de configuración, los límites del dispositivo y los criterios de medición afectan el resultado. DinHot ofrece una base común de casos y comparación, y mantiene separados los resultados sintéticos de la evidencia obtenida en un instrumento físico.'
strategicValue: 'This is applied product engineering around a decision: align the model and metric with the use case, compare methods under shared conditions, and make uncertainty and execution limits visible. Release 0.02.008 contains 1,404 benchmark rows; its deadline rule excludes over-budget runs from wins and recommendations. The report correction changes no evidence or conclusions. These are simulator results, not operational or laboratory outcomes.'
strategicValueEs: 'Es ingeniería de producto aplicada a una decisión: alinear el modelo y la métrica con el caso de uso, comparar métodos bajo condiciones compartidas y hacer visibles la incertidumbre y los límites de ejecución. La versión 0.02.008 contiene 1.404 filas de benchmark; su regla de plazo excluye las ejecuciones fuera de presupuesto de las victorias y recomendaciones. La corrección del informe no cambia la evidencia ni las conclusiones. Son resultados del simulador, no resultados operacionales ni de laboratorio.'

kpis: []

metrics:
  - label: 'Released version'
    labelEs: 'Versión publicada'
    value: '0.02.008'
    valueEs: '0.02.008'
  - label: 'Methods in comparison'
    labelEs: 'Métodos en comparación'
    value: '24, under common tasks, seeds and metrics'
    valueEs: '24, bajo tareas, semillas y métricas comunes'
  - label: 'Defined case coverage'
    labelEs: 'Cobertura de casos definidos'
    value: '1,404 benchmark rows, with deadline checks in every phase'
    valueEs: '1.404 filas de benchmark, con verificación de plazo en cada fase'
  - label: 'Execution model'
    labelEs: 'Modelo de ejecución'
    value: 'Offline bake, static replay and gated browser execution'
    valueEs: 'Procesamiento fuera de línea, reproducción estática y ejecución acotada en el navegador'

stack: [Python, NumPy, TypeScript, React, 'Web Workers', Vite]
---

## A workbench for review

DinHot is a browser-based simulator and evaluator for optical trap arrays and shaped light fields. The current product grew from DinHotSys, a C++ desktop tool developed at CEFOP. Release 0.02.008 continues that work as a versioned product workflow with a static browser interface, a Python pipeline and a TypeScript engine for the cases and methods that pass the live-lane gate. This release corrects the B1 method label in the technical report; the bake, benchmark data and results are unchanged. [Technical report](https://doi.org/10.5281/zenodo.24962197).

The product is designed to make the review conditions visible: a named case, an optical setup, a method, a seed and the metrics used to compare the result. The diagram gallery shows the operating context, the proposed modeled bench, the application flow, the execution lanes and the method scope.

## What the release can support

Release 0.02.008 records 1,404 benchmark rows and checks the deadline in every phase. Three of 210 one-second rows exceeded the 1.5x budget; the release excludes over-budget rows from wins and recommendations. Absolute values are outputs of the stated model, not measurements from a calibrated instrument. The browser re-runs only eligible cases and methods. Other versioned results are replayed from committed artifacts.

The release also shows why the comparison basis matters. Device-aware refinement has a slightly lower median spread on the modeled crosstalk device, while normalized-error optimization has a lower median on the modeled 4-bit device; five seeds do not establish a reliable winner. In a separate frame-sequence comparison, flicker-bounded sequences reduce phase steps and spread against linear interpolation, while a five-iteration per-frame method is faster and has a higher transient minimum. The continuation curve is not a Pareto-front claim, and its conclusions depend on the metric. These distinctions make the evidence more useful in a management review.

## Product boundary

DinHot is not a hardware driver. It does not communicate with a spatial light modulator or a physical camera. The device response and camera feedback are modeled. Its value today is an inspectable, repeatable software workflow for evaluating design choices before any claim about physical operation.

[Open the live workbench](https://dinhot.fasl-work.com) · [View the source repository](https://github.com/fsantibanezleal/CEFOP_DinHot)
