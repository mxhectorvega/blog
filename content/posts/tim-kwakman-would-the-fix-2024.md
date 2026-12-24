---
title: "Tim Kwakman: ¿El fix de FDE y el TPM en slot 0?"
date: 2024-07-30T12:21:54-06:00
draft: false
tags: ["aeon", "fde", "tpm", "seguridad", "nota"]
categories: ["guias"]
summary: "Tim Kwakman pregunta si el fix para FDE ya no inscribe el TPM en el slot 0 cuando no se añadieron otros métodos, y si el slot 2 es el esperado."
---
## La pregunta de Tim Kwakman

Tim Kwakman revisó el código del fix para FDE y lanzó una duda: ¿ahora ya no se inscribe el TPM en el slot 0 si no se añadieron otros métodos? No es que importe demasiado, pero se pregunta si el slot 2 es el que se espera. Aclara que no lo ha probado, solo miró el código.

**Enlace al código:** [https://github.com/AeonDesktop/aeon-check/blob/main/aeon-check](https://github.com/AeonDesktop/aeon-check/blob/main/aeon-check)
