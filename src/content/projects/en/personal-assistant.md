---
title: personal-assistant
summary: "The assistant on this website: it gathers my work in one place and answers with the source of every fact. It runs a local model on a mini PC, with one summary per repository written through the Gemini API."
stack: [Python, RAG, Ollama, Gemini, Cloudflare, GitHub Actions]
demo: https://spikes.saenzvillaltacelia.com/asistente-web/
demoLabel: Documentation
image: ../../../assets/projects/personal-assistant.svg
imageAlt: Diagram of the assistant showing the corpus built every day and the path of a question
featured: true
order: 0
---

The assistant that answers questions about my public work and always cites its source. A small local model reads fragments of my repositories and, if none of them supports the answer, says it doesn't know. The architecture, deployment and risk analysis are explained in the spike (in Spanish). The code is in a private repository.
