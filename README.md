<div align="center">

<img src="assets/banner.svg" width="100%" alt="Rayhane Lajmi — Network Automation · Cybersecurity · Telecom" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3500&pause=900&color=00B4D8&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Rayhane+Lajmi+%F0%9F%91%8B;Network+%26+Telecom+Engineering+Student;Network+Automation+%7C+Cybersecurity;Building+tools+that+talk+to+routers" alt="Typing intro" />

<p>
  <a href="https://www.linkedin.com/in/rayhane-lajmi-a07a22415"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:rayhane.lajmi888@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=RayhaneLajmi&style=for-the-badge&color=00B4D8&label=Profile+views" alt="Profile views" />
</p>

</div>

---

### 🧑‍💻 About me

- 🎓 Student at **ISTIC — Université de Carthage**, Tunisia
- 🏢 End-of-studies project (PFA) with **Tunisie Telecom**: a multi-vendor network orchestrator
- 🌐 Interested in **network automation**, **infrastructure** and **cybersecurity**
- 🛡️ Completed the **Cybersecurity Defense Analyst** career path
- 📫 Reach me on [LinkedIn](https://www.linkedin.com/in/rayhane-lajmi-a07a22415) or at **rayhane.lajmi888@gmail.com**

---

### 🚀 Featured project — RCPT Network Orchestrator

> Provision and audit multi-vendor routers straight from service tickets, safely.

<table>
<tr>
<td width="55%" valign="top">

- 🔌 Drives **Cisco IOS, Juniper Junos, Arista EOS, MikroTik RouterOS and FRR** over SSH
- 👀 **Config preview & diff** before anything touches a device
- 💾 Automatic **pre-deploy backup**, post-deploy verification and **auto-rollback** on failure
- 🔐 Role-based access (viewer / operator / admin), scrypt passwords, JWT sessions, account lockout, CSRF protection
- 🔑 Device credentials **encrypted at rest** (Fernet) and SSH host-key verification
- 🖥️ Runs as a **web app**, a **desktop app**, or a single **Windows .exe**
- 🐳 Team deployment with **Docker + Cloudflare Tunnel**
- ✅ **85 automated tests** (pytest)

</td>
<td width="45%" valign="top">

**Stack**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Paramiko](https://img.shields.io/badge/SSH-Paramiko-4D4D4D?style=flat-square&logo=gnubash&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

<sub>🔒 The source code is private. A demo is available on request.</sub>

</td>
</tr>
</table>

### 🔍 [net-drift-detector](https://github.com/RayhaneLajmi/net-drift-detector) — catch unauthorized router changes

> Compares every device's running config against a golden baseline and grades each change by risk: a new admin account or Telnet is **CRITICAL**, a description edit is **LOW**.

<table>
<tr>
<td width="55%" valign="top">

- 🧹 Per-vendor **noise filtering** (timestamps, byte counts, wrapped lines) so only real changes count
- 🧭 **Section-aware** diffs: knows `transport input telnet` sits inside `line vty 0 4`
- 🚨 YAML **severity rules**, and **Slack / Discord / email** alerts sent once per incident, not on every run
- 🔐 Secrets **redacted** before anything is printed, stored or sent
- 📈 SQLite history and a **FastAPI timeline UI**
- ✅ 62 tests, **CI** on Python 3.10–3.13 · try it with `netdrift check --mock`, no lab needed

</td>
<td width="45%" valign="top">

<a href="https://github.com/RayhaneLajmi/net-drift-detector"><img src="https://raw.githubusercontent.com/RayhaneLajmi/net-drift-detector/main/docs/timeline.png" alt="netdrift timeline UI" /></a>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Netmiko](https://img.shields.io/badge/SSH-Netmiko-4D4D4D?style=flat-square&logo=gnubash&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</td>
</tr>
</table>

---

### 🛠️ Tech stack

<div align="center">

**Networking**

![Cisco](https://img.shields.io/badge/Cisco_IOS-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Juniper](https://img.shields.io/badge/Juniper_Junos-84B135?style=for-the-badge&logo=junipernetworks&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=for-the-badge&logo=mikrotik&logoColor=white)
![GNS3](https://img.shields.io/badge/GNS3-2C2C2C?style=for-the-badge&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

**Languages & frameworks**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)

**Tools & platforms**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

</div>

---

### 📊 GitHub activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=RayhaneLajmi&show_icons=true&count_private=true&include_all_commits=true&theme=tokyonight&hide_border=true&border_radius=12" alt="GitHub stats" />
<img height="165" src="https://streak-stats.demolab.com?user=RayhaneLajmi&theme=tokyonight&hide_border=true&border_radius=12" alt="GitHub streak" />

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RayhaneLajmi/RayhaneLajmi/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RayhaneLajmi/RayhaneLajmi/output/github-contribution-grid-snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/RayhaneLajmi/RayhaneLajmi/output/github-contribution-grid-snake.svg" />
</picture>

</div>

---

<div align="center">
<sub>⚡ Always configuring something. Usually a router.</sub>
</div>
