<div align="center">

# `> hello_world();`
### **Chinmay Patil** · AI Engineer · Applied AI & Backend Systems
**Python, LLM applications, and software used by real teams.**  
`LLM Applications` · `AI Agents` · `MCP` · `Backend Engineering`

![Role](https://img.shields.io/badge/AI_Engineer-a56cf0?style=for-the-badge&labelColor=1a1030)
![Paper](https://img.shields.io/badge/IEEE_ICPCSN_2026-Co--author-a56cf0?style=for-the-badge&labelColor=1a1030)
![Degree](https://img.shields.io/badge/B.E._AI_%26_Data_Science-2026-a56cf0?style=for-the-badge&labelColor=1a1030)

<a href="https://www.linkedin.com/in/chinmay-patil-10xyz"><img src="https://img.shields.io/badge/LinkedIn-Connect-a56cf0?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1a1030"/></a>
<a href="https://github.com/Chinmay-10?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-a56cf0?style=for-the-badge&logo=github&logoColor=white&labelColor=1a1030"/></a>
<a href="mailto:patilchinmay100@gmail.com"><img src="https://img.shields.io/badge/Email-patilchinmay100@gmail.com-a56cf0?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1a1030"/></a>

</div>

---

## ✦ About Me

I build **applied AI products, LLM-powered workflows, and reliable backend systems**. My work includes AI-assisted video creation, MCP integrations, secure multi-tenant RAG, and agent-assisted decision systems.

Currently an **AI Engineer Intern at Everymedia Technologies**, building web and desktop AI tools for media workflows, along with MCP integrations and graphics automation. I also co-authored research on privacy-preserving federated learning for intrusion detection.

---

## 🛠️ Tech Stack

<div align="center">

**Languages & Backend**

<img src="https://skillicons.dev/icons?i=py,fastapi&theme=dark" /><br>
`Python` · `TypeScript` · `JavaScript` · `Next.js` · `React` · `Electron` · `Node.js` · `Express` · `FastAPI` · `REST APIs` · `Authentication & Authorization`

**Machine Learning & GenAI**

<img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn,pandas,numpy&theme=dark" /><br>
`Machine Learning` · `Deep Learning` · `NLP` · `Generative AI` · `LLMs` · `RAG` · `Prompt Engineering`<br>
`PyTorch` · `TensorFlow` · `Scikit-learn` · `Pandas` · `NumPy`

**LLM Frameworks, Agents & Vector DBs**

`LLM APIs` · `MCP` · `MCP Apps` · `Whisper` · `Gemma` · `LangChain` · `LangGraph` · `Hugging Face` · `AI Agents` · `Qdrant` · `FAISS` · `Ollama`

**Databases**

<img src="https://skillicons.dev/icons?i=postgres,mysql,sqlite&theme=dark" /><br>
`MongoDB` · `PostgreSQL` · `MySQL` · `SQLite` · `Redis`

**DevOps & Tools**

<img src="https://skillicons.dev/icons?i=docker,git,github,githubactions&theme=dark" /><br>
`Docker` · `Git` · `GitHub` · `GitHub Actions` · `CI/CD` · `FFmpeg` · `Remotion` · `ONNX`

</div>

---

## 💼 Experience

### AI / Full-stack Engineer Intern · Everymedia Technologies
*Oct 2026 – Present · Mumbai*

Building internal tools for video editing and graphics workflows, spanning web apps, desktop apps, local AI and production operations.

- **Clipwise:** Developed a shared Next.js and Electron application for generating captioned short-form clips from long videos, available on the web and Windows/macOS.
- Built a **local-first AI pipeline** using Whisper for transcription and Gemma through Ollama for transcript-based clip selection, with Claude-assisted analysis and fallback workflows.
- Implemented video processing with **yt-dlp, FFmpeg and Remotion**, including vertical reframing, captions and selective rendering.
- Built an **MCP integration** so editors can work with clips, captions and transcripts from Claude.
- Worked on desktop updates, job recovery, resumable uploads, diagnostics and administrative monitoring.
- **Graphics automation:** Built a batch poster workflow using validated templates and computer vision for background removal, face detection and image upscaling, with browser-side processing to reduce unnecessary uploads.
- **StyleCut:** Developed a Node.js MCP server using MCP Apps to present an interactive design-style picker inside Claude.

*Company-owned applications are described at a high level. Source code and internal operational details are not public.*

### AI Evaluation Task Developer · Parsewave (Contract)
*Jul 2026*

- Designed challenging but unambiguous model evaluation and training tasks with reference (oracle) solutions.
- Added realistic constraints and edge cases to reveal genuine model reasoning failures, targeting failure in at least three of five test runs without artificial ambiguity.

### Technology Development Intern · Cosmic Technology Lab
*Jan 2026 – Jun 2026 · Remote*

- Developed Python/FastAPI services for AI and document-processing workflows.
- Worked on RAG pipelines, semantic retrieval, document ingestion and LLM integrations.

---

## 📂 Featured Projects

<table>
<tr>
<td width="50%" align="center">
<a href="https://github.com/Chinmay-10/privatai-rag"><img src="assets/project-1.svg" alt="PrivateAI-RAG" width="100%"/></a>
</td>
<td width="50%" align="center">
<a href="https://github.com/Chinmay-10?tab=repositories"><img src="assets/project-2.svg" alt="Adaptive Hybrid Reconciliation Engine" width="100%"/></a>
</td>
</tr>
</table>

<details>
<summary><b>✦ PrivateAI-RAG — Features & technical highlights</b></summary>

<br>

- Built a secure multi-tenant Retrieval-Augmented Generation (RAG) platform for enterprise knowledge retrieval.
- Developed document ingestion, chunking, embedding, indexing, and semantic search pipelines using Qdrant.
- Integrated local LLMs through Ollama with FastAPI APIs for privacy-preserving document question answering.
- Implemented JWT authentication, role-based access control (RBAC), and tenant-aware data isolation.
- Containerized the complete application using Docker for reproducible local deployment.

**Stack:** `Python` `FastAPI` `Qdrant` `Ollama` `Docker`

</details>

<details>
<summary><b>✦ Adaptive Hybrid Reconciliation Engine — Features & technical highlights</b></summary>

<br>

- Built a hybrid decision engine routing only ambiguous invoice cases to an LLM agent, keeping deterministic logic for the rest.
- Designed a self-learning loop that promotes validated agent decisions into deterministic rules, cutting repeat LLM calls.
- Enforced evidence and approval-rate thresholds to block unsafe or unstable patterns from auto-promotion.
- Shipped REST APIs, a live monitoring dashboard, and audit-logged persistence, backed by 17 passing tests.

**Stack:** `Python` `FastAPI` `LLM Agents` `Rule Learning` `Pytest`

</details>

---

## 🚀 Additional Engineering Projects

| Project | Engineering focus |
| --- | --- |
| **Clipwise** *(company project)* | Next.js/Electron video clipping tool with local AI, captioning, rendering, MCP integration and recovery workflows. |
| **MandateGate** | Signed, scoped, expiring payment mandates; Ed25519 verification, replay protection, policy enforcement, and step-up approval. |
| **Hybrid Reconciliation Agent** | Deterministic invoice checks, LLM judgment for ambiguous cases, confidence-based escalation, audit trails, and learned rules. |\n| **Graphics Automation** *(company project)* | Template-based poster generation with computer vision, validation and browser-side image processing. |\n| **StyleCut** *(company project)* | MCP server with an interactive design-style picker inside Claude. |

*Company-owned work is described at a high level; proprietary source code is not shared.*

---

## 📄 Research

**Privacy-Preserving Personalized Federated Learning for Intrusion Detection Systems** · *IEEE ICPCSN 2026*

- Co-authored and presented research on personalized federated learning with Differential Privacy for intrusion detection.

---

## 🎓 Education

**Bachelor of Engineering** — Major in Artificial Intelligence & Data Science  
New Horizon Institute of Technology and Management, Thane, India · *Nov 2022 – May 2026*
