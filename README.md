# DeepSource-ok-Modlu-Multimodal-Dok-man-Video-Asistan-
⚡ Interactive client-side Multimodal RAG assistant for technical PDFs &amp; YouTube videos with real-time timestamped citations and synchronized media playback.# 
🔍 DeepSource — Multimodal AI Knowledge Assistant

[![GitHub Pages](https://img.shields.io/badge/Live_Demo-GitHub_Pages-6366f1?style=for-the-badge&logo=github)](https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO_NAME/)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**DeepSource** is a client-side Multimodal RAG (Retrieval-Augmented Generation) assistant that indexes technical PDF documents and YouTube videos directly in the browser. It allows users to ask complex questions and receive verified answers with page-level and timestamped citations that synchronize with the media viewer.

---

## ✨ Key Features

* **Multimodal Ingestion:** Ingest and parse local PDF documents via `PDF.js` and YouTube video streams client-side without heavy backend overhead.
* **Timestamped & Page-Level Citations:** Minimizes hallucinations by grounding every answer with verified inline references (`[Sayfa X]`, `[MM:SS]`).
* **Synchronized Media Player:** Clicking any citation automatically seeks the embedded YouTube player to the exact second or focuses the document stage.
* **Zero-Server Client Architecture:** Runs entirely in the browser using modern vanilla JavaScript and Tailwind CSS CDN, deployable via GitHub Pages in seconds.
* **Responsive Split-Screen UI:** Modern developer-focused dark theme with side-by-side content preview and interactive chat feed.

---

## 🛠️ Built With

* **UI / Styling:** Tailwind CSS, Lucide Icons
* **Document Processing:** PDF.js (Mozilla)
* **Architecture:** Client-Side RAG & Semantic Chunking Engine
* **Deployment:** GitHub Pages

---

## 🚀 Live Demo & Usage

1. Open the [Live Demo](https://YOUR_GITHUB_USERNAME.github.io/YOUR_REPO_NAME/).
2. Select **PDF Dokümanı** to upload any research paper/technical guide, or switch to **YouTube Video** and paste a video URL.
3. Ask questions in the chat panel to explore content with verifiable citation links.

---

## 💻 Local Setup

Clone the repository and open `index.html` in any modern web browser:

```bash
git clone [https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_GITHUB_USERNAME/YOUR_REPO_NAME.git)
cd YOUR_REPO_NAME
# Open index.html directly or serve with VS Code Live Server
