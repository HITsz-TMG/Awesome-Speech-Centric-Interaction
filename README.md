# Speech-Centric Interaction

<div align="center">

**[Survey Paper](#citation) · [Roadmap](#roadmap) ·
[Taxonomy](#taxonomy) · [Datasets & Benchmarks](#datasets--benchmarks)**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions
Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](#contributing)

</div>

## Vision

**Towards Co-Perception, Co-Thinking, and Coordination.** We envision
conversational intelligence that supports real-time shared perception,
in-depth dialogue, and close collaboration between humans and AI
systems. Speech-centric interaction connects ongoing conversation, task
execution, and embodied action.

## About

This repository accompanies *Towards Co-Perception, Co-Thinking, and
Coordination: A Review of Speech-Centric Interaction in SLMs*. Its
primary purpose is to **collect and index research works and their
URLs**, organized under the survey taxonomy. The collection covers
papers, models, methods, components, frameworks, datasets, benchmarks,
and other relevant resources. We aim to include all works covered by the
survey and continuously add relevant new work.

- **Comprehensive collection:** entries are organized by the taxonomy
  rather than limited to representative examples.
- **Direct resource indexing:** paper, code, model, dataset, demo, and
  project URLs are listed whenever available.
- **Maintainable records:** missing or unverified information is marked
  `TBD` or `—`, never guessed.
- **Cross-listing:** a work may appear in multiple categories when it
  makes distinct contributions to those areas.

## Contents

- [Roadmap](#roadmap)
- [Taxonomy](#taxonomy)
  - [1. Speech Components](#1-speech-components)
  - [2. Half-Duplex SLMs](#2-half-duplex-slms)
  - [3. Full-Duplex SLMs](#3-full-duplex-slms)
  - [4. Agentic Speech Interaction](#4-agentic-speech-interaction)
- [Datasets & Benchmarks](#datasets--benchmarks)
  - [Conversational Control](#conversational-control)
  - [Spoken Response Generation](#spoken-response-generation)
  - [Agentic Interaction and Memory](#agentic-interaction-and-memory)
  - [Training Resources](#training-resources)
- [Related Surveys](#related-surveys)
- [Contributing](#contributing)
- [Citation](#citation)

## Roadmap

The roadmap traces the expanding scope of speech-centric interaction
across speech components, half-duplex SLMs, full-duplex SLMs, and
emerging agentic speech interaction.

<div align="center">
<!-- Upload Figure 1 to assets/figures/fig1_roadmap.png -->
<img src="assets/figures/fig1_roadmap.png" width="100%" alt="Roadmap of Speech Interaction"/>
</div>

## Taxonomy

The taxonomy connects the core research questions of speech-centric
interaction with the mechanisms and works developed to address them. For
half-duplex and full-duplex SLMs, methods are further organized by the
degree of interaction-mechanism internalization, from external
components to model-native capabilities.

<div align="center">
<!-- Upload Figure 2 to assets/figures/fig2_taxonomy.png -->
<img src="assets/figures/fig2_taxonomy.png" width="100%" alt="Taxonomy of Speech-Centric Interaction"/>
</div>

### Resource Legend

| Field     | Meaning                                              |
|-----------|------------------------------------------------------|
| **Paper** | Paper, preprint, proceedings, or technical report    |
| **Code**  | Official source-code repository                      |
| **Model** | Released model weights or checkpoint                 |
| **Data**  | Dataset or annotation release                        |
| **Demo**  | Official demo or project page                        |
| **TBD**   | Information not yet added or verified                |
| **—**     | No public resource identified in the source reviewed |

Work types may include `Model`, `System`, `Method`, `Component`,
`Framework`, `Dataset`, and `Benchmark`. Year refers to the first public
release where known.

### 1. Speech Components

<!-- Upload Figure 3 to assets/figures/fig3_speech_components.png -->

<div align="center"><img src="assets/figures/fig3_speech_components.png" width="100%" alt="Speech Components"/></div>

> Speech representations determine how acoustic signals enter and leave
> the model's representation space. The survey distinguishes discrete
> speech representations (speech tokenizers) from continuous speech
> representations (speech encoders and decoders). Representation type is
> orthogonal to the interaction paradigm: a discrete representation does
> not imply full-duplex interaction, and vice versa.

#### 1.1 Discrete Speech Representation

**Speech Tokenizer**

| **Name**                                            | **Year** | **Venue** | **Token Type**         | **Highlight**                                                                                                                             |
|-----------------------------------------------------|----------|-----------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| [GSLM](https://aclanthology.org/2021.tacl-1.79/)    | 2021     | TACL      | SSL k-means units      | Clusters self-supervised speech features into discrete units, models them autoregressively, and resynthesizes speech with a unit vocoder. |
| [pGSLM](https://arxiv.org/abs/2109.03264)           | 2022     | ACL       | Units + F0 + duration  | Adds separate F0 and unit-duration streams to HuBERT content units to recover prosody.                                                    |
| [AudioLM](https://arxiv.org/abs/2209.03143)         | 2023     | TASLP     | Semantic + acoustic    | Hierarchically models w2v-BERT semantic tokens and SoundStream acoustic tokens.                                                           |
| [EnCodec](https://arxiv.org/abs/2210.13438)         | 2023     | TMLR      | RVQ acoustic codec     | Encoder–RVQ–decoder codec that compresses waveforms into multi-codebook acoustic tokens.                                                  |
| [SpeechTokenizer](https://arxiv.org/abs/2308.16692) | 2024     | ICLR      | Semantic-distilled RVQ | Distills HuBERT semantics into the first RVQ layer while residual layers encode acoustic detail.                                          |
| [SPIRIT-LM](https://arxiv.org/abs/2402.05755)       | 2025     | TACL      | Units (+ pitch/style)  | Interleaves HuBERT units with text; the Expressive variant adds pitch and style tokens.                                                   |

#### Additional Works Covered by the Current Survey

| Work      | Year | Focus                                    | Paper / Resource                          |
|-----------|-----:|------------------------------------------|-------------------------------------------|
| CosyVoice | 2024 | Supervised semantic speech tokenization  | [arXiv](https://arxiv.org/abs/2407.05407) |
| DC-Spin   | 2025 | Speaker-invariant discrete speech tokens | TBD                                       |

#### 1.2 Continuous Speech Representation

#### Additional Works Covered by the Current Survey

| Work        | Year | Focus                                                | Paper / Resource                          |
|-------------|-----:|------------------------------------------------------|-------------------------------------------|
| AF-Whisper  | 2025 | Paralinguistic speech representation                 | TBD                                       |
| MELLE       | 2025 | Autoregressive mel-spectrogram generation            | TBD                                       |
| DiTAR       | 2025 | Autoregressive patch prediction with local diffusion | TBD                                       |
| CALM        | 2026 | Consistency-based speech generation                  | TBD                                       |
| Cont-SPT    | 2025 | Continuous speech tokenization                       | TBD                                       |
| VibeVoice   | 2026 | Long-form multi-speaker speech generation            | TBD                                       |
| wav2vec 2.0 | 2020 | Self-supervised speech representation                | [arXiv](https://arxiv.org/abs/2006.11477) |
| HuBERT      | 2021 | Masked prediction of clustered speech units          | [arXiv](https://arxiv.org/abs/2106.07447) |
| WavLM       | 2022 | Speech representation with denoising                 | [arXiv](https://arxiv.org/abs/2110.13900) |
| Whisper     | 2023 | Large-scale weakly supervised speech recognition     | [arXiv](https://arxiv.org/abs/2212.04356) |

**Speech Encoder / Speech Decoder**

| **Name**                                                     | **Year** | **Venue**    | **Component**     | **Representation**    | **Highlight**                                                                                        |
|--------------------------------------------------------------|----------|--------------|-------------------|-----------------------|------------------------------------------------------------------------------------------------------|
| [LauraGPT](https://arxiv.org/abs/2310.04673)                 | 2023     | arXiv        | Encoder           | Audio-encoder latent  | Continuous audio-encoder latents on the input side; discrete codec tokens on the output side.        |
| [tGSLM](https://aclanthology.org/2023.emnlp-main.182/)       | 2023     | EMNLP        | Encoder           | Word-sized embeddings | Encodes variable-length speech segments into continuous, roughly word-sized audio embeddings.        |
| [CosyVoice 2](https://arxiv.org/abs/2412.10117)              | 2024     | arXiv        | Decoder           | Flow-matching mel     | Chunk-aware flow matching enables incremental waveform synthesis; adopted by MinMo and LLaMA-Omni 2. |
| [Mini-Omni](https://arxiv.org/abs/2408.16725)                | 2024     | arXiv        | Encoder           | Whisper features      | Frozen Whisper features enter the LLM through an adapter; output uses SNAC tokens (hybrid design).   |
| [Spectron](https://arxiv.org/abs/2305.15255)                 | 2024     | ICLR         | Encoder + decoder | Spectrogram           | Uses unquantized spectrograms as both model input and prediction target.                             |
| [SLAM-Omni](https://aclanthology.org/2025.findings-acl.115/) | 2025     | ACL Findings | Encoder           | Whisper features      | Aligns Whisper encoder features to the LLM space through a linear projector.                         |

### 2. Half-Duplex SLMs

<!-- Upload Figure 4 to assets/figures/fig4_half_duplex.png -->

<div align="center"><img src="assets/figures/fig4_half_duplex.png" width="100%" alt="Half-Duplex SLMs"/></div>

Half-duplex SLMs organize conversation into alternating user and system
turns. The taxonomy distinguishes text-centric cascades, Thinker–Talker
systems, and native end-to-end models.

> Half-duplex systems organize perception and generation into
> alternating turns. Core model modalities define three categories:
> text-to-text in cascaded systems, speech-to-text in Thinker–Talker
> systems, and speech-to-speech representation modeling in native
> end-to-end systems. Incremental processing and streaming generation
> can operate within alternating turns without making a system
> full-duplex.

#### 2.1 Text-Centric Cascades

**Modular Systems and Language-Side Consolidation**

| **Name**                                                | **Year** | **Venue**  | **Type**     | **Interface**            | **Language Core** | **Execution**  | **Highlight**                                                                                  |
|---------------------------------------------------------|----------|------------|--------------|--------------------------|-------------------|----------------|------------------------------------------------------------------------------------------------|
| [GALAXY-II](https://doi.org/10.21437/ICSLP.1998-478)    | 1998     | ICSLP      | Architecture | Symbolic messages        | Modular           | Hub-controlled | Programmable hub that coordinates distributed speech and language servers.                     |
| [RavenClaw](https://doi.org/10.1016/j.csl.2008.10.001)  | 2009     | CSL        | Framework    | Symbolic representations | Modular           | Task-driven    | Separates domain-specific task logic from domain-independent conversational skills.            |
| [POMDP SDS](https://doi.org/10.1109/JPROC.2012.2225812) | 2013     | Proc. IEEE | Method       | ASR/NLU hypotheses       | Modular           | Belief-driven  | Belief-state reasoning for uncertainty-aware decisions under ASR/NLU errors.                   |
| [Wen et al.](https://aclanthology.org/E17-1042/)        | 2017     | EACL       | Model        | Text                     | Neural TOD        | –              | Text-in/text-out end-to-end neural task-oriented dialogue.                                     |
| [Sequicity](https://aclanthology.org/P18-1133/)         | 2018     | ACL        | Model        | Text                     | Seq2seq           | –              | Single seq2seq model with an explicit belief span.                                             |
| [SimpleTOD](https://arxiv.org/abs/2005.00796)           | 2020     | NeurIPS    | Model        | Text                     | Causal LM         | Autoregressive | Serializes belief state, dialogue act, and response for one causal LM.                         |
| [SOLOIST](https://aclanthology.org/2021.tacl-1.49/)     | 2021     | TACL       | Model        | Text                     | Pretrained LM     | Autoregressive | Pretrained autoregressive LM subsumes classical modules; transfer learning + machine teaching. |

#### Additional Works Covered by the Current Survey

| Work           | Year | Focus                                         | Paper / Resource                          |
|----------------|-----:|-----------------------------------------------|-------------------------------------------|
| LTS-VoiceAgent | 2026 | Semantically triggered response preparation   | [arXiv](https://arxiv.org/abs/2601.19952) |
| DDTSR          | 2026 | Discourse-aware dual-track streaming response | [arXiv](https://arxiv.org/abs/2602.23266) |

**Modern Cascades and Capability Integration**

| **Name**                                                            | **Year** | **Venue**  | **Type**  | **Interface**      | **Language Core** | **Execution**          | **Highlight**                                                                             |
|---------------------------------------------------------------------|----------|------------|-----------|--------------------|-------------------|------------------------|-------------------------------------------------------------------------------------------|
| [AudioGPT](https://arxiv.org/abs/2304.12995)                        | 2023     | AAAI       | Agent     | Text / tool calls  | ChatGPT           | Tool-orchestrated      | ChatGPT orchestrates ASR/TTS interfaces and external audio foundation models.             |
| [ESPnet-SDS](https://aclanthology.org/2025.naacl-demo.21/)          | 2025     | NAACL Demo | Toolkit   | Configurable       | Configurable      | Configurable           | Unified toolkit and evaluation framework comparing cascaded and end-to-end SDS.           |
| [Eva](https://www.ifaamas.org/Proceedings/aamas2025/pdfs/p3035.pdf) | 2025     | AAMAS      | Agent     | Text / tool calls  | LLM               | Agent-orchestrated     | ASR–LLM–TTS cascade augmented with telephony, retrieval, and task agents.                 |
| [FireRedChat](https://arxiv.org/abs/2509.06502)                     | 2025     | arXiv      | System    | Text               | LLM               | External controller    | FireRedASR → LLM → FireRedTTS; also has a semi-cascaded variant (see §2.3.1).             |
| [LiveKit Agents](https://docs.livekit.io/agents/)                   | 2026     | Docs       | Framework | Pipeline-dependent | Swappable         | Configurable streaming | Pipeline selection and provider interchangeability (STT–LLM–TTS, realtime, half-cascade). |
| [Pipecat](https://docs.pipecat.ai/)                                 | 2026     | Docs       | Framework | Frames             | Swappable         | Frame-streaming        | Frame-based streaming processor pipeline shared by STT, LLM, and TTS.                     |

**Incremental Processing and Latency Optimization**

| **Name**                                                           | **Year** | **Venue**            | **Type** | **Interface**               | **Language Core** | **Execution**          | **Highlight**                                                                                                     |
|--------------------------------------------------------------------|----------|----------------------|----------|-----------------------------|-------------------|------------------------|-------------------------------------------------------------------------------------------------------------------|
| [Schlangen & Skantze](https://aclanthology.org/2011.dnd-2.11/)     | 2011     | Dialogue & Discourse | Method   | Incremental units           | Agnostic          | Incremental            | Formalizes incremental exchange of revisable partial hypotheses between modules.                                  |
| [InproTK](https://aclanthology.org/W12-1814/)                      | 2012     | NAACL-HLT Workshop   | Toolkit  | Incremental units           | Modular           | Incremental            | Toolkit operationalizing reusable incremental modules.                                                            |
| [Skantze & Hjalmarsson](https://doi.org/10.1016/j.csl.2012.05.004) | 2013     | CSL                  | Method   | Incremental representations | Modular           | Incremental            | Coordinates interpretation, planning, realization, and self-monitoring as input unfolds.                          |
| [Telecom Agent](https://arxiv.org/abs/2508.04721)                  | 2025     | arXiv                | Agent    | Text                        | 4-bit LLM         | Concurrent             | Domain ASR/TTS, 4-bit quantized LLM, and RAG with concurrent execution.                                           |
| [DDTSR](https://arxiv.org/abs/2602.23266)                          | 2026     | arXiv                | Method   | Streaming text              | LLM               | Cross-stage overlap    | *Speak while thinking*: low-commitment discourse connectives + overlapped ASR/LLM/TTS (19–51% latency reduction). |
| [LTS-VoiceAgent](https://arxiv.org/abs/2601.19952)                 | 2026     | arXiv                | Agent    | Partial text                | LLM               | Semantically triggered | Dynamic Semantic Trigger decides *when to think* from partial input.                                              |

**Boundary Cases beyond Turn-Level Half-Duplex**

| **Name**                                          | **Year** | **Venue** | **Type** | **Interface**    | **Language Core** | **Execution**        | **Highlight**                                                                                              |
|---------------------------------------------------|----------|-----------|----------|------------------|-------------------|----------------------|------------------------------------------------------------------------------------------------------------|
| [X-Talk](https://arxiv.org/abs/2512.18706)        | 2025     | arXiv     | System   | Text events      | LLM agent         | Event-driven         | Modular streaming orchestration with auxiliary acoustic analysis; extends cascades toward duplex behavior. |
| [DuplexCascade](https://arxiv.org/abs/2603.09180) | 2026     | arXiv     | Method   | Text micro-turns | LLM               | VAD-free micro-turns | VAD-free ASR–LLM–TTS cascade where the LLM emits wait/respond/backchannel tokens over micro-turns.         |

#### 2.2 Thinker–Talker

| **Name**                                                                  | **Year** | **Venue** | **Organization**  | **Thinker (input / understanding)**                | **Interface (Talker conditions)**                           | **Talker (generation / streaming)**                           |
|---------------------------------------------------------------------------|----------|-----------|-------------------|----------------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------|
| [Freeze-Omni](https://arxiv.org/abs/2411.00774)                           | 2024     | ICML      | Tencent, NPU, NJU | Streaming encoder + adapter; frozen LLM            | Text tokens + hidden-state prefix KV                        | NAR prefill + AR tokens; streaming codec                      |
| [LLaMA-Omni](https://arxiv.org/abs/2409.06666)                            | 2024     | ICLR      | ICT/CAS, UCAS     | Whisper + adapter; speech instructions             | Response hidden states; no separate text input              | NAR/CTC units; chunked vocoding                               |
| [LLaMA-Omni 2](https://arxiv.org/abs/2505.02625)                          | 2025     | arXiv     | ICT/CAS, UCAS     | Whisper + adapter; multi-turn adaptation           | Text embeddings + response states; gated fusion             | AR read/write scheduling; causal flow matching                |
| [MinMo](https://arxiv.org/abs/2501.06282)                                 | 2025     | arXiv     | Alibaba           | SenseVoice + projector; speech, emotion, events    | Text embeddings + query/response states; projection         | AR tokens; fixed interleaving; chunked flow matching          |
| [Qwen2.5-Omni](https://arxiv.org/abs/2503.20215)                          | 2025     | arXiv     | Alibaba           | Audio/vision encoders; TMRoPE alignment            | Text embeddings + Thinker states; shared history            | Dual-track AR; sliding-window flow matching                   |
| [Qwen3-Omni](https://arxiv.org/abs/2509.17765)                            | 2025     | arXiv     | Alibaba           | AuT + vision encoder; temporal-ID alignment        | Historical/streaming text + multimodal states               | AR + residual-codebook MTP; causal ConvNet                    |
| [Step-Audio R1.1 (Mind-Paced Speaking)](https://arxiv.org/abs/2510.09592) | 2025     | arXiv     | StepFun           | Formulation Brain produces segmented reasoning     | Reasoning pace and context                                  | Articulation Brain streams speech                             |
| [Uni-MoE](https://arxiv.org/abs/2405.11273)                               | 2025     | TPAMI     | HITsz             | Audio/speech connectors; modality-specific experts | – (understanding-side example)                              | –                                                             |
| [Uni-MoE-2.0-Omni](https://arxiv.org/abs/2511.12609)                      | 2025     | arXiv     | HITsz             | Continuous audio features into language backbone   | Response text + voice-control prompts                       | Context-aware MoE-TTS; conditions on previous speech segments |
| [Qwen3.5-Omni](https://arxiv.org/abs/2604.15804)                          | 2026     | arXiv     | Alibaba           | AuT + vision encoder; explicit timestamps          | Historical/streaming text + multimodal states; voice prompt | ARIA interleaving; multi-codebook prediction; causal ConvNet  |

#### 2.3 Native End-to-End

#### Additional Works Covered by the Current Survey

| Work                    | Year | Focus                                                       | Paper / Resource |
|-------------------------|-----:|-------------------------------------------------------------|------------------|
| GPT-Realtime-2.1        | 2026 | Native speech interaction with reasoning and tool use       | TBD              |
| Qwen-Audio 3.1 Realtime | 2026 | Acoustic-semantic turn control and target-speaker filtering | TBD              |

**From Speech Language Modeling to Real-Time Speech-to-Speech
Interaction**

| **Name**                                           | **Year** | **Venue**      | **Organization** | **Speech Representation**       | **Highlight**                                                                                       |
|----------------------------------------------------|----------|----------------|------------------|---------------------------------|-----------------------------------------------------------------------------------------------------|
| [AudioPaLM](https://arxiv.org/abs/2306.12925)      | 2023     | arXiv          | Google           | Unified text/speech vocabulary  | Single decoder-only model over a joint text–speech token vocabulary.                                |
| [SpeechGPT](https://arxiv.org/abs/2305.11000)      | 2023     | EMNLP Findings | FDU              | HuBERT discrete units           | Extends a pretrained LLM with discrete speech units and cross-modal instruction tuning.             |
| [GLM-4-Voice](https://arxiv.org/abs/2412.02612)    | 2024     | arXiv          | THU, Zhipu.AI    | 12.5 Hz single codebook         | ASR-derived VQ tokenizer (175 bps) with a streaming decoder controlling emotion, rate, and dialect. |
| [IntrinsicVoice](https://arxiv.org/abs/2410.08035) | 2024     | arXiv          | FDU, Alibaba     | Grouped HuBERT units            | GroupFormer compresses speech to text-like length; sub-100 ms model-side latency.                   |
| [Mini-Omni](https://arxiv.org/abs/2408.16725)      | 2024     | arXiv          | Inspirai, THU    | Whisper in / SNAC out           | Text-instructed speech generation with parallel text–audio inference for low-latency turns.         |
| [SpeechGPT-Gen](https://arxiv.org/abs/2401.13527)  | 2024     | arXiv          | FDU              | SpeechTokenizer semantic tokens | LLM predicts semantic tokens; a flow-matching module adds perceptual detail.                        |
| [USDM](https://arxiv.org/abs/2402.05706)           | 2024     | NeurIPS        | SNU, NAVER       | Speech tokens                   | Unified speech–text pretraining preserving prosody carried by speech tokens.                        |

**Core Architectural Design Space**

| **Name**                                                     | **Year** | **Venue**    | **Organization**     | **Speech Representation**    | **Highlight**                                                                                           |
|--------------------------------------------------------------|----------|--------------|----------------------|------------------------------|---------------------------------------------------------------------------------------------------------|
| [Flow-Omni](https://arxiv.org/abs/2412.04917)                | 2024     | arXiv        | THU, Microsoft       | Continuous speech tokens     | Autoregressive LLM + flow matching over continuous-valued speech tokens.                                |
| [Baichuan-Audio](https://arxiv.org/abs/2502.17239)           | 2025     | arXiv        | Baichuan             | 12.5 Hz multi-codebook       | Multi-codebook tokens keep semantic and acoustic cues; interleaved audio–text generation.               |
| [Kimi-Audio](https://arxiv.org/abs/2504.18425)               | 2025     | arXiv        | Moonshot AI          | Continuous in / discrete out | Hybrid representation with chunk-wise flow-matching detokenizer; \>13M hours of pretraining audio.      |
| [SLAM-Omni](https://aclanthology.org/2025.findings-acl.115/) | 2024     | ACL Findings | SJTU, SII, Microsoft | Semantic tokens (grouped)    | Speaker identity moved to the vocoder; grouped semantic-token prediction and historical text prompting. |
| [VITA-Audio](https://arxiv.org/abs/2505.03739)               | 2025     | arXiv        | Tencent, NJU, XMU    | Audio tokens                 | Multiple Cross-modal Token Prediction emits several audio tokens per forward pass (3–5× speedup at 7B). |

**Recent Progress: Audio-Native Intelligence**

| **Name**                                                  | **Year** | **Venue** | **Organization** | **Speech Representation**     | **Highlight**                                                                                        |
|-----------------------------------------------------------|----------|-----------|------------------|-------------------------------|------------------------------------------------------------------------------------------------------|
| [Step-Audio 2](https://arxiv.org/abs/2507.16632)          | 2025     | arXiv     | StepFun          | Latent encoder + audio tokens | Audio-native reasoning with reasoning-oriented RL; paralinguistics shape both content and rendering. |
| [MOSS-Speech](https://openreview.net/forum?id=zjaV5zmlkl) | 2025     | ICLR      | SII, FDU, MOSI   | Direct speech pathway         | Modality-specific layer splitting and frozen pretraining reduce explicit text mediation.             |

**Industrial Deployment**

| **Name**                                                                                                                                       | **Year** | **Venue** | **Organization** | **Speech Representation** | **Highlight**                                                                                   |
|------------------------------------------------------------------------------------------------------------------------------------------------|----------|-----------|------------------|---------------------------|-------------------------------------------------------------------------------------------------|
| [EVI 3](https://www.hume.ai/blog/introducing-evi-3)                                                                                            | 2025     | Product   | Hume AI          | –                         | Jointly models linguistic content and vocal behavior for expressive control.                    |
| [Nova 2 Sonic](https://aws.amazon.com/blogs/aws/introducing-amazon-nova-2-sonic-next-generation-speech-to-speech-model-for-conversational-ai/) | 2025     | Product   | Amazon           | –                         | Streaming speech understanding and multilingual generation for assistants and customer service. |
| [Gemini 3.8 Live](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/)  | 2026     | Product   | Google           | –                         | Audio input, low-latency speech generation, multimodal context, and reasoning.                  |
| [GPT-Realtime-2.1](https://developers.openai.com/api/docs/models/gpt-realtime-2.1)                                                             | 2026     | Product   | OpenAI           | –                         | Native speech I/O with reasoning, instruction following, and tool integration.                  |
| [Qwen-Audio-3.1-Realtime-Plus](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-3-1-realtime-plus)                                 | 2026     | Product   | Alibaba          | –                         | Push-to-talk turn-based mode with function calling and search.                                  |

### 3. Full-Duplex SLMs

<!-- Upload Figure 5 to assets/figures/fig5_full_duplex.png -->

<div align="center"><img src="assets/figures/fig5_full_duplex.png" width="100%" alt="Conversational Control"/></div>

Full-duplex SLMs support concurrent listening and speaking.
**Conversational Control** concerns whether, when, and with whom a
system engages. The three paradigms below are organized by the degree to
which control responsibilities are internalized in the language-model
backbone.

> Full-duplex systems listen while speaking. The survey separates them
> by where the listen/speak decision is made: outside the core model
> (module-level external control), on the content model's hidden states
> (semi-embedded semantic assistance), or inside the generated sequence
> itself (native dynamic interaction).

#### 3.1 Module-Level External Control

**VAD / EoT / FSM / Dialogue Manager outside the Core LM**

| **Name**                                         | **Year** | **Venue** | **Organization** | **Control Module**                     | **Highlight**                                                                                          |
|--------------------------------------------------|----------|-----------|------------------|----------------------------------------|--------------------------------------------------------------------------------------------------------|
| [Easy Turn](https://arxiv.org/abs/2509.23938)    | 2025     | arXiv     | –                | Bimodal turn detector                  | Fuses acoustic and linguistic cues to classify complete / incomplete / backchannel / wait.             |
| [FireRedChat](https://arxiv.org/abs/2509.06502)  | 2025     | arXiv     | Xiaohongshu      | pVAD + semantic EoT + DM               | External controller schedules a replaceable cascaded or semi-cascaded generator.                       |
| [FlexDuo](https://arxiv.org/abs/2502.13472)      | 2025     | arXiv     | –                | Listen/Speak/Idle FSM                  | Pluggable three-state controller that filters irrelevant audio and drives any half-duplex model.       |
| [X-Talk](https://arxiv.org/abs/2512.18706)       | 2025     | arXiv     | –                | Event bus + VAD                        | Duplex behavior emerges from an event-driven bus coordinating modular components.                      |
| [FastTurn](https://arxiv.org/abs/2604.01897)     | 2026     | arXiv     | –                | Streaming CTC + acoustic turn detector | Uses partial CTC transcripts and acoustic cues to anticipate end-of-turn, hesitation, and backchannel. |
| [SoulX-Duplug](https://arxiv.org/abs/2603.14877) | 2026     | arXiv     | Soul AI          | Streaming state predictor              | Plug-and-play semantic VAD with joint ASR supervision for a frozen downstream LLM.                     |

#### 3.2 Semi-Embedded Semantic Assistance

**Auxiliary Timing Prediction on a Shared Content Backbone**

| **Name**                                        | **Year** | **Venue** | **Shared Representation**                               | **Timing Prediction**                          | **Training**                            | **Response Control**                         |
|-------------------------------------------------|----------|-----------|---------------------------------------------------------|------------------------------------------------|-----------------------------------------|----------------------------------------------|
| [Freeze-Omni](https://arxiv.org/abs/2411.00774) | 2025     | ICML      | Final-layer LLM state at chunk boundaries               | Three states: receive; interrupt; no interrupt | Frozen LLM; joint state and text losses | State-guided input handling and regeneration |
| [MinMo](https://arxiv.org/abs/2501.06282)       | 2025     | arXiv     | Content-LLM hidden states                               | Duplex predictor: respond or stop output       | Predictor-only duplex alignment         | Start reply or stop speech output            |
| [SpokenUS](https://arxiv.org/abs/2603.16783)    | 2026     | arXiv     | LLM states with task goal, profile, and history         | Listen; barge-in; turn-end                     | Joint text, speech, and turn objectives | Smoothed decisions trigger speech generation |
| [UAF](https://arxiv.org/abs/2604.19221)         | 2026     | arXiv     | Shared LLM states with speaker, audio, and text context | Separate VAD and turn heads                    | Multi-task objectives; LoRA tuning      | Separate state tracking from text generation |

**Behavior Control and Response Selection on Native Backbones**

| **Name**                                                     | **Year** | **Venue** | **Shared Representation**                              | **Timing Prediction**             | **Training**                          | **Response Control**                |
|--------------------------------------------------------------|----------|-----------|--------------------------------------------------------|-----------------------------------|---------------------------------------|-------------------------------------|
| [Controlling Backchannels](https://arxiv.org/abs/2609.29418) | 2026     | arXiv     | Hidden states of the base model (PersonaPlex, F-Actor) | Auxiliary assistant-BC onset head | Backchannel-onset supervision         | Threshold-triggered BC generation   |
| [RePlay](https://arxiv.org/abs/2609.31588)                   | 2026     | arXiv     | Retained PersonaPlex hidden states                     | Turn-timing and retrieval heads   | Turn-head and retrieval-head training | Select and play prerecorded replies |

**Related Speech-Decision Readout (not an online dialogue controller)**

| **Name**                                      | **Year** | **Venue** | **Shared Representation**               | **Timing Prediction**      | **Training**                                    | **Response Control**                     |
|-----------------------------------------------|----------|-----------|-----------------------------------------|----------------------------|-------------------------------------------------|------------------------------------------|
| [DuplexJev](https://arxiv.org/abs/2610.02638) | 2026     | arXiv     | Audio- and query-conditioned LLM states | Answer-option token scores | Frozen LLM; option supervision and distillation | Read option scores without full decoding |

#### 3.3 Native Dynamic Interaction

#### Additional Works Covered by the Current Survey

| Work                    | Year | Focus                                                 | Paper / Resource                                                |
|-------------------------|-----:|-------------------------------------------------------|-----------------------------------------------------------------|
| AdaptDuplex             | 2026 | Adaptive conversational-control update windows        | TBD                                                             |
| DuplexCascade           | 2026 | VAD-free cascaded full-duplex interaction             | [arXiv](https://arxiv.org/abs/2603.09180)                       |
| DuplexSLA               | 2026 | Synchronized speech, language, and action             | [arXiv](https://arxiv.org/abs/2605.20755)                       |
| BayLing-Duplex          | 2026 | Native autoregressive full-duplex dialogue            | [arXiv](https://arxiv.org/abs/2606.14528)                       |
| SyncLLM                 | 2024 | Concurrent speech-chunk prediction and replacement    | [ACL Anthology](https://aclanthology.org/2024.emnlp-main.1192/) |
| OmniFlatten             | 2025 | Flattened multimodal conversational sequence          | [ACL Anthology](https://aclanthology.org/2025.acl-long.709/)    |
| NTPP                    | 2025 | Pairwise causal prediction of parallel speech streams | [arXiv](https://arxiv.org/abs/2506.00975)                       |
| DuplexJev               | 2026 | Speech-decision readout without full decoding         | [arXiv](https://arxiv.org/abs/2610.02638)                       |
| F-Actor                 | 2026 | Prompt-conditioned conversational behavior            | [arXiv](https://arxiv.org/abs/2601.11329)                       |
| Interactivity Alignment | 2026 | Multi-objective interaction alignment                 | [arXiv](https://arxiv.org/abs/2606.11167)                       |
| MoshiRAG                | 2026 | Asynchronous knowledge retrieval during dialogue      | [arXiv](https://arxiv.org/abs/2604.12928)                       |

**Multi-Stream Parallel Modeling**

| **Name**                                                  | **Year** | **Venue** | **Sequence Layout**            | **Highlight**                                                                                                        |
|-----------------------------------------------------------|----------|-----------|--------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [dGSLM](https://aclanthology.org/2023.tacl-1.15/)         | 2023     | TACL      | Dual-tower, two unit streams   | Cross-attention dual-tower Transformer reproduces pauses and overlaps in offline dialogue continuation.              |
| [Moshi](https://arxiv.org/abs/2410.00037)                 | 2024     | arXiv     | Multi-stream, 80 ms frames     | User audio, assistant audio, and text on a shared grid; Temporal + Depth Transformer and Inner Monologue.            |
| [Fun-Audio-Chat-Duplex](https://arxiv.org/abs/2512.20156) | 2025     | arXiv     | Dual-resolution (5 Hz / 25 Hz) | Shared 5 Hz backbone with a 25 Hz speech refinement head; 99.94% turn-taking success on UltraEval-Audio duplex test. |
| [LSLM](https://arxiv.org/abs/2408.02622)                  | 2025     | AAAI      | Listening + speaking channels  | Fuses a streaming SSL listening channel into token-based speaking for real-time turn and interruption detection.     |
| [NTPP](https://arxiv.org/abs/2506.00975)                  | 2025     | ICML      | Dual-channel token pairs       | Jointly predicts token pairs of both channels to model overlap, backchannel, and pauses.                             |

**Flattened Sequences and Chunk-Based Alternation**

| **Name**                                                   | **Year** | **Venue** | **Sequence Layout**                          | **Highlight**                                                                                                 |
|------------------------------------------------------------|----------|-----------|----------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| [SyncLLM](https://aclanthology.org/2024.emnlp-main.1192/)  | 2024     | EMNLP     | Fixed-duration chunk alternation             | Estimates the not-yet-arrived user chunk to prepare the next reply, then replaces it with the observed input. |
| [OmniFlatten](https://aclanthology.org/2025.acl-long.709/) | 2025     | ACL       | Flattened user-speech / text / speech chunks | Progressive modality → half-duplex → full-duplex training of a standard GPT; silence tokens fill gaps.        |
| [MiniCPM-o 4.5](https://arxiv.org/abs/2604.27393)          | 2026     | arXiv     | Time-window interleaving (TAIL)              | Time-Aligned Interleaving adjusts text per chunk to playback progress so text does not run ahead of speech.   |

**Explicit State Tokens**

| **Name**                                               | **Year** | **Venue** | **Sequence Layout**                             | **Highlight**                                                                                                        |
|--------------------------------------------------------|----------|-----------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [SALMONN-omni](https://arxiv.org/abs/2505.17060)       | 2025     | NeurIPS   | Chunked continuous features + <shift>/<think>   | State tokens trigger listen–speak transitions; DPO separates interruptions from acknowledgments.                     |
| [BayLing-Duplex](https://arxiv.org/abs/2606.14528)     | 2026     | arXiv     | Flattened sequence with fine-grained end states | Separates text-end from speech-end; silence-token down-weighting raises 3 s turn-taking success from 60.3% to 88.9%. |
| [Covo-Audio-Chat-FD](https://arxiv.org/abs/2602.09823) | 2026     | arXiv     | THINK / SHIFT / BREAK tokens                    | Output stream continuously emits control tokens that start and stop speaking.                                        |

**Interaction Training and Behavior Control**

| **Name**                                                    | **Year** | **Venue**    | **Sequence Layout**            | **Highlight**                                                                                       |
|-------------------------------------------------------------|----------|--------------|--------------------------------|-----------------------------------------------------------------------------------------------------|
| [F-Actor](https://arxiv.org/abs/2601.11329)                 | 2026     | ACL Findings | Prompt-conditioned full-duplex | Instructions set who initiates and how many backchannels / assistant interruptions occur.           |
| [Interactivity Alignment](https://arxiv.org/abs/2606.11167) | 2026     | arXiv        | Moshi / PersonaPlex            | Multi-objective RL on real pause/turn/backchannel/barge-in segments with a response-quality reward. |
| [PersonaPlex](https://arxiv.org/abs/2602.06053)             | 2026     | ICASSP       | Moshi-style multi-stream       | Role descriptions and reference voices in the prompt control persona and voice.                     |

### 4. Agentic Speech Interaction

> Agentic interaction extends spoken dialogue to tool environments,
> other agents, robotic embodiment, and lifelong memory. Voice keeps a
> continuous, interruptible entry point for the user, while task
> correctness depends on task representation, shared state, and
> execution protocol.

#### 4.1 Interaction with Tool Environment

<!-- Upload the corresponding survey figure to assets/figures/fig6_tool_interaction.png -->

<div align="center"><img src="assets/figures/fig6_tool_interaction.png" width="100%" alt="Tool Interaction"/></div>

**Cascaded Tool Orchestration**

| **Name**                                           | **Year** | **Venue** | **Loop**                                          | **Highlight**                                                                            |
|----------------------------------------------------|----------|-----------|---------------------------------------------------|------------------------------------------------------------------------------------------|
| [AudioGPT](https://arxiv.org/abs/2304.12995)       | 2024     | AAAI      | Speech/text → ChatGPT → audio models              | ChatGPT plans and invokes audio foundation models through ASR/TTS interfaces.            |
| [AudioToolAgent](https://arxiv.org/abs/2510.02995) | 2025     | arXiv     | Central LLM → audio QA / ASR tools                | Central LLM selects tools, issues follow-up queries, and arbitrates conflicting outputs. |
| [AURA](https://arxiv.org/abs/2506.23049)           | 2025     | arXiv     | Speech → ReAct → calendar/contacts/email/web APIs | Speech-to-speech task agent handling compound multi-turn goals with external tools.      |

**Native Omni Tool Use**

| **Name**                                          | **Year** | **Venue** | **Loop**                                   | **Highlight**                                                                                      |
|---------------------------------------------------|----------|-----------|--------------------------------------------|----------------------------------------------------------------------------------------------------|
| [Gander](https://arxiv.org/abs/2609.08977)        | 2026     | arXiv     | Cerebellum ↔ Brain via tool calls          | Real-time interaction layer and task layer connected by tool calling and an orchestration runtime. |
| [Qwen3.5-Omni](https://arxiv.org/abs/2604.15804)  | 2026     | arXiv     | Omni Thinker → WebSearch / FunctionCall    | Native omni model with autonomous web search and complex function calling.                         |
| [SpeechAgent-R](https://arxiv.org/abs/2608.01881) | 2026     | arXiv     | Raw audio → acoustic skills/tools → answer | Multi-turn RL learns to coordinate tools whose intermediate results feed later audio reasoning.    |

#### Additional Works Covered by the Current Survey

| Work                 | Year | Focus                                                           | Paper / Resource                                |
|----------------------|-----:|-----------------------------------------------------------------|-------------------------------------------------|
| SIA                  | 2026 | Revision of speculative tool calls during streaming interaction | [arXiv](https://arxiv.org/abs/2605.13360)       |
| StepAudio 3 Realtime | 2026 | Spoken task updates and real-time interaction                   | TBD                                             |
| Qwen-Audio-Agent     | 2026 | Task cancellation and delegated speech-agent execution          | TBD                                             |
| DuplexAgent-RSI      | 2026 | Versioned task state and stale-result handling                  | [arXiv](https://arxiv.org/abs/2610.11299)       |
| PACE                 | 2026 | Playback-aware repair of interrupted dialogue context           | TBD                                             |
| VoxMind              | 2026 | Spoken reasoning and on-demand tool retrieval                   | TBD                                             |
| SpeechGym            | 2026 | Tool-use and spoken-response policy training                    | TBD                                             |
| Duopra               | 2026 | Full-duplex conversation and agency                             | [Project](https://cychen2003.github.io/duopra/) |

#### 4.2 Interaction with Agents

<!-- Upload the corresponding survey figure to assets/figures/fig7_agent_collaboration.png -->

<div align="center"><img src="assets/figures/fig7_agent_collaboration.png" width="100%" alt="Agent Collaboration"/></div>

**Frontend–Backend Layered Delegation**

| **Name**                                                                  | **Year** | **Venue** | **Collaboration Pattern**             | **Highlight**                                                                                                                  |
|---------------------------------------------------------------------------|----------|-----------|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| [Gander](https://arxiv.org/abs/2609.08977)                                | 2026     | arXiv     | Cerebellum / orchestrator / cerebrum  | Explicit task lifecycle (create, continue, fork, cancel, return); FDB-v3 Pass@1 0.400 end-to-end vs. 0.520 backend-only.       |
| [GPT-Live](https://openai.com/index/introducing-gpt-live/)                | 2026     | Product   | Full-duplex frontend → frontier model | Full-duplex voice frontend keeps the conversation while search and deep reasoning run behind an asynchronous boundary.         |
| [Interaction Models](https://thinkingmachines.ai/blog/interaction-models) | 2026     | Blog      | Real-time model → background model    | Real-time audio/video/text model asynchronously delegates long reasoning and tool tasks to a background model sharing context. |

**Peer-to-Peer and Manager–Specialist Collaboration**

| **Name**                                         | **Year** | **Venue** | **Collaboration Pattern**             | **Highlight**                                                                                                    |
|--------------------------------------------------|----------|-----------|---------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [OVON](https://arxiv.org/abs/2407.19438)         | 2024     | arXiv     | Universal NL API                      | Service discovery and a common API for voicebots, chatbots, and human agents.                                    |
| [SpeechAgents](https://arxiv.org/abs/2401.03945) | 2024     | arXiv     | Shared voice-message stream           | Role-specific agents read and write a shared voice stream, using speech as a native inter-agent medium.          |
| [Audio-Oscar](https://arxiv.org/abs/2606.07397)  | 2026     | arXiv     | Specialist pipeline                   | Role modeling, timeline planning, model selection, critique-and-repair, and mixing via structured intermediates. |
| [Orchestra-o1](https://arxiv.org/abs/2606.13707) | 2026     | arXiv     | Orchestrator + specialized sub-agents | Decomposes omnimodal (incl. audio) tasks and executes specialized sub-agents in parallel.                        |
| [STEAMROLLER](https://arxiv.org/abs/2601.10223)  | 2026     | AAAI      | Repair agents + master agent          | Parallel repair agents fix stuttered ASR transcripts; gains saturate after a few agents while latency grows.     |

#### Additional Works Covered by the Current Survey

| Work               | Year | Focus                                                    | Paper / Resource                                                        |
|--------------------|-----:|----------------------------------------------------------|-------------------------------------------------------------------------|
| SALMONN-duo        | 2026 | Frontend–backend spoken-agent delegation                 | TBD                                                                     |
| Interaction Models | 2026 | Real-time frontend and asynchronous background execution | [Technical Report](https://thinkingmachines.ai/blog/interaction-models) |
| Frontend–Backend   | 2026 | Delegated execution with a responsive speech frontend    | TBD                                                                     |

#### 4.3 Interaction with Robotic Embodiment

<!-- Upload the corresponding survey figure to assets/figures/fig8_robotic_embodiment.png -->

<div align="center"><img src="assets/figures/fig8_robotic_embodiment.png" width="100%" alt="Robotic Embodiment"/></div>

**Grounding Spoken Instructions**

| **Name**                                        | **Year** | **Venue**   | **Setting**      | **Highlight**                                                                                                 |
|-------------------------------------------------|----------|-------------|------------------|---------------------------------------------------------------------------------------------------------------|
| [MM-ASR](https://arxiv.org/abs/2302.14030)      | 2023     | Interspeech | ALFRED (sim)     | Visual context improves recognition of corrupted spoken instructions and downstream task completion.          |
| [ASR–LLM–VLM](https://arxiv.org/abs/2403.12273) | 2024     | arXiv       | Real robot       | Connects speech recognition with pretrained language and vision models to produce robot commands.             |
| [NMM-HRI](https://arxiv.org/abs/2501.00785)     | 2025     | IEEE RAM    | Real manipulator | Fuses transcribed speech, pointing posture, and RGB-D observations to resolve object and location references. |
| [VLAS](https://arxiv.org/abs/2502.13508)        | 2025     | ICLR        | Manipulation     | Action policy conditioned directly on speech and images; Voice RAG retrieves speaker-specific knowledge.      |

**Corrections during Execution**

| **Name**                                                 | **Year** | **Venue** | **Setting**         | **Highlight**                                                                                 |
|----------------------------------------------------------|----------|-----------|---------------------|-----------------------------------------------------------------------------------------------|
| [Interactive Language](https://arxiv.org/abs/2210.06407) | 2022     | arXiv     | Real tabletop robot | Successive spoken instructions condition a visuomotor policy in real time.                    |
| [YAY Robot](https://arxiv.org/abs/2403.12910)            | 2024     | arXiv     | Real robot          | Verbal stops and corrections override the high-level policy and are later used to improve it. |
| [ILU–MPC](https://arxiv.org/abs/2508.06095)              | 2025     | arXiv     | Manipulator         | Incremental understanding updates goals, constraints, and speed while the arm is moving.      |

**Clarifying Intent before Action**

| **Name**                                     | **Year** | **Venue** | **Setting** | **Highlight**                                                                                                    |
|----------------------------------------------|----------|-----------|-------------|------------------------------------------------------------------------------------------------------------------|
| [RoboOmni](https://arxiv.org/abs/2510.23763) | 2026     | ICLR      | Real robot  | Infers implicit intent from conversation, environmental sound, and vision, then confirms verbally before acting. |

**Full-Duplex Embodied Interaction**

| **Name**                                             | **Year** | **Venue** | **Setting**            | **Highlight**                                                                                             |
|------------------------------------------------------|----------|-----------|------------------------|-----------------------------------------------------------------------------------------------------------|
| [VITA-E](https://arxiv.org/abs/2510.21817)           | 2025     | arXiv     | Humanoid robot         | Active and standby models enable concurrent conversation, task switching, and emergency stop.             |
| [ELLSA](https://arxiv.org/abs/2510.16756)            | 2026     | ICLR      | Simulated manipulation | Streaming multimodal model that speaks while acting and supports action barge-in.                         |
| [MIRA](https://arxiv.org/abs/2609.24547)             | 2026     | arXiv     | Embodied companion     | Interruptible social behavior and co-speech motion; 466 ms median speech-onset-to-abort-dispatch latency. |
| [Pepper Framework](https://arxiv.org/abs/2603.21013) | 2026     | arXiv     | Pepper robot           | Mutes the microphone during speech (no echo cancellation) and uses touchscreen interruption instead.      |

#### Additional Works Covered by the Current Survey

| Work   | Year | Focus                                                         | Paper / Resource |
|--------|-----:|---------------------------------------------------------------|------------------|
| KnowNo | 2023 | Uncertainty-aware clarification before robot action           | TBD              |
| HEAR   | 2026 | Retention of transient acoustic evidence for embodied control | TBD              |

#### 4.4 Interaction with Self-Memory and Lifelong Context

<!-- Upload the corresponding survey figure to assets/figures/fig9_memory_interaction.png -->

<div align="center"><img src="assets/figures/fig9_memory_interaction.png" width="100%" alt="Memory Interaction"/></div>

#### Additional Works Covered by the Current Survey

| Work                                        | Year | Focus                                                      | Paper / Resource |
|---------------------------------------------|-----:|------------------------------------------------------------|------------------|
| VoiceTrace                                  | 2026 | Speaker-conditioned speech retrieval                       | TBD              |
| SpeakerMem-R1                               | 2026 | Speaker-labeled personal and group memory                  | TBD              |
| VoxPolyMem                                  | 2026 | Multi-party relationship and interaction memory            | TBD              |
| BELIEFMEM                                   | 2026 | Conversational belief revision                             | TBD              |
| APEX-MEM                                    | 2026 | Temporal memory graph and conflict resolution              | TBD              |
| TSHMem                                      | 2026 | Temporal constraints for memory retrieval                  | TBD              |
| Voice Memory for Agentic Speech Recognition | 2026 | Editable memory for speech-recognition correction          | TBD              |
| MemEval                                     | 2026 | Diagnosis of memory extraction, update, retrieval, and use | TBD              |
| UTILMEM                                     | 2026 | Evidence integration in downstream responses               | TBD              |

**Retention and Maintenance**

| **Name**                                                    | **Year** | **Venue**       | **Modality**   | **Highlight**                                                                                     |
|-------------------------------------------------------------|----------|-----------------|----------------|---------------------------------------------------------------------------------------------------|
| [MemoryBank](https://doi.org/10.1609/aaai.v38i17.29946)     | 2024     | AAAI            | Text           | Stores histories, event summaries, and profiles with time-based decay and recall reinforcement.   |
| [CarMem](https://aclanthology.org/2025.coling-industry.29/) | 2025     | COLING Industry | Voice (in-car) | Extracts preferences into predefined categories and maintains redundant or contradictory entries. |

**Consolidation and Organization**

| **Name**                                           | **Year** | **Venue** | **Modality** | **Highlight**                                                                       |
|----------------------------------------------------|----------|-----------|--------------|-------------------------------------------------------------------------------------|
| [A-MEM](https://arxiv.org/abs/2502.12110)          | 2025     | NeurIPS   | Text         | Structured notes linked to earlier ones; new information can update existing notes. |
| [RMM](https://aclanthology.org/2025.acl-long.413/) | 2025     | ACL       | Text         | Multi-granularity summaries with retrieval refined by answer-attributed evidence.   |

**Real-Time Retrieval and Proactive Use**

| **Name**                                                        | **Year** | **Venue** | **Modality**      | **Highlight**                                                                                            |
|-----------------------------------------------------------------|----------|-----------|-------------------|----------------------------------------------------------------------------------------------------------|
| [Memoro](https://arxiv.org/abs/2403.02135)                      | 2024     | CHI       | Voice (wearable)  | Wearable audio memory assistant with Query and Queryless modes for minimally disruptive recall.          |
| [EgoMem](https://arxiv.org/abs/2509.11914)                      | 2025     | arXiv     | Audio-visual      | User identification and retrieval run alongside dialogue with an asynchronous memory-management process. |
| [MemoryAids](https://doi.org/10.1109/ICASSP55912.2026.11462192) | 2026     | ICASSP    | Voice (live)      | Monitors live conversation to decide when to recall or record, presenting brief visual prompts.          |
| [VoiceMem](https://arxiv.org/abs/2608.26005)                    | 2026     | arXiv     | Voice (streaming) | Retrieves facts and persona from partial transcripts before the reply is due (134 ms retrieval latency). |

**Evaluation of Memory Use**

| **Name**                                                         | **Year** | **Venue**    | **Modality** | **Highlight**                                                                                            |
|------------------------------------------------------------------|----------|--------------|--------------|----------------------------------------------------------------------------------------------------------|
| [ContextDialog](https://aclanthology.org/2025.findings-acl.470/) | 2025     | ACL Findings | Voice        | Tests recall and use of earlier spoken turns; models struggle even with retrieval augmentation.          |
| [LongMemEval](https://arxiv.org/abs/2410.10813)                  | 2025     | ICLR         | Text         | Extraction, multi-session and temporal reasoning, knowledge updates, and abstention over long histories. |

## Datasets & Benchmarks

<div align="center"><img src="assets/figures/fig10_task.png" width="100%" alt="Speech Tasks"/></div>


### Spoken Response Generation

**Training Sets**

| **Name**                                                          | **Year** | **Venue**      | **Task**              | **Scale**          | **Modality** | **Annotation**                               |
|-------------------------------------------------------------------|----------|----------------|-----------------------|--------------------|--------------|----------------------------------------------|
| [SpeechInstruct](https://arxiv.org/abs/2305.11000)                | 2023     | EMNLP Findings | Instruction following | 37,969 QA          | Speech, text | Instruction transcripts; reference responses |
| [VoiceAssistant-400K](https://arxiv.org/abs/2408.16725)           | 2024     | arXiv          | Assistant QA          | 400K QA            | Speech, text | Question transcripts; reference responses    |
| [InstructS2S-200K](https://arxiv.org/abs/2409.06666)              | 2025     | ICLR           | Instruction following | 200K QA            | Speech, text | Instruction transcripts; reference responses |
| [InstructS2S-200K (multi-turn)](https://arxiv.org/abs/2505.02625) | 2025     | arXiv          | Multi-turn dialogue   | 200K conversations | Speech, text | Turn transcripts; reference responses        |

**Training and Evaluation Sets**

| **Name**                                                 | **Year** | **Venue** | **Task**                 | **Scale**  | **Modality** | **Annotation**                                    |
|----------------------------------------------------------|----------|-----------|--------------------------|------------|--------------|---------------------------------------------------|
| [SpokenWOZ](https://arxiv.org/abs/2305.13040)            | 2023     | NeurIPS   | DST; response generation | 249 h      | Speech, text | Transcripts; dialogue states; dialogue acts       |
| [SD-Eval](https://arxiv.org/abs/2406.13340)              | 2024     | NeurIPS   | Context-aware responding | 1,061.48 h | Audio, text  | Response text; emotion, accent, age, scene labels |
| [StyleTalk](https://aclanthology.org/2024.acl-long.358/) | 2024     | ACL       | Style-aware responding   | 2,967 QA   | Speech, text | Response text; emotion, speed, volume labels      |

**Evaluation Sets**

| **Name**                                                | **Year** | **Venue** | **Task**                                 | **Scale** | **Modality** | **Annotation**                  |
|---------------------------------------------------------|----------|-----------|------------------------------------------|-----------|--------------|---------------------------------|
| [ADU-Bench](https://arxiv.org/abs/2412.05167)           | 2024     | arXiv     | Ambiguity resolution                     | 1,390 QA  | Speech, text | Reference responses             |
| [VoiceBench](https://arxiv.org/abs/2410.17196)          | 2024     | arXiv     | QA; instructions; safety                 | 5,783 QA  | Speech, text | Answers; constraints            |
| [OpenAudioBench](https://arxiv.org/abs/2502.17239)      | 2025     | arXiv     | Spoken QA; reasoning                     | 2,701 QA  | Speech, text | Reference answers               |
| [TELEVAL](https://arxiv.org/abs/2507.18061)             | 2025     | arXiv     | Spoken QA; conversation                  | 44,772 QA | Audio, text  | Answers; emotion and age labels |
| [URO-Bench](https://arxiv.org/abs/2502.17810)           | 2025     | arXiv     | Multi-turn dialogue                      | 510 QA    | Speech, text | Reference responses             |
| [VocalBench](https://arxiv.org/abs/2505.15727)          | 2025     | arXiv     | Multi-turn dialogue                      | 400 QA    | Speech, text | Reference responses             |
| [VoiceAssistant-Eval](https://arxiv.org/abs/2509.22651) | 2025     | arXiv     | Dialogue; roleplay; instructions; safety | 6,905 QA  | Speech, text | Reference responses             |

### Conversational Control

| **Name**                                                               | **Year** | **Venue** | **Behavior**                                     | **Scenario**                   |
|------------------------------------------------------------------------|----------|-----------|--------------------------------------------------|--------------------------------|
| [UltraEval-Audio (duplex)](https://github.com/OpenBMB/UltraEval-Audio) | 2025     | GitHub    | Turn-taking success; spoken QA                   | Duplex test suite              |
| [Full-Duplex-Bench-v2](https://arxiv.org/abs/2510.07838)               | 2026     | ACL       | Turn-taking; correction; entity tracking; safety | Multi-turn, automated examiner |

### Agentic Interaction and Memory

| **Name**                                                         | **Year** | **Venue**    | **Behavior**                                 | **Scenario**                    |
|------------------------------------------------------------------|----------|--------------|----------------------------------------------|---------------------------------|
| [ContextDialog](https://aclanthology.org/2025.findings-acl.470/) | 2025     | ACL Findings | Spoken context recall                        | Multi-turn voice interaction    |
| [LongMemEval](https://arxiv.org/abs/2410.10813)                  | 2025     | ICLR         | Long-term memory                             | Multi-session text histories    |
| [Full-Duplex-Bench-v3](https://arxiv.org/abs/2604.04847)         | 2026     | arXiv        | Multi-step tool use; turn-taking; disfluency | Real human audio, 4 API domains |

#### Conversational Control: Additional Benchmarks

| Work                   | Year | Focus                                                      | Paper                                     | Code / Data                                                   |
|------------------------|-----:|------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------|
| DuplexAct-Bench        | 2026 | Proactive interaction; joint timing and content evaluation | TBD                                       | TBD                                                           |
| LPS-TC                 | 2026 | Chunk-level interaction-action labels                      | TBD                                       | TBD                                                           |
| SID-Bench              | 2026 | Semantic interruption detection                            | [arXiv](https://arxiv.org/abs/2603.24144) | [GitHub](https://github.com/xkx-hub/SID-bench)                |
| ECHO                   | 2026 | Yield / Keep decisions under overlap                       | TBD                                       | TBD                                                           |
| Full-Duplex-Bench v1.5 | 2025 | Overlap handling                                           | [arXiv](https://arxiv.org/abs/2507.23159) | [GitHub](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| HumDial                | 2026 | Turn-taking, rejection, and interruption behavior          | [arXiv](https://arxiv.org/abs/2604.21406) | [GitHub](https://github.com/ASLP-lab/HumDial-FDBench)         |
| Full-Duplex-Bench v2   | 2025 | Multi-turn interaction and task outcomes                   | [arXiv](https://arxiv.org/abs/2510.07838) | [GitHub](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| MTR-DuplexBench        | 2025 | Multi-round full-duplex dialogue                           | [arXiv](https://arxiv.org/abs/2511.10262) | [GitHub](https://github.com/ZhangHe0918/MTR-DuplexBench)      |
| TurnBench              | 2026 | Turn-taking dynamics and causal detection                  | [arXiv](https://arxiv.org/abs/2608.25218) | [GitHub](https://github.com/SesameAILabs/turnbench)           |
| Talking Turns          | 2025 | Turn-taking dynamics in live interaction                   | [arXiv](https://arxiv.org/abs/2503.01174) | TBD                                                           |
| Duplex-MPE             | 2026 | Multi-party addressing and participation                   | TBD                                       | TBD                                                           |
| MSI-Bench              | 2026 | Multi-speaker interference and premature responses         | TBD                                       | TBD                                                           |
| TPI-Bench              | 2026 | Third-party speech handling                                | TBD                                       | TBD                                                           |
| ModeratorLM            | 2026 | Role-conditioned turn allocation                           | TBD                                       | TBD                                                           |

#### Spoken Response Generation: Additional Benchmarks

| Work                 | Year | Focus                                                  | Paper                                                            | Code / Data                                                   |
|----------------------|-----:|--------------------------------------------------------|------------------------------------------------------------------|---------------------------------------------------------------|
| SLURP                | 2020 | Spoken intent and slot understanding                   | TBD                                                              | TBD                                                           |
| SpokenWOZ            | 2023 | Spoken task-oriented dialogue                          | [arXiv](https://arxiv.org/abs/2305.13040)                        | TBD                                                           |
| VoiceBench           | 2024 | Spoken QA, instruction following, and safety           | [arXiv](https://arxiv.org/abs/2410.17196)                        | TBD                                                           |
| WildSpeech-Bench     | 2025 | Open-ended spoken response evaluation                  | TBD                                                              | TBD                                                           |
| Full-Duplex-Bench v3 | 2026 | Disfluency and tool-use evaluation                     | [arXiv](https://arxiv.org/abs/2604.04847)                        | [GitHub](https://github.com/DanielLin94144/Full-Duplex-Bench) |
| OpenAudioBench       | 2025 | Spoken QA and reasoning                                | TBD                                                              | TBD                                                           |
| τ-Voice              | 2026 | Real-world voice-agent tasks and proactive behavior    | [arXiv](https://arxiv.org/abs/2603.13686)                        | TBD                                                           |
| MTalk-Bench          | 2025 | Multi-turn spoken response quality                     | TBD                                                              | TBD                                                           |
| VocalBench           | 2025 | Vocal conversational abilities                         | [arXiv](https://arxiv.org/abs/2505.15727)                        | TBD                                                           |
| Speechworthy         | 2024 | Listening-based speech preference                      | TBD                                                              | TBD                                                           |
| ADU-Bench            | 2024 | Spoken ambiguity understanding                         | [arXiv](https://arxiv.org/abs/2412.05167)                        | TBD                                                           |
| C3                   | 2025 | Conversational ambiguity and clarification             | TBD                                                              | TBD                                                           |
| SYAUDIO              | 2026 | Sycophancy under misleading spoken feedback            | TBD                                                              | TBD                                                           |
| ContextDialog        | 2025 | Spoken conversational-context recall                   | [ACL Anthology](https://aclanthology.org/2025.findings-acl.470/) | TBD                                                           |
| VoxMem               | 2026 | Multi-session spoken memory                            | [arXiv](https://arxiv.org/abs/2609.32607)                        | TBD                                                           |
| SD-Eval              | 2024 | Emotion, accent, age, and acoustic-scene understanding | TBD                                                              | TBD                                                           |
| HumDial-EIBench      | 2026 | Emotion tracking and empathetic generation             | TBD                                                              | TBD                                                           |
| EchoMind             | 2026 | Vocal attributes and socio-affective perception        | TBD                                                              | TBD                                                           |
| StressTest           | 2026 | Pragmatic prosody and stress interpretation            | TBD                                                              | TBD                                                           |
| SpeechRole-Eval      | 2025 | Role fidelity and expressive speech                    | TBD                                                              | TBD                                                           |
| VoiceAssistant-Eval  | 2025 | Spoken assistant quality and role consistency          | [arXiv](https://arxiv.org/abs/2509.22651)                        | TBD                                                           |
| VStyle               | 2025 | Voice-style instruction following                      | TBD                                                              | TBD                                                           |
| InteractionBench     | 2026 | Real-time voice interaction quality                    | TBD                                                              | TBD                                                           |
| S2S-Arena            | 2026 | Pairwise speech-to-speech evaluation                   | TBD                                                              | TBD                                                           |
| ParaS2SBench         | 2026 | Paralinguistic speech generation                       | TBD                                                              | TBD                                                           |

#### Agentic Voice-Agent Benchmarks Covered by the Current Survey

| Benchmark                                  | Year | Scope                                                | Paper / Resource                          |
|--------------------------------------------|-----:|------------------------------------------------------|-------------------------------------------|
| Cekura                                     | 2026 | Simulated phone-call voice-agent evaluation          | TBD                                       |
| Joi-Bench-Task                             | 2026 | Tool execution and spoken result delivery            | TBD                                       |
| DuplexLedger                               | 2026 | Transactional memory in full-duplex agents           | [arXiv](https://arxiv.org/abs/2610.27581) |
| APEX-Voice                                 | 2026 | Professional workflow completion                     | TBD                                       |
| MIVAS Bench                                | 2026 | Multi-agent voice-agent simulation                   | TBD                                       |
| DuplexSpeechBench-IFEval                   | 2026 | Instruction following in full-duplex agents          | [arXiv](https://arxiv.org/abs/2609.03423) |
| DuplexSpeechBench-Document Grounding       | 2026 | Document grounding and hallucination                 | TBD                                       |
| Artificial Analysis Speech Agent Arena     | 2026 | Live conversational preference and task success      | TBD                                       |
| DuplexWorld                                | 2026 | Application-world task execution                     | TBD                                       |
| VAmoS Bench                                | 2026 | Stateful customer-support calls                      | [arXiv](https://arxiv.org/abs/2607.27453) |
| Artificial Analysis Speech-to-Speech Index | 2026 | Speech reasoning and agentic performance             | TBD                                       |
| IHBench                                    | 2026 | Post-interruption recovery in workflows              | TBD                                       |
| EVA-Bench                                  | 2026 | Multi-turn audio task accuracy                       | TBD                                       |
| Audio2Tool                                 | 2026 | Spoken tool calling across device domains            | TBD                                       |
| VoiceAgentBench                            | 2025 | Multilingual spoken tool calls and workflows         | TBD                                       |
| MMedFD                                     | 2025 | Real-world Chinese clinical dialogue                 | TBD                                       |
| HealthBench                                | 2025 | Health-related language-model performance and safety | TBD                                       |

### Training Resources

| Resource                 | Year | Scope                                | Paper / Dataset                                              | Notes                                            |
|--------------------------|-----:|--------------------------------------|--------------------------------------------------------------|--------------------------------------------------|
| TurnBench training audio | 2026 | Dyadic turn-taking                   | [TurnBench](https://turnbench.sesame.com/)                   | 104 hours; access and license conditions apply   |
| WildTurn                 | 2026 | Action-annotated stereo conversation | TBD                                                          | Approx. 2,981 hours, as reported in the survey   |
| TPI-Train                | 2026 | Third-party interruption             | TBD                                                          | Approx. 88K instances                            |
| When2Speak               | 2026 | Multi-party SPEAK / SILENT decisions | TBD                                                          | 173K training and 217K total text-only decisions |
| RolePlayConv             | 2026 | Role-conditioned participation       | TBD                                                          | Large-scale synthetic speech; exact scale TBD    |
| StyleTalk                | 2024 | Style-conditioned spoken QA          | [ACL Anthology](https://aclanthology.org/2024.acl-long.358/) | 2,967 examples                                   |
| StressTest               | 2026 | Stress and prosody understanding     | TBD                                                          | Approx. 17K stress pairs                         |
| Speechworthy             | 2024 | Listening preference                 | TBD                                                          | Approx. 20K preference pairs                     |

## Related Surveys

| **Name**                                                            | **Year** | **Venue**             |
|---------------------------------------------------------------------|----------|-----------------------|
| [Spoken Dialogue Technology](https://doi.org/10.1145/505282.505285) | 2002     | ACM Computing Surveys |
| [LLM Survey](https://arxiv.org/abs/2303.18223)                      | 2023     | arXiv                 |
| [WavChat](https://arxiv.org/abs/2411.13577)                         | 2024     | arXiv                 |
| [LALM Evaluation Survey](https://arxiv.org/abs/2505.15957)          | 2025     | arXiv                 |
| [SpeechLM Survey](https://aclanthology.org/2025.acl-long.682/)      | 2025     | ACL                   |

Please keep each entry under the subsection that matches the survey, and
describe the work in one factual sentence (no promotional wording).

 <!--
&#10;
## Contributing
&#10;The repository is intended to be a broad, maintained index rather than a short list of representative papers. Contributions that add missing works, correct links, or update resource availability are welcome.
&#10;### Entry Format
&#10;| Field | Description |
|---|---|
| Title | Official paper or project title |
| Year | First public release year; use `TBD` if unknown |
| Type | Model, System, Method, Component, Framework, Dataset, or Benchmark |
| Taxonomy | Most specific category; multiple categories are allowed when justified |
| Paper | DOI, ACL Anthology, arXiv, proceedings, or official report |
| Code | Official source-code repository |
| Model | Released checkpoint or model card |
| Data | Official dataset card or download |
| Demo | Official demo or project page |
| Notes | One concise factual description |
&#10;### Maintenance Rules
&#10;1. Add all relevant works, not only representative papers.
2. Prefer direct official URLs for papers, code, models, datasets, demos, and project pages.
3. Do not guess missing metadata or links. Use `TBD` for unknown information and `—` when no resource is available.
4. A work may appear in multiple categories when it makes distinct contributions; keep its title and links consistent.
5. Keep descriptions factual and concise.
6. Update existing entries instead of creating duplicates.
&#10;### Figure Assets
&#10;Upload the survey figures to `assets/figures/` with these exact filenames:
&#10;| Figure | Filename |
|---|---|
| Figure 1 — Roadmap | `fig1_roadmap.png` |
| Figure 2 — Taxonomy | `fig2_taxonomy.png` |
| Figure 3 — Speech Components | `fig3_speech_components.png` |
| Figure 4 — Half-Duplex SLMs | `fig4_half_duplex.png` |
| Figure 5 — Conversational Control | `fig5_full_duplex.png` |
| Figure 6 — Tool Interaction | `fig6_tool_interaction.png` |
| Figure 7 — Agent Collaboration | `fig7_agent_collaboration.png` |
| Figure 8 — Robotic Embodiment | `fig8_robotic_embodiment.png` |
| Figure 9 — Memory Interaction | `fig9_memory_interaction.png` |
&#10;## Citation
&#10;If you find this repository useful, please cite the accompanying survey.
&#10;```bibtex
@article{speechcentricinteraction2026,
  title   = {Towards Co-Perception, Co-Thinking, and Coordination: A Review of Speech-Centric Interaction in SLMs},
  author  = {TBD},
  journal = {TBD},
  year    = {2026},
  url     = {TBD}
}
```
&#10;<div align="center">
&#10;**A comprehensive index of research on speech-centric interaction.**
&#10;</div>
&#10;
&#10;
## Star History
&#10;[![Star History](https://api.star-history.com/svg?repos=HITsz-TMG/Awesome-Audio-Interaction&type=Date)](https://www.star-history.com/#HITsz-TMG/Awesome-Audio-Interaction&Date)
&#10;
&#10;



Please keep each entry under the subsection that matches the survey, and describe the work in one factual sentence (no promotional wording).

 <!--
## Citation

If you find this work useful for your research, please cite our survey:

```bibtex
@article{audiointeraction2026survey,
  title   = {Audio Interaction Survey},  % TODO: final title
  author  = {TODO},
  journal = {arXiv preprint arXiv:XXXX.XXXXX},
  year    = {2026}
}
```

 --> 
 
## Star History

[![Star History](https://api.star-history.com/svg?repos=HITsz-TMG/Awesome-Speech-Centric-Interaction&type=Date)](https://www.star-history.com/#HITsz-TMG/Awesome-Speech-Centric-Interaction&Date)
