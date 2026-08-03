
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=250&color=0:6C63FF,100:00D4FF&text=Seema%20Yadav&fontAlign=50&fontAlignY=38&fontSize=55&fontColor=ffffff"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Poppins&size=24&duration=3000&pause=1000&center=true&width=900&lines=Aspiring+Software+Developer;B.Tech+IT+Student+%40+AKGEC;C%2B%2B+%7C+DSA+%7C+MERN+Stack;Building+Real+World+Projects;Open+Source+Enthusiast"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/seema-yadav-a55910358">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  <a href="https://seema0323-portfolio.netlify.app/">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white"/>
  </a>
  <a href="mailto:yadavseema0323@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

### 🚀 About Me

- 🎓 B.Tech IT @ AKGEC
- 💻 Aspiring Software Developer
- 🌱 Learning DSA, React, MERN / Full Stack
- 💼 Web Development Intern @ InAmigos Foundation
- 🎯 Goal: Product-based Software Engineer
- 📫 Reach me: yadavseema0323@gmail.com

---

### 🌐 Connect

<p align="left">
  <a href="https://www.linkedin.com/in/seema-yadav-a55910358" target="_blank">LinkedIn</a> •
  <a href="https://seema0323-portfolio.netlify.app/" target="_blank">Portfolio</a> •
  <a href="mailto:yadavseema0323@gmail.com">Email</a>
</p>

---

### 🛠 Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=cpp,java,html,css,js,react,nodejs,express,mongodb,tailwind,git,github,vscode" />
</p>

---

### 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=seema0323&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=seema0323&layout=compact&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com?user=seema0323&theme=tokyonight&hide_border=true" />
</p>

---

### 📈 Contribution Graph

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=seema0323&theme=tokyo-night&hide_border=true" />
</p>

---

### 🐍 Contribution Snake

<p align="center">
  <img src="https://raw.githubusercontent.com/seema0323/seema0323/output/github-contribution-grid-snake-dark.svg" />
</p>

> ⚠️ The snake animation is **not** a static image link — it needs a small GitHub Actions workflow running in your profile repo to generate it. Setup steps are below.

---

### 🚀 Featured Projects

- 🧠 **AI Public Complaint Duplicate Detector**
- 📊 **Student Dashboard**
- 🌐 **Portfolio Website**
- 📚 **DSA in C++**
- ⚛️ **React Projects**

---

### 🏆 Achievements

- 🌱 Open Source Learner
- 🔥 Consistent DSA Practice
- 🏗️ Building Real World Projects

---

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=seema0323&color=6C63FF&style=flat" alt="profile views"/>
</p>
name: Generate Snake Animation

on:
  schedule:
    - cron: "0 0 * * *"   # runs daily at midnight UTC
  workflow_dispatch: {}
  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write
    runs-on: ubuntu-latest
    steps:
      - name: Generate snake animation SVG
        uses: Platane/snk@v3
        with:
          github_user_name: seema0323
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - name: Push output to output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

