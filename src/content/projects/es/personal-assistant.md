---
title: personal-assistant
summary: "El asistente de esta web: reúne mi trabajo en un solo punto y responde con la fuente de cada dato. Funciona con un modelo local en un miniPC, con un resumen por repositorio hecho con la API de Gemini."
stack: [Python, RAG, Ollama, Gemini, Cloudflare, GitHub Actions]
demo: https://spikes.saenzvillaltacelia.com/asistente-web/
demoLabel: Documentación
image: ../../../assets/projects/personal-assistant.svg
imageAlt: Esquema del asistente con el corpus que se genera cada día y el recorrido de una pregunta
featured: true
order: 0
---

El asistente que responde preguntas sobre mi trabajo público y cita siempre la fuente. Un modelo pequeño en local lee fragmentos de mis repositorios y, si ninguno respalda la respuesta, dice que no lo sabe. La arquitectura, el despliegue y el análisis de riesgos están explicados en el spike. El código está en un repositorio privado.
