<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00ff9c,100:0d1117&height=220&section=header&text=Vasudhevan%20Sudharsanan&fontSize=46&fontColor=00ff9c&fontAlignY=38&desc=low-latency%20systems%20%E2%80%A2%20market%20microstructure%20%E2%80%A2%20quant%20dev&descSize=17&descColor=c9d1d9&descAlignY=58" alt="header" />

<a href="https://github.com/vasuPrads">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2800&pause=900&color=00FF9C&center=true&vCenter=true&width=720&lines=%3E+reading+the+order+book+so+you+don%27t+have+to;%3E+limit+orders+%E2%80%A2+microprice+%E2%80%A2+queue+position;%3E+profiling+GPU+kernels+down+to+the+assembly;%3E+paper+trade+first.+trust+nothing.+measure+everything." alt="typing" />
</a>

<br/>

![CMU](https://img.shields.io/badge/Carnegie%20Mellon-INI%20%E2%80%A2%20MSAIE--IS-C41230?style=for-the-badge&logo=carnegiemellon&logoColor=white)
![Target](https://img.shields.io/badge/seeking-quant%20developer%20roles-00ff9c?style=for-the-badge&labelColor=0d1117)
![Grad](https://img.shields.io/badge/grad-May%202028-0d1117?style=for-the-badge&labelColor=161b22&color=58a6ff)

</div>

---

```console
vasu@cmu:~$ whoami
Vasudhevan Sudharsanan  // Pittsburgh, PA  (from India)

vasu@cmu:~$ cat /etc/profile
role       : MS AI Engineering (Information Security), CMU INI
focus      : low-level systems, market microstructure, performance engineering
previously : Fidelity Investments
building   : limit-order-book engines, GPU kernel profiling, secret-scanning tooling
hunting    : quant developer internships / full-time (2027-28)

vasu@cmu:~$ ./status.sh
[ OK ] paper trading only. never live. the code refuses live ports.
[ OK ] negative results get written down, not hidden.
```

## `>_ what i'm building`

<table>
<tr>
<td width="50%" valign="top">

### 📈 [NDX Options · LOB Trader](https://github.com/vasuPrads/ndx-options-lob-trader)
Order-book-pressure engine that paper-trades NASDAQ-100 options and IDEALPRO FX through the IBKR TWS API, with a live WebSocket dashboard. Includes a **cost gate** that refuses any trade whose recorded edge doesn't beat spread + commission. Today it blocks everything, which is the honest answer.

`Python` `FastAPI` `WebSocket` `SQLite` `ibapi`

</td>
<td width="50%" valign="top">

### 🇮🇳 NiftyLOB Apex *(private)*
Order-book-driven NIFTY 50 options engine on the Groww API. Runs in simulator and shadow mode only, containerised on a GCP VM in Mumbai. Next up: a DeepLOB-style model on the recorded books.

`Python` `Docker` `GCP` `Groww API`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔬 Complex GEMM on the GPU
Digging into how PyTorch schedules **complex matrix multiplication** on an RTX 4060 Laptop GPU, reading kernel assembly in Nsight Compute to see where the cycles actually go.

`CUDA` `Nsight Compute` `PyTorch`

</td>
<td width="50%" valign="top">

### 🛡️ PushGuard
VS Code extension + Python SDK from the Tech X hackathon: runs security scans and uses Git hooks to block pushes containing secrets or sensitive data.

`Python` `VS Code` `Git hooks`

</td>
</tr>
</table>

## `>_ signal → order`

```mermaid
flowchart LR
    A[L2 book + trades] --> B[features<br/>depth-weighted imbalance<br/>microprice offset<br/>2s momentum]
    B --> C{score ∈ −1..1<br/>gate: 3 ticks}
    C -->|pass| D[cost gate<br/>edge − 1σ > spread + fees]
    D -->|pass| E[risk engine<br/>caps · cooldown · kill switch]
    E --> F[IBKR paper order]
    D -->|fail| X[no trade]
    C -->|fail| X
    style D fill:#0d1117,stroke:#00ff9c,color:#00ff9c
    style X fill:#161b22,stroke:#f85149,color:#f85149
```

## `>_ stack`

<div align="center">

![Python](https://img.shields.io/badge/Python-0d1117?style=flat-square&logo=python&logoColor=3776AB)
![FastAPI](https://img.shields.io/badge/FastAPI-0d1117?style=flat-square&logo=fastapi&logoColor=009688)
![PyTorch](https://img.shields.io/badge/PyTorch-0d1117?style=flat-square&logo=pytorch&logoColor=EE4C2C)
![CUDA](https://img.shields.io/badge/CUDA-0d1117?style=flat-square&logo=nvidia&logoColor=76B900)
![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=2496ED)
![GCP](https://img.shields.io/badge/GCP-0d1117?style=flat-square&logo=googlecloud&logoColor=4285F4)
![SQLite](https://img.shields.io/badge/SQLite-0d1117?style=flat-square&logo=sqlite&logoColor=003B57)
![Git](https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=F05032)
![Linux](https://img.shields.io/badge/Linux-0d1117?style=flat-square&logo=linux&logoColor=FCC624)
![Flutter](https://img.shields.io/badge/Flutter-0d1117?style=flat-square&logo=flutter&logoColor=02569B)

</div>

## `>_ lab notes`

- **Microstructure first.** I record the live book, test whether the score predicts the next 1–60 s of price by more than it costs to trade, and only then let a bot near an order.
- **A 20-minute FX paper run lost $225 net** (21 round trips, 1 winner, $86 of it commission). That post-mortem is in the repo and it's the reason the cost gate exists.
- **Shipped before grad school:** a diet-tracking app used by 500+ gym students.

## `>_ stats`

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=vasuPrads&show_icons=true&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=00ff9c&icon_color=00ff9c&text_color=c9d1d9" alt="stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=vasuPrads&layout=compact&theme=github_dark&hide_border=true&bg_color=0d1117&title_color=00ff9c&text_color=c9d1d9" alt="top langs" />

<img src="https://streak-stats.demolab.com?user=vasuPrads&theme=github-dark-blue&hide_border=true&background=0d1117&ring=00ff9c&fire=00ff9c&currStreakLabel=00ff9c" alt="streak" />

</div>

## `>_ ping me`

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=0A66C2)](https://www.linkedin.com/in/)
[![Email](https://img.shields.io/badge/email-0d1117?style=for-the-badge&logo=gmail&logoColor=EA4335)](mailto:)

<sub>`while (alive) { read(book); measure(edge); if (edge <= cost) continue; }`</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:00ff9c,100:0d1117&height=100&section=footer" alt="footer" />

</div>
