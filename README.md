<img src="./banner.svg" alt="Upasana Sawhney, AI Engineer: RAG, LLM applications and AI for networks" width="100%">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/upasana-sawhney-0b68982b8/)

I build AI assistants that answer from real data and **say when they don't know**. My background is in electronics and networking, so I like bringing AI to the systems that keep offices running.

## What I build

| Project | What it does | Built with |
|---|---|---|
| **AI network monitoring** | Answers questions about live devices and alerts, and suggests fixes | TypeScript, React, Node.js, MongoDB, Ollama |
| **AI finance dashboard** | Turns expense and finance reports into charts and AI insights, and holds back AI statements whose numbers don't match | Python, Streamlit, PostgreSQL, Ollama |
| **RAG document assistant** | Answers questions from PDFs, using only what the document says | Python, NVIDIA Nemotron, LanceDB |
| **Visitor management app** | Registers visitors with a photo and emails their host | React, TypeScript, Express |

*These were built at work, so their code isn't public.*

## How my RAG assistant answers

```mermaid
flowchart LR
    Q([Question]) --> R[Search the PDF]
    R --> H{Relevant text found?}
    H -- Yes --> L[LLM answers from the top 3 passages]
    H -- No --> N([Says it could not find an answer])
    L --> A([Short, grounded answer])
```

## Toolbox

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-3C873A?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-13804A?style=flat-square&logo=mongodb&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-C93A3A?style=flat-square&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1D63ED?style=flat-square&logo=docker&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-222222?style=flat-square&logo=ollama&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA_Nemotron-5A8F00?style=flat-square&logo=nvidia&logoColor=white)
![LanceDB](https://img.shields.io/badge/LanceDB-6B4FBB?style=flat-square)
![Cisco CCNA](https://img.shields.io/badge/Cisco_CCNA-0F6F94?style=flat-square&logo=cisco&logoColor=white)
