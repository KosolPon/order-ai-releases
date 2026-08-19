<div align="center">

# ⚡ Order-AI

**The Agentic Coding & Software Architecture Platform for Professional Developers**

[![Version](https://img.shields.io/badge/version-6.42.0-orange.svg?style=flat-square)](https://github.com/KosolPon/order-ai-releases/releases)
[![Svelte 5](https://img.shields.io/badge/Svelte-5%20Runes-FF3E00?style=flat-square&logo=svelte&logoColor=white)](https://svelte.dev)
[![Bun](https://img.shields.io/badge/Runtime-Bun-fbf0df?style=flat-square&logo=bun&logoColor=black)](https://bun.sh)
[![Tauri](https://img.shields.io/badge/Desktop-Tauri%20Rust-24C8D8?style=flat-square&logo=tauri&logoColor=white)](https://tauri.app)
[![Platform](https://img.shields.io/badge/Platform-macOS%20|%20Windows%20|%20Linux-blue?style=flat-square)](#-ดาวน์โหลดตัวติดตั้ง-downloads)

<p align="center">
  <a href="#-จุดเด่นและฟีเจอร์หลัก-key-features">ฟีเจอร์เด่น</a> •
  <a href="#-ดาวน์โหลดตัวติดตั้ง-downloads">ดาวน์โหลด</a> •
  <a href="#-การติดตั้งสำหรับนักพัฒนา-development">ติดตั้งและพัฒนา</a> •
  <a href="#-สถาปัตยกรรมระบบ-tech-stack">Tech Stack</a> •
  <a href="#-เอกสารอ้างอิง-documentation">เอกสารอ้างอิง</a>
</p>

</div>

---

**Order-AI** ไม่ใช่แค่ Chatbot ทั่วไป แต่เป็น **Autonomous Engineering Pipeline & Architectural Partner** ที่ออกแบบมาเพื่อแก้ไขปัญหา **Reviewer Fatigue**, **AI Amnesia** และ **Technical Debt** ด้วยระบบ Plan-File Pattern, Two-Tier Memory, Surgical Fuzzy Patching และ Zero-Trust Verification

---

## ✨ จุดเด่นและฟีเจอร์หลัก (Key Features)

### 🤖 1. Multi-Provider AI & 100% Local-First
* **Local LLMs (Ollama):** รันโมเดลบนเครื่องของคุณเอง 100% เช่น `gemma4`, `qwen2.5-coder`, `llama3.3` ปลอดภัยสูงสุดและฟรี ไม่มีค่าใช้จ่าย API
* **Cloud Models:** รองรับ **Google Gemini** (Gemini 2.5 / 3.7 Flash) และ **OpenAI** (GPT-5.6 / GPT-4o) พร้อมระบบ Streaming
* **Live tok/s & Elapsed Time:** แถบแสดงความเร็วในการประมวลผล (Token/วินาที) และเวลาที่ใช้ใต้ทุกข้อความ

### 🎨 2. AI Image Generation & Media Lightbox
* **Local ComfyUI Integration:** สร้างรูปภาพ Mockup, Icon หรือภาพประกอบผ่าน Stable Diffusion (SDXL) ฟรีบนเครื่องคอมพิวเตอร์ของคุณ
* **Cloud Image Providers:** รองรับทั้ง OpenAI GPT Image และ Google Gemini Imagen
* **Media Lightbox:** ตัวดูภาพขนาดเต็มจอ รองรับการ Zoom, Pan, Copy และ Download ไฟล์ความละเอียดสูง

### ❓ 3. Requirement Grilling (`<ask-questions>` / `/grill-me`)
* **Interactive Question Cards:** เมื่อสั่งงานที่มีความคลุมเครือ AI จะส่งการ์ดแบบสอบถามแบบ Interactive (มีตัวเลือก Multiple-choice และช่องกรอกข้อความ) เพื่อเคลียร์สเปกก่อนเริ่มเขียนโค้ด
* **Requirements Registry:** บันทึกข้อกำหนดที่ตกลงกันไว้ลงใน `docs/requirements/<slug>.md` เพื่อใช้อ้างอิงตลอดโปรเจกต์

### ⚡ 4. Workstream Pipeline (`/ws` & `/ws all`)
* **Checklist Execution:** สั่งรันงานตาม Checklist ใน `.ai/task.md` ทีละข้อด้วย `/ws <ลำดับ>` หรือรันต่อเนื่องอัตโนมัติด้วย `/ws all`
* **Auto-Stop Safety:** ระบบจะหยุดทำงานทันทีหากพบข้อผิดพลาดระหว่างทาง เพื่อป้องกันการเขียนโค้ดทับซ้อน

### 📋 5. Plan-File Pattern (`/plan` & `.ai/task.md`)
* **Spec-Driven Planning:** พิมพ์ `/plan <เป้าหมาย>` เพื่อให้ AI วางแผนและสร้าง Checklist ลงไฟล์ `.ai/task.md` ในโครงการโดยตรง ติดไปกับ Git
* **Auto-Tick Revert Guard:** AI จะติ๊กผ่าน `[x]` ได้ต่อเมื่อรันสคริปต์ตรวจเช็คหรือเทสผ่านจริง หากโมเดลติ๊กเองโดยไม่มีหลักฐาน ระบบจะดึงสถานะกลับเป็น `[ ]` ทันที

### 🧠 6. Two-Tier Project Memory (`.ai/memory/`)
* **Tier 1 (INDEX.md):** ดัชนีความจำสรุปย่อขนาดเล็กที่ AI อ่านทุกเทิร์น ประหยัดโควตาและไม่ลืมกฎเหล็ก
* **Tier 2 (Topic Files):** ไฟล์ความรู้เฉพาะเรื่อง เช่น `architecture.md`, `rules.md`
* **คำสั่ง `/learn`:** สอนและบันทึกข้อตกลงใหม่ลงในหน่วยความจำของโครงการได้ตลอดเวลา

### 🛡️ 7. Zero-Leak Data Firewall & Security
* **Provider Data Firewall:** ควบคุมและตรวจสอบความปลอดภัยก่อนส่งข้อมูลออกภายนอก
* **Terminal Approval Gates:** มีตัวกั้นและขอการยืนยันก่อนรันคำสั่งที่อาจมีความเสี่ยงต่อระบบ
* **Deterministic Secret Scanner:** สแกนหา API Keys และช่องโหว่ความปลอดภัยแบบอัตโนมัติ

---

## 📦 ดาวน์โหลดตัวติดตั้ง (Downloads)

ดาวน์โหลดตัวติดตั้งเวอร์ชันล่าสุดสำหรับระบบปฏิบัติการของคุณได้ที่ [Order-AI Releases](https://github.com/KosolPon/order-ai-releases/releases/latest):

| ระบบปฏิบัติการ | รูปแบบไฟล์ตัวติดตั้ง | สถาปัตยกรรมที่รองรับ |
| :--- | :--- | :--- |
| 🍏 **macOS** | `.dmg` / `.app.tar.gz` | Universal (Apple Silicon M1/M2/M3/M4 & Intel) |
| 🪟 **Windows** | `.exe` (NSIS) / `.msi` / `.zip` | x64 |
| 🐧 **Linux** | `.deb` / `.AppImage` | x86_64 |

> 🔄 **ระบบ Auto-Update:** ตัวโปรแกรมรองรับการตรวจจับและอัปเดตเวอร์ชันใหม่โดยอัตโนมัติผ่าน Tauri Updater

---

## 🛠️ สถาปัตยกรรมระบบ (Tech Stack)

| ส่วนประกอบ | เทคโนโลยีที่เลือกใช้ |
| :--- | :--- |
| **Runtime & Package Manager** | [Bun](https://bun.sh) (100% Bun-first) |
| **Frontend Framework** | [Svelte 5](https://svelte.dev) (Runes exclusively: `$state`, `$derived`, `$props`, `$effect`) + SvelteKit |
| **Desktop Runtime** | [Tauri 2.x](https://tauri.app) (Rust Native Shell) |
| **Styling System** | Vanilla CSS + Glassmorphism Theme Tokens (รองรับ Dark / Light Themes) |
| **Database & Storage** | IndexedDB via [Dexie.js](https://dexie.org) พร้อมระบบ High-Performance Zero-Copy Backup |
| **AI Providers** | Local Ollama, Google Gemini API, OpenAI API, Local ComfyUI (Stable Diffusion) |
| **RAG Embeddings** | Transformers.js (`all-MiniLM-L6-v2` ใน Web Worker) + Symbol-level AST Search |

---

<div align="center">
  <p>Built with ❤️ for Software Architects & Real Engineers.</p>
  <p>© 2026 Order-AI Platform. All rights reserved.</p>
</div>
