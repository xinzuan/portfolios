# VANIA VELDA

vaniavelda88@gmail.com | xinzuan.github.io/portfolios | Seoul, South Korea | Open to relocation | Work authorization outside South Korea required

NLP and speech ML engineer with 3+ years as STRA's only AI engineer at a Samsung spin-off.

---

## EXPERIENCE

### AI Engineer – STRA

*Aug 2023 – Present*

The company's only AI engineer, responsible for its models, from data preparation and training to evaluation, deployment and ongoing quality checks.

- Built STRA's dubbing platform for 20+ languages for government-funded drama localization and broadcast projects. Designed LLM prompts for editable glossaries, translation styles and subtitle alignment. Reduced lines overrunning original speech from 74% to 16% and overlaps from 17% to 9%. Since Mar 2025, delivered 4,250+ customer jobs and about 700 video hours.
- Built a real-time Korean-to-English subtitle proof of concept with streaming speech recognition and fine-tuned translation, tested on replayed broadcasts. Fine-tuned M2M100 improved BLEU from 19.1 to 33.8 on 50,128 held-out sentences. Passed all four contract KPIs. An independent lab certified BLEU. Mean caption delay was 2.4 s against a 10 s limit.
- Fine-tuned Gemma with LoRA and evaluated it on news translation tasks.
- Built subtitle pipelines for about 520 football videos (~360 hours), handling crowd noise, uncertain segments and player-name glossaries. In an initial two-video review, editors kept 61–67% of AI draft lines unchanged.
- Developed LyricSync and AI Cover for KpopPro (500K+ Google Play downloads). Synced 15,000 songs and created 28,000 covers. In the three months after launch, new users rose 42% and subscriptions grew 2.3x. Placed 3rd in Google Play's Changgoo program Top 10 (2024).
- Tech stack: Python, PyTorch, Gemma, M2M100, FastAPI, Redis

### Freelance LMS Developer – Moodle projects

*2021 – 2022, 2026*

- Customize Moodle LMS for universities, integrate attendance, courses and grades with university systems, and build grading plugins and learning portals.

### Graduate Researcher – VLI, Sejong University

*Sep 2021 – Aug 2023*

- Developed CLIP-based retrieval rewards and triplet-loss training for more distinctive video captions, reaching CIDEr 124.47 on MSVD and 61.48 on MSR-VTT.
- Contributed to a Korean patent application and researched graph neural networks for video captioning.

---

## SELECTED PROJECTS

### Lecture subtitling and dubbing

*Aug 2026 – Present*

- Built slide-OCR course glossaries to guide ASR and subtitle translation. Across 52 lectures, term accuracy rose from 70.6% to 87.3% with a flat error rate. The client college changed 3 of 585 terms.
- Subtitled 7 courses and dubbed 5 of them (~90 hours) with Qwen3-TTS. All 3,411 dubbed lines passed checks. Voice generation became about 2x faster (real-time factor 0.24 to 0.113) on one 24 GB GPU.
- Tech stack: PaddleOCR-VL, Gemma, faster-whisper, Qwen3-ASR, Qwen3-TTS, vLLM-Omni

### Medical terminology control

*Jun – Sep 2026*

- Research only, not deployed. NLLB improved term accuracy from 43.9% to 80.3% across 132 term occurrences.
- Tech stack: NLLB, PyTorch

### Lip-sync evaluation and delivery

*Sep 2026 – Present*

- Benchmarked open lip-sync models and delivered 5 lecture videos (~100 minutes), preserving the original frame count.
- Tech stack: LatentSync, SyncNet, ArcFace, GFPGAN, Python

### Audio source separation for broadcast captions

*2025*

- Integrated source separation, Whisper transcription and speech/music detection into a FastAPI captioning service. Checked caption timing across 20 drama episodes.
- Tech stack: Whisper, stable-ts, FastAPI, Python

### TTS Studio and speech generation evaluation

*2024 – 2026*

- Evaluated about 25 TTS engines and kept 9. Built a Gradio studio for non-engineers to compare voices and script fidelity.
- Tech stack: Gradio, Qwen3-TTS, Chatterbox, IndexTTS2

---

## SELECTED PUBLICATIONS

- **STRA-MT: Deterministic Terminology Control for Document-Level Machine Translation**. Vania Velda, Yigyu Hwang, Yongho Kim. *WMT 2026 Shared Task (accepted, poster)*
- **What Transfers and What Counts: Terminology Inflection in Multilingual NMT**. Vania Velda, Yongho Kim. *NLPIR 2026 (accepted, oral)*
- **Improving Distinctiveness in Video Captioning with Text-Video Similarity**. Vania Velda, Steve Andreas Immanuel, Willy Fitra Hendria, Cheol Jeong. *Image and Vision Computing, 2023*
- **Action Knowledge for Video Captioning with Graph Neural Networks**. Vania Velda (co-author). *Journal of King Saud University – Computer and Information Sciences, 2023*

---

## EDUCATION

### M.S. Intelligent Mechatronics Engineering – Sejong University

*2021 – 2023*

- Thesis: Methods of Improving Distinctiveness in Video Captioning
- Teaching assistant for machine learning and artificial intelligence courses

### B.S. Informatics (Computer Science) – Institut Teknologi Bandung

*2017 – 2021*

- Thesis: Touchless Fingerprint Recognition
- JDF Scholarship for academic excellence, awarded to up to 3 recipients per year

---

## AWARDS

- **3rd place** in Google Play's Changgoo program Top 10, 2024 (with STRA)

---

## SKILLS

**Programming:** Python, Java and Kotlin from earlier software projects

**Technologies:** PyTorch, Hugging Face, vLLM, CTranslate2 INT8, FastAPI, Docker, Redis, FAISS, Git, Claude Code

**Speech and NLP:** ASR, TTS, voice cloning, source separation, forced alignment, NMT fine-tuning

**LLMs:** RAG, prompt engineering, structured outputs, terminology control, post-editing, automated quality checks

**Languages:** Indonesian (native), English (fluent), Chinese (intermediate), Korean (basic understanding)
