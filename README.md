<h1 align="center">🗓️ Meu planner</h1>

<p align="center">Planner pessoal com semana, calendário e metas do ano.<br>Instala no celular e funciona sem internet.</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA">
</p>

<p align="center"><img src="docs/computador.png" alt="Tela da semana no computador, com tarefas de manhã, tarde e noite" width="100%"></p>

---

## ✨ O que tem

| | |
|---|---|
| 📋 **Semana** | Tarefas de manhã, tarde e noite, com lembretes |
| 📅 **Calendário** | Feriados nacionais, datas católicas calculadas para cada ano e datas próprias |
| 🎯 **Metas** | Metas do ano por área, divididas em passos, e metas do mês |
| 💾 **Cópia de segurança** | Baixa e restaura os dados em um arquivo |

## 🔒 Privacidade

Tudo o que a pessoa escreve fica só no aparelho dela (`localStorage`). Não há conta, servidor nem rastreamento, e este repositório não contém dados pessoais.

## 🚀 Como rodar

Não há dependências nem etapa de construção:

```bash
git clone https://github.com/Mirelasbianchi/meu-planner.git
cd meu-planner
python -m http.server 8428
```

Depois, abra http://localhost:8428.

## 📁 Estrutura

```
meu-planner/
├── index.html              # o aplicativo inteiro: telas, estilos e lógica
├── sw.js                   # service worker, para funcionar sem internet
├── manifest.webmanifest    # dados de instalação do PWA
└── icons/
```

---

<p align="center">Feito por <a href="https://github.com/Mirelasbianchi"><b>Mirela Bianchi</b></a> · <a href="https://www.linkedin.com/in/mirela-bianchi-608601254/">LinkedIn</a></p>
