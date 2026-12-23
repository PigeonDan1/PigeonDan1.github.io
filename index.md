---
layout: page
title: ""
permalink: /
lang: en
---

<div style="text-align: right; margin-bottom: 20px;">
  <strong>English</strong> | <a href="/zh/">中文</a>
</div>

## News 🎉

<div style="margin-bottom:1rem;padding:0.7rem 1rem;background:linear-gradient(90deg,#fff3bf 0%,#e7f5ff 100%);border-radius:10px;border-left:4px solid #fab005;font-size:0.88rem;">
  🌟 <strong>Story begins at 2024/5/20</strong> — The first self-recommendation letter I wrote to <a href="https://x-lance.sjtu.edu.cn/~kaiyu/" target="_blank">Prof. Kai Yu</a>
</div>

<div class="news-section">
  <div class="news-carousel-wrapper">
    <button class="news-nav news-nav-prev" onclick="document.getElementById('newsCarousel').scrollBy({left:-300,behavior:'smooth'})" aria-label="Previous">&#10094;</button>
    <div class="news-carousel" id="newsCarousel">
      <div class="news-card">
        <div class="news-card-date">🏆 Dec 2026</div>
        <div class="news-card-title">Released <a href="https://huggingface.co/AISpeech/aispeech-ASR-pro-1212-hf" target="_blank" rel="noopener"><strong>aispeech-ASR-pro-1212-hf</strong></a> — <strong>#1 open-source system</strong> on the <a href="https://huggingface.co/spaces/hf-audio/open_asr_leaderboard" target="_blank" rel="noopener">Open ASR Leaderboard</a>!</div>
        <ul class="news-card-list">
          <li>Achieved 4.07% average WER across seven public splits, with 0.89% / 1.81% WER on LibriSpeech test-clean / test-other.</li>
          <li>Integrates SURE-Tagger, READ, and TIMUSE for targeted data selection, acoustic grounding, and robust speech restoration.</li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🚀 Dec 2026</div>
        <div class="news-card-title"><a href="https://github.com/studio-dots-ai/dots.scribe" target="_blank" rel="noopener"><strong>dots.scribe</strong></a> is now fully launched! <em>(Project Co-leader)</em></div>
        <ul class="news-card-list">
          <li>Multi-speaker ASR and diarization with 91.9% sustained overlap recall and 5.43% DER on CHiME-8 NOTSOFAR-1.</li>
          <li>Explore the <a href="https://studio-dots-ai.github.io/dots.scribe/" target="_blank" rel="noopener">interactive demo</a>.</li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🎉 Dec 2026</div>
        <div class="news-card-title">Paper accepted to <strong>ICLR 2027</strong>!</div>
        <p class="news-card-story">SURE-Tagger turns speech into semi-structured, attribute-level representations, making it easier to diagnose model weaknesses and select targeted training data.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2610.32198" target="_blank" rel="noopener">SURE-Tagger: Structured Speech Representations for Compositional Evaluation and Targeted Data Selection</a></li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🎉 Dec 2026</div>
        <div class="news-card-title">Paper accepted to <strong>AAAI 2027</strong>!</div>
        <p class="news-card-story">This work generates adapters in context, allowing large audio language models to recombine learned capabilities and generalize to unseen compositional tasks.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2610.34413" target="_blank" rel="noopener">In-Context Adapter Generation for Compositional Generalization in Large Audio Language Models</a></li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🎉 Sep 2026</div>
        <div class="news-card-title">Seven papers accepted to <a href="https://www.ncmmsc.org.cn/" target="_blank" rel="noopener"><strong>NCMMSC 2026</strong></a>: four oral and three poster!</div>
        <p class="news-card-story">These works span reproducible evaluation, multilingual speech alignment, multi-speaker modeling, targeted data sampling, and spatial audio, connecting the pipeline from data and training to evaluation.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2609.39030" target="_blank" rel="noopener">SURE-EVAL</a> — <em>Oral</em></li>
          <li><a href="https://arxiv.org/abs/2611.00692" target="_blank" rel="noopener">Multilingual TASU</a> — <em>Oral · Spotlight (only 6 papers)</em></li>
          <li>MoE EEND — <em>Oral</em></li>
          <li>PA-TSE — <em>Oral · Spotlight (only 6 papers)</em></li>
          <li>SCORE — <em>Poster</em></li>
          <li>DiS-TSE — <em>Poster</em></li>
          <li><a href="https://arxiv.org/abs/2610.36538" target="_blank" rel="noopener">Agentic Data Sample</a> — <em>Poster</em></li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🎉 Sep 2026</div>
        <div class="news-card-title">Two papers accepted to <strong>EMNLP 2026</strong></div>
        <p class="news-card-story">G-STAR tracks speakers globally for end-to-end speaker-attributed transcription. TC-BiMamba uses trans-chunk bidirectional modeling to unify streaming and non-streaming ASR.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2603.10468" target="_blank" rel="noopener">G-STAR</a></li>
          <li><a href="https://arxiv.org/abs/2602.11546" target="_blank" rel="noopener">TC-BiMamba</a></li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🚀 Jul 2026</div>
        <div class="news-card-title">Open-sourced <a href="https://github.com/QwenAudio/qwen-audio-agent" target="_blank"><strong>Qwen-Audio-Agent</strong></a></div>
        <p class="news-card-story">A modular framework for building audio agents that connect audio understanding models with tools and multi-step workflows. I contributed architecture optimization and expanded backend model support.</p>
      </div>
      <div class="news-card">
        <div class="news-card-date">🥳 May 2026</div>
        <div class="news-card-title">Four oral papers accepted to <strong>Interspeech 2026</strong>!</div>
        <p class="news-card-story">TASU2 improves controllable speech–language alignment and low-resource adaptation, while SURE makes speech-understanding experiments unified and reproducible. RAS provides a reliability-oriented ASR metric, and VISA strengthens audio reasoning with visual information for agentic tasks.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2604.08384" target="_blank" rel="noopener">TASU2</a> — <em>Oral</em></li>
          <li><a href="https://arxiv.org/abs/2605.30899" target="_blank" rel="noopener">SURE</a> — <em>Oral</em></li>
          <li><a href="https://arxiv.org/abs/2604.24278" target="_blank" rel="noopener">RAS</a> — <em>Oral</em></li>
          <li><a href="https://arxiv.org/abs/2606.07264" target="_blank" rel="noopener">VISA (Agent Track)</a> — <em>Oral</em></li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">📖 Nov 2025</div>
        <div class="news-card-title">Survey published in <strong>IEEE JSTSP</strong></div>
        <p class="news-card-story">A systematic overview of speech LLM architectures, training strategies, tasks, and evaluation, highlighting open challenges for speech understanding.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2410.18908" target="_blank" rel="noopener">A Survey on Speech Large Language Models for Understanding</a></li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🎊 Oct 2025</div>
        <div class="news-card-title">Three papers accepted to <strong>ICASSP 2026</strong>!</div>
        <p class="news-card-story">TASU aligns speech and language using text-only training, while MOSA uses mixtures of lightweight adapters for multilingual ASR. ISA-Bench measures how sensitively large audio language models respond to different instructions.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2511.03310" target="_blank" rel="noopener">TASU</a> — <em>Oral</em></li>
          <li><a href="https://arxiv.org/abs/2508.18998" target="_blank" rel="noopener">MOSA</a> — <em>Poster</em></li>
          <li><a href="https://arxiv.org/abs/2510.23558" target="_blank" rel="noopener">ISA-Bench</a> — <em>Oral</em></li>
        </ul>
      </div>
      <div class="news-card">
        <div class="news-card-date">🔥 Aug 2025</div>
        <div class="news-card-title">Two papers accepted to <strong>ASRU 2025</strong>!</div>
        <p class="news-card-story">The first work adapts speech LLMs to low-resource domains through text-only fine-tuning. The second reduces ASR correction hallucinations with a three-stage LLM framework built around verification.</p>
        <ul class="news-card-list">
          <li><a href="https://arxiv.org/abs/2506.05671" target="_blank" rel="noopener">Low-Resource Domain Adaptation</a></li>
          <li><a href="https://arxiv.org/abs/2505.24347" target="_blank" rel="noopener">Fewer Hallucinations, More Verification</a></li>
        </ul>
      </div>
    </div>
    <button class="news-nav news-nav-next" onclick="document.getElementById('newsCarousel').scrollBy({left:300,behavior:'smooth'})" aria-label="Next">&#10095;</button>
  </div>
