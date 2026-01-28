# vLLM Presentation - Project Plan

## Overview
A React-based presentation about vLLM with AI-generated audio narration on each slide, served via Tailscale.

---

## Phase 1: Research

### 1.1 Core Research Topics
- [ ] **What is vLLM?** - High-throughput LLM serving engine
- [ ] **Key Features** - PagedAttention, continuous batching, tensor parallelism
- [ ] **Performance** - Benchmarks vs other serving solutions (TGI, Triton, etc.)
- [ ] **Architecture** - How PagedAttention works, memory management
- [ ] **Supported Models** - Which LLMs work with vLLM
- [ ] **Use Cases** - When to use vLLM vs alternatives

### 1.2 Practical Research
- [ ] **Installation** - pip install, Docker, from source
- [ ] **Basic Usage** - Offline inference, API server
- [ ] **Configuration** - GPU memory, tensor parallelism, quantization
- [ ] **OpenAI-compatible API** - Drop-in replacement setup
- [ ] **Production deployment** - Best practices, scaling

### 1.3 Research Sources
1. **Official Docs**: https://docs.vllm.ai/
2. **GitHub**: https://github.com/vllm-project/vllm
3. **Papers**: "Efficient Memory Management for Large Language Model Serving with PagedAttention"
4. **Benchmarks**: Official performance comparisons
5. **Blog Posts**: Real-world deployment experiences

---

## Phase 2: Presentation Structure

### Slide Outline (10-12 slides)

1. **Title Slide**
   - "vLLM: High-Throughput LLM Serving"
   - Brief tagline

2. **The Problem**
   - LLM inference is slow and memory-hungry
   - Traditional serving wastes GPU memory
   - Need for efficient batching

3. **What is vLLM?**
   - Open-source LLM serving library
   - Created by UC Berkeley
   - Key stats: 24x throughput vs HuggingFace

4. **PagedAttention Explained**
   - The core innovation
   - How it manages KV cache like virtual memory
   - Visual diagram

5. **Key Features**
   - Continuous batching
   - Tensor parallelism
   - Streaming outputs
   - OpenAI-compatible API

6. **Supported Models**
   - Llama, Mistral, Qwen, etc.
   - Quantization support (AWQ, GPTQ)
   - Vision-language models

7. **Performance Benchmarks**
   - Throughput comparisons
   - Latency metrics
   - Memory efficiency

8. **Getting Started - Installation**
   - pip install
   - Docker setup
   - Requirements (CUDA, GPU)

9. **Basic Usage - Code Examples**
   - Offline inference
   - Starting the API server
   - Making requests

10. **Production Deployment**
    - Configuration options
    - Scaling strategies
    - Monitoring

11. **When to Use vLLM**
    - Ideal use cases
    - Alternatives comparison
    - Decision framework

12. **Resources & Next Steps**
    - Documentation links
    - Community
    - Getting help

---

## Phase 3: Technical Implementation

### 3.1 React App Structure
```
vllm-presentation/
├── app/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Presentation.jsx    # Main presentation controller
│   │   │   ├── Slide.jsx           # Individual slide component
│   │   │   ├── AudioPlayer.jsx     # Audio playback for narration
│   │   │   ├── Navigation.jsx      # Prev/Next controls
│   │   │   └── ProgressBar.jsx     # Slide progress indicator
│   │   ├── slides/
│   │   │   ├── index.js            # Slide content & metadata
│   │   │   └── SlideContent.jsx    # Slide-specific components
│   │   ├── audio/                  # Generated audio files
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   │   └── audio/                  # Audio files served statically
│   ├── package.json
│   └── vite.config.js
├── scripts/
│   └── generate-audio.sh           # Script to generate all narration
├── research/                        # Research notes
└── PLAN.md
```

### 3.2 Key Features
- **Keyboard Navigation**: Arrow keys, spacebar
- **Auto-play Mode**: Advance slides with audio
- **Audio Controls**: Play/pause, volume, progress
- **Responsive Design**: Works on different screens
- **Progress Indicator**: Visual slide progress

### 3.3 Audio Generation
- Use ElevenLabs TTS (already configured)
- Generate one audio file per slide
- Script content for natural narration
- ~30-60 seconds per slide

---

## Phase 4: Audio Narration Scripts

Each slide needs a narration script:
- Conversational but informative
- 30-60 seconds when spoken
- Explains what's on screen
- Adds context beyond bullet points

---

## Phase 5: Deployment

### 5.1 Local Development
```bash
cd ~/clawd/projects/vllm-presentation/app
npm install
npm run dev
```

### 5.2 Serve via Tailscale
- Dev server binds to 0.0.0.0
- Access via Tailscale IP: http://100.116.72.70:5174
- Or build for production and serve with nginx

---

## Timeline

| Phase | Task | Est. Time |
|-------|------|-----------|
| 1 | Research vLLM | 1-2 hours |
| 2 | Write slide content | 1 hour |
| 3 | Build React app | 2-3 hours |
| 4 | Write & generate audio | 1-2 hours |
| 5 | Polish & deploy | 30 min |

**Total: ~6-8 hours**

---

## Next Steps

1. ✅ Create this plan
2. ⬜ Research vLLM (web search + docs)
3. ⬜ Write detailed slide content
4. ⬜ Set up React project
5. ⬜ Build presentation components
6. ⬜ Write narration scripts
7. ⬜ Generate audio files
8. ⬜ Integrate audio into app
9. ⬜ Test and polish
10. ⬜ Deploy via Tailscale

---

## Questions for Davi

1. **Audience level?** - Beginner, intermediate, or technical deep-dive?
2. **Presentation length?** - 10-15 min or longer?
3. **Any specific vLLM features to focus on?**
4. **Preferred visual style?** - Minimal, colorful, dark theme?

