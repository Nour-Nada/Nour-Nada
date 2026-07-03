<div align="center">

<!-- Animated header banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Nour%20Nada&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Systems%20and%20Backend%20Engineer&descAlignY=55&descSize=18" width="100%"/>

<!-- Typing animation -->
<a href="https://github.com/Nour-Nada">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Systems+and+backend+engineering;C%2B%2B+%C2%B7+networking+%C2%B7+distributed+systems;Building+open-source+self-hosted+software;From+raw+sockets+to+full+web+apps" alt="Typing animation" />
</a>

<br/><br/>

<!-- Social badges -->
<a href="https://nour-nada.github.io/website-portfolio/">
  <img src="https://img.shields.io/badge/Portfolio-2c5364?style=for-the-badge&logo=firefox&logoColor=white" alt="Portfolio"/>
</a>
<a href="https://www.linkedin.com/in/nour-nada-086aba30a/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:nour.nada.dev@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="https://github.com/Nour-Nada?tab=followers">
  <img src="https://img.shields.io/badge/Follow-203a43?style=for-the-badge&logo=github&logoColor=white" alt="Follow on GitHub"/>
</a>

</div>

<br/>

<!-- ============ FLAGSHIP PROJECT ============ -->

<table>
<tr>
<td width="2000" align="center">

<h2 align="center">☁️ Sorbus — Self-Hosted Cloud Storage</h2>

<p align="center"><b>Your files. Your hardware. No subscription.</b><br/>
An open-source, lightweight Dropbox / Google Drive alternative that runs on your own machine.</p>

<p align="center">
  <img src="https://img.shields.io/badge/C++-f34b7d?style=flat-square&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
</p>

<details>
<summary><b>🔍 Architecture overview</b></summary>
<br/>

<div align="left">

- ⚙️ **C++ HTTP file server** with direct filesystem access, SQLite metadata in WAL mode, owner/editor/viewer access control, and lazy per-folder loading to keep payloads small
- 🔐 **Node.js/Express API gateway** as the sole public security boundary — JWT verification, bcrypt password hashing, rate limiting, and CORS enforcement across 40+ endpoints
- 🖥️ **React SPA** with three file-browser views, drag-and-drop uploads with live progress, and automatic token refresh
- 🐳 **Containerized web tier** (Docker Compose + nginx) exposed through a Cloudflare tunnel, while the file server stays native for root filesystem access

</div>

</details>

<p align="center">
  <a href="https://github.com/Nour-Nada/Sorbus"><b>⭐ Explore the repo</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/Nour-Nada/Sorbus/issues"><b>🐛 Report an issue</b></a> &nbsp;·&nbsp;
  <b>🔀 PRs welcome</b>
</p>

</td>
</tr>
</table>

<!-- ============ PROJECT GRID ============ -->

## 🚀 Projects

<table>
<tr>
<td width="1000" valign="top">

<h3 align="center"><a href="https://github.com/Nour-Nada/IRC_Application">💬 IRC Application</a></h3>

<p align="center">A chat application built on a <b>custom application-layer protocol over TCP/IP</b> — stateful stream framing, room management, private messaging, and concurrent file transfer on a multithreaded server with end-to-end Fernet encryption.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Sockets-203a43?style=flat-square" alt="Sockets"/>
  <img src="https://img.shields.io/badge/Multithreading-203a43?style=flat-square" alt="Multithreading"/>
</p>

</td>
<td width="1000" valign="top">

<h3 align="center"><a href="https://github.com/Nour-Nada/BeHelp-Hackathon">🤝 BeHelp</a></h3>

<p align="center">Volunteer platform built with a 3-person team at the PSU Hackathon — real-time event creation and RSVPs. I designed the backend architecture and data schema to support thousands of concurrent users.</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase"/>
</p>

</td>
</tr>
<tr>
<td width="1000" valign="top">

<h3 align="center">🎨 Vertex-Reader</h3>

<p align="center">A Blender performance addon that identifies high-vertex-count objects to reduce render latency. Shipped with full technical documentation — <b>⭐ 5-star rated</b> by users.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3572A5?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Blender_API-E87D0D?style=flat-square&logo=blender&logoColor=white" alt="Blender API"/>
</p>

</td>
<td width="1000" valign="top">

<h3 align="center"><a href="https://github.com/Nour-Nada/website-portfolio">🌐 Portfolio Website</a></h3>

<p align="center">My personal site with interactive 3D elements — where backend engineering and 3D art meet. <a href="https://nour-nada.github.io/website-portfolio/"><b>Visit it live →</b></a></p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML"/>
  <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
</p>

</td>
</tr>
</table>

<!-- ============ ABOUT ============ -->

## 👨‍💻 About Me

```cpp
class Nour {
public:
    std::string focus    = "Systems architecture & backend infrastructure";
    std::string happyAt  = "The layer where sockets, threads, and databases meet";
    std::string funFact  = "4+ years of Blender";

    std::vector<std::string> currentlyInto() {
        return { "Distributed systems", "Network protocols", "Self-hosted software" };
    }
};
```

- ⚙️ I work across the stack — C++ services, custom application-layer protocols, and socket-level networking, surfaced through modern web frontends
- ☁️ Focused on **self-hosted, open-source infrastructure** — that's why Sorbus exists
- 🎨 Outside of systems work, I've done **3D art in Blender for 4+ years** — photorealistic rendering, animation, and a published addon
- 🎓 CS student at Portland State University
- 📫 Reach me at [nour.nada.dev@gmail.com](mailto:nour.nada.dev@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/nour-nada-086aba30a/)

<!-- ============ TECH STACK ============ -->

## 🛠️ Tech Stack

<div align="center">

### Languages
<img src="https://skillicons.dev/icons?i=cpp,c,python,js,ts,html,css&theme=dark" alt="Languages"/>

### Backend & Data
<img src="https://skillicons.dev/icons?i=nodejs,express,react,postgres,sqlite,docker&theme=dark" alt="Backend and data"/>

### Tools
<img src="https://skillicons.dev/icons?i=linux,git,github,gitlab,vim,blender,ps&theme=dark" alt="Tools"/>

<br/>

`Distributed Systems` · `System Design` · `REST APIs` · `Microservices` · `TCP/IP` · `Concurrent Programming` · `Multithreading`

</div>

---

<div align="center">

*"From raw sockets to rendered pixels."*

<!-- Footer wave -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=120&section=footer" width="100%"/>

</div>