</div>

<div class="section-spacer"></div>

I am now a second-year Zhiyuan Honor Ph.D. Student at **Shanghai Jiao Tong University (SJTU)**, **[X-LANCE Lab](https://x-lance.sjtu.edu.cn/)**, advised by **[Prof. Kai Yu](https://x-lance.sjtu.edu.cn/~kaiyu/)** (and co-advised by **[Prof. Shinji Watanabe](https://sw005320.github.io/)**), closely collaborating with **[Prof. Shuai Wang](https://shuaiwang-nju.github.io/)**.

<div class="section-spacer"></div>

## Research Interests

My research spans reproducible evaluation, speech-language alignment, speech recognition, language and audio agents, and spatial audio.

{% include research-interests.html %}

<div class="section-spacer"></div>

## Research Experience

<div class="research-grid">
  <div class="research-card">
    <div class="research-card-title">🎙️ Speech LLMs for Speech Understanding</div>
    <p class="research-card-desc"><strong>AISpeech</strong>, Suzhou, Jiangsu<br>I work on ASR and multimodal alignment methods that connect speech representations with language model reasoning and instruction following.</p>
  </div>
  <div class="research-card">
    <div class="research-card-title">🗣️ SA-ASR with Speech LLMs</div>
    <p class="research-card-desc"><strong>Shenzhen Research Institute of Big Data</strong>, Remote<br>I explore Speech LLM-based frameworks for <strong>speaker-attributed transcription</strong>, aiming to improve <strong>speaker consistency</strong> and <strong>controllability</strong> in multi-speaker scenarios.</p>
  </div>
  <div class="research-card">
    <div class="research-card-title">👥 Speaker Discrimination on Omni/SLM</div>
    <p class="research-card-desc"><strong>Hi Lab, Xiaohongshu</strong>, Shanghai<br>I study <strong>explicit speaker discrimination</strong> and <strong>implicit speaker selection</strong> strategies for multi-speaker understanding, with an eye toward robust speaker identity modeling under real-world conditions.</p>
  </div>
</div>

<div class="section-spacer"></div>

## Open Source Projects

{% include open-source-projects.html %}

<div class="section-spacer"></div>

## Publications (Selected)

> * indicates equal contribution. <a href="/publications/">See the full list →</a>

{% include selected-publications.html %}

<div class="section-spacer"></div>

## Contact Information

I am so happy to chat and collaborate on the topics above and you can contact me by:

- **Email:** [jing.peng@sjtu.edu.cn](mailto:jing.peng@sjtu.edu.cn)
- **GitHub:** [https://github.com/PigeonDan1](https://github.com/PigeonDan1)
- **Google Scholar:** [https://scholar.google.com/citations?user=Uo0mj0AAAAAJ&hl=en](https://scholar.google.com/citations?user=Uo0mj0AAAAAJ&hl=en)
- **Semantic Scholar:** [https://www.semanticscholar.org/author/Jing-Peng/2327961941](https://www.semanticscholar.org/author/Jing-Peng/2327961941)
- **LinkedIn:** [https://www.linkedin.com/in/jing-peng-7ab8682a4/](https://www.linkedin.com/in/jing-peng-7ab8682a4/)
