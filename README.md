<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:3b82f6&height=190&section=header&text=Thomas%20Henwood&fontColor=ffffff&fontSize=48&fontAlignY=38&desc=Software%20Engineer%20%C2%B7%20AI%20%C2%B7%20Systems%20%C2%B7%20Backend&descAlignY=60&descSize=18" alt="Thomas Henwood" />

<a href="https://github.com/ThomasHWD">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=3B82F6&center=true&vCenter=true&width=620&lines=Software+Engineer;Building+RAG-powered+AI+products;From+C%2B%2B+systems+to+production+AI+platforms" alt="Typing SVG" />
</a>

<br/>

<a href="mailto:henwoodthomas95@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://github.com/ThomasHWD/TicketAI">
  <img src="https://img.shields.io/badge/Flagship-TicketAI-3b82f6?style=for-the-badge&logo=github&logoColor=white" alt="TicketAI" />
</a>

</div>

---

## 👋 About me

**Software engineer** who enjoys building robust, well-designed systems, from low-level **C/C++** to production-grade **AI platforms**. I care about clean architecture, solid fundamentals and shipping software that works end to end.

- 🎯 Currently building **TicketAI**, my flagship B2B SaaS (RAG, LLM inference, async backend)
- 🏛️ Strong foundations in **object-oriented design**: C++, UML modeling and design patterns
- 🧠 I implement core algorithms **from scratch** (ML, ray-casting, shell) to really understand how things work
- 🌐 At ease across the stack when a product needs it: backend, frontend, infra, CI/CD
- 🇫🇷 Working mostly in French-speaking contexts

---

## ⭐ Featured Project: TicketAI

> **RAG-based customer support automation for French-speaking organizations.**
> A B2B SaaS that turns incoming support tickets into accurate, validated answers, with humans in the loop where it matters.

### What it does

TicketAI routes every ticket through a **three-branch RAG pipeline**:

| Branch | Behavior |
| :--- | :--- |
| 🟢 **CANONIQUE** | Automatic replay of an already-validated canonical response |
| 🟡 **SUGGESTION** | Suggested answer, **validated by a human** and then promoted to canonical |
| 🔵 **Full RAG** | Hybrid retrieval, reranking, then **LLM generation** |

The system learns over time: validated suggestions become canonical answers, so recurring questions get answered faster and more consistently.

### Architecture

```mermaid
flowchart LR
    T[🎫 Ticket] --> E[BGE-M3<br/>Embeddings]
    E --> Q[(Qdrant<br/>Dense + Sparse · RRF)]
    Q --> R[Reranker<br/>HF TEI]
    R --> B{Routing}
    B -->|match| C[CANONIQUE<br/>auto-reply]
    B -->|close| S[SUGGESTION<br/>human validation]
    B -->|else| L[Full RAG<br/>Mistral Small · vLLM]
    S -.promotion.-> C
```

### Tech stack

<p align="left">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white" alt="Qdrant" />
  <img src="https://img.shields.io/badge/Valkey-6B46C1?style=for-the-badge&logo=redis&logoColor=white" alt="Valkey" />
  <img src="https://img.shields.io/badge/Celery-37814A?style=for-the-badge&logo=celery&logoColor=white" alt="Celery" />
  <img src="https://img.shields.io/badge/vLLM-000000?style=for-the-badge&logo=nvidia&logoColor=76B900" alt="vLLM" />
  <img src="https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

### Highlights

- 🔎 **Hybrid retrieval**: dense + sparse vectors in Qdrant, merged with **Reciprocal Rank Fusion (RRF)**
- 🌍 **Multilingual embeddings** with **BGE-M3** plus a dedicated reranker served via HuggingFace TEI
- 🚀 **Self-hosted LLM inference**: Mistral Small served with **vLLM** on an NVIDIA DGX Spark
- ⚙️ **Async processing** with Celery and dual queues, Valkey as broker/cache
- 🧪 **Lightweight CI/CD**: ML models are mocked so GitHub Actions stays fast
- 🖥️ **Two product spaces**: Validator/Admin and User, built in React + Vite + TypeScript + Tailwind + React Query

<div align="center">

<a href="https://github.com/ThomasHWD/TicketAI">
  <img src="https://img.shields.io/badge/Explore_TicketAI_→-3b82f6?style=for-the-badge" alt="Explore TicketAI" />
</a>

</div>

---

## 🧰 Tech Stack

