# Advanced Space Life Supporter (ASLS)
### NASA Space Apps Challenge 2026 · Team Stellar Beat

**Challenge:** Create Health Monitoring Software for Astronauts on Space Missions
**Live app:** https://phbarcellos14.github.io/Hackathon-NASA_6ano_2026/ · **Demo video:** https://youtu.be/pYd9YXKOdg0

## We won the local stage

In the 2026 edition of the NASA Space Apps Challenge (850 registered participants, 209 teams and 162 projects sent to NASA), **Team Stellar Beat was selected by 21 judges as one of the 21 winning projects of the local stage**. The team is Paulo Henrique Barcellos and Alexandre Franchini Woo. We are now a **Global Nominee**.

According to the [official NASA Space Apps judging guide](https://www.spaceappschallenge.org/resources/judging-awards-guide/), the path is:

1. **Local stage / Global Nominees** (completed)
2. **Global Finalists and Honorable Mentions** (evaluated by NASA and partner agency experts)
3. **Global Winners** (10 winners chosen by the NASA executive committee)

## The problem

On missions to Mars, a message to Earth can take up to 24 minutes, so a flight surgeon cannot help in real time. ASLS is built for that gap.

## What we built

- **A 3D simulator/game** to train vital signs, heart auscultation and medical emergencies in microgravity.
- **Space Doc**, a decision-support dashboard that turns real NASA and ISS readings into simple alerts: green, yellow and red.

## How to run

It is a static web application (HTML, JavaScript and a local copy of Three.js). No installation needed.

- Open `index.html` in a browser (Chrome or Edge), or
- Serve the folder: `python -m http.server 8000` and open http://localhost:8000
- It also runs on GitHub Pages (Settings > Pages > branch `main`, folder root).

Main files: `index.html`, `spacedoc.html`, the `*3d.js` modules, `plan.js`, `narr.js`, and the folders `narr/` (audio) and `vendor/` (`three.min.js`).

---

## Português

### Vencemos a etapa local do NASA Space Apps Challenge 2026

Na edição de 2026 (850 inscritos, 209 times e 162 projetos enviados para a NASA), a **Team Stellar Beat foi selecionada por 21 jurados entre os 21 projetos vencedores da etapa local**. A equipe é formada por Paulo Henrique Barcellos e Alexandre Franchini Woo, e agora somos **Global Nominee**.

Pelo [Guia Oficial de Julgamento do NASA Space Apps](https://www.spaceappschallenge.org/resources/judging-awards-guide/), o caminho é:

1. **Etapa Local / Global Nominees** (concluída)
2. **Global Finalists e Honorable Mentions** (avaliação por especialistas da NASA e de agências parceiras)
3. **Global Winners** (10 vencedores globais escolhidos pelo comitê executivo da NASA)

### O problema

Em missões a Marte, uma mensagem até a Terra pode levar até 24 minutos, e o médico de voo não consegue ajudar em tempo real. O ASLS foi criado para essa lacuna.

### O que construímos

- **Um simulador/jogo 3D** para treinar sinais vitais, ausculta cardíaca e emergências médicas em microgravidade.
- **O Space Doc**, um painel de apoio à decisão que transforma leituras reais da NASA e da ISS em alertas simples: verde, amarelo e vermelho.

### Como rodar

É uma aplicação web estática (HTML, JavaScript e uma cópia local do Three.js). Não precisa instalar nada: abra o `index.html` no navegador, ou sirva a pasta com `python -m http.server 8000`.