<table>
  <tr>
    <td><b>🤖 AI & Data</b></td>
    <td>RAG · Embeddings · Reranking · LLM inference (vLLM) · Linear Regression · Gradient Descent · Python</td>
  </tr>
  <tr>
    <td><b>🌐 Full-Stack</b></td>
    <td>TypeScript · React · Node.js · FastAPI · WebSockets · TailwindCSS · HTML5/CSS</td>
  </tr>
  <tr>
    <td><b>🗄️ Data & Infra</b></td>
    <td>PostgreSQL · Qdrant · Valkey · SQL/NoSQL · Docker · GitHub Actions</td>
  </tr>
  <tr>
    <td><b>🏛️ Software Design</b></td>
    <td>OOP · UML · Design patterns · SOLID · Inheritance & polymorphism · Templates · RAII</td>
  </tr>
  <tr>
    <td><b>⚙️ Systems</b></td>
    <td>C · C++ · Processes (<code>fork</code>, <code>pipe</code>) · Memory management · Ray-casting · Low-level graphics</td>
  </tr>
</table>

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

---

## 🏛️ Software Design & C++ Mastery

Beyond writing code that works, I design code that **lasts**: modular, extensible and easy to reason about.

<table>
  <tr>
    <td width="50%" valign="top">

#### 🔷 Modern C++ & OOP
- **Inheritance** (simple & multiple), **polymorphism** and virtual dispatch
- **Abstract classes & interfaces**, pure virtual functions
- **Encapsulation** and clear class responsibilities
- **Canonical class form** (Orthodox Canonical Form), constructors/destructors, copy semantics
- **Templates** and generic programming, STL containers & algorithms
- **Memory management** and **RAII**

</td>
    <td width="50%" valign="top">

#### 📐 Design & Modeling
- **UML**: class, sequence and use-case diagrams to design before coding
- **Design patterns** (creational, structural, behavioral) applied where they bring real value
- **SOLID principles** and separation of concerns
- Designing **extensible architectures** through composition and abstraction

</td>
  </tr>
</table>

#### Example: modeling an extensible design (UML)

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        +area() double*
        +draw() void*
        +~Shape()
    }
    class Circle {
        -radius : double
        +area() double
        +draw() void
    }
    class Rectangle {
        -width : double
        -height : double
        +area() double
        +draw() void
    }
    class ShapeFactory {
        +create(type) Shape*
    }
    Shape <|-- Circle
    Shape <|-- Rectangle
    ShapeFactory ..> Shape : creates
```

<p align="left">
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/UML-FABD14?style=for-the-badge&logo=uml&logoColor=black" alt="UML" />
  <img src="https://img.shields.io/badge/Design_Patterns-6B46C1?style=for-the-badge" alt="Design Patterns" />
  <img src="https://img.shields.io/badge/OOP-3b82f6?style=for-the-badge" alt="OOP" />
  <img src="https://img.shields.io/badge/SOLID-0f172a?style=for-the-badge" alt="SOLID" />
</p>

---

## 🚀 Other Projects

<table>
  <tr>
    <td width="50%" valign="top">

### 🏓 [ft_transcendence](https://github.com/ThomasHWD/ft_transcendence)
**Real-time full-stack platform**

Full-stack **SPA** with **WebSockets** for real-time communication, a **Docker**-based architecture, secure user management and Elo-based performance statistics.

`TypeScript` `Node.js` `WebSockets` `Docker` `TailwindCSS`

</td>
    <td width="50%" valign="top">

### 📈 [ft_linear_regression](https://github.com/ThomasHWD/Linear-Regression)
**Machine learning from scratch**

**Linear regression** in Python to predict car prices: hand-written **gradient descent**, **Min-Max normalization** and data visualization, with no high-level ML library.

`Python` `Gradient Descent` `Data Viz`

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

### 🎮 [Cub3D](https://github.com/ThomasHWD/Cub3D)
**3D engine with ray-casting**

FPS-style rendering engine in **C**, inspired by Wolfenstein 3D: **ray-casting**, trigonometry-based calculations and pixel manipulation for optimal performance.

`C` `Ray-Casting` `Trigonometry`

</td>
    <td width="50%" valign="top">

### 🐚 [Minishell](https://github.com/ThomasHWD/Minishell)
**Unix command interpreter**

Minimal **Bash-like shell** in **C**: parsing, error handling, process management (`fork`), command chaining (`pipe`) and I/O redirections.

`C` `System Programming` `Unix`

</td>
  </tr>
</table>

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=ThomasHWD&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ThomasHWD&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top languages" />

</div>

---

## 📬 Get in touch

I'm open to discussing projects, collaborations and opportunities, especially around **AI products** and **full-stack development**.

<p align="left">
  <a href="mailto:henwoodthomas95@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email: henwoodthomas95@gmail.com" />
  </a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3b82f6,100:0f172a&height=100&section=footer" alt="footer" width="100%" />
