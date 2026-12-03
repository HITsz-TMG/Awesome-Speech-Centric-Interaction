# Speech-Centric Interaction


<div align="center">
  
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Contributions
Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)](#contributing)

</div>

<div align="center">

**[:house_with_garden: Project Page](https://github.com/HITsz-TMG/Awesome-Speech-Centric-Interaction)** | **[:memo: Paper (soon)](#)** | **[:black_nib: Citation](#citation)**

</div>

<div align="center">
This repository accompanies our survey of <b>Speech-Centric Interaction</b>.
</div>

<div align="center">
If you like project useful, please consider giving us a star ⭐. We welcome recommendations for uncovered work via issues or pull requests.
</div>


## Our Vision

**Towards Co-Perception, Co-Thinking, and Coordination.** We envision conversational intelligence that supports real-time shared perception, in-depth dialogue, and close collaboration between humans and AI systems. Speech-centric interaction connects ongoing conversation, task execution, and embodied action.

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

The roadmap traces the expanding scope of speech-centric interaction across speech components, half-duplex SLMs, full-duplex SLMs, and emerging agentic speech interaction.

<div align="center">
<!-- Upload Figure 1 to assets/figures/fig1_roadmap.png -->
<img src="assets/figures/fig1_roadmap.png" width="100%" alt="Roadmap of Speech Interaction"/>
</div>

## Taxonomy

The taxonomy connects the core research questions of speech-centric interaction with the mechanisms and works developed to address them. For half-duplex and full-duplex SLMs, methods are further organized by the degree of interaction-mechanism internalization, from external components to model-native capabilities.

<div align="center">
<!-- Upload Figure 2 to assets/figures/fig2_taxonomy.png -->
<img src="assets/figures/fig2_taxonomy.png" width="100%" alt="Taxonomy of Speech-Centric Interaction"/>
</div>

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

| **Name**                                            | **Year** | **Venue** | **Token Type**         | **Highlight**                                                                                                                             | Resources |
|-----------------------------------------------------|----------|-----------|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|-----------|
| [GSLM](https://aclanthology.org/2021.tacl-1.79/)    | 2021     | TACL      | SSL k-means units      | Clusters self-supervised speech features into discrete units, models them autoregressively, and resynthesizes speech with a unit vocoder. | [Paper](https://aclanthology.org/2021.tacl-1.79/) · [Project](https://speechbot.github.io/) |
| [pGSLM](https://arxiv.org/abs/2109.03264)           | 2022     | ACL       | Units + F0 + duration  | Adds separate F0 and unit-duration streams to HuBERT content units to recover prosody.                                                    | [Paper](https://arxiv.org/abs/2109.03264) · [Code](https://github.com/pytorch/fairseq/tree/main/examples/textless_nlp/pgslm) · [Project](https://speechbot.github.io/pgslm/) |
| [AudioLM](https://arxiv.org/abs/2209.03143)         | 2023     | TASLP     | Semantic + acoustic    | Hierarchically models w2v-BERT semantic tokens and SoundStream acoustic tokens.                                                           | [Paper](https://arxiv.org/abs/2209.03143) · [Demo](https://google-research.github.io/seanet/audiolm/examples/) |
| [EnCodec](https://arxiv.org/abs/2210.13438)         | 2023     | TMLR      | RVQ acoustic codec     | Encoder–RVQ–decoder codec that compresses waveforms into multi-codebook acoustic tokens.                                                  | [Paper](https://arxiv.org/abs/2210.13438) · [Code](https://github.com/facebookresearch/encodec) · [Model](https://huggingface.co/facebook/encodec_24khz) |
| [SpeechTokenizer](https://arxiv.org/abs/2308.16692) | 2024     | ICLR      | Semantic-distilled RVQ | Distills HuBERT semantics into the first RVQ layer while residual layers encode acoustic detail.                                          | [Paper](https://arxiv.org/abs/2308.16692) · [Code](https://github.com/ZhangXInFD/SpeechTokenizer/) · [Model](https://huggingface.co/OpenMOSS-Team/SpeechTokenizer) · [Project](https://0nutation.github.io/SpeechTokenizer.github.io/) |
| [SPIRIT-LM](https://arxiv.org/abs/2402.05755)       | 2025     | TACL      | Units (+ pitch/style)  | Interleaves HuBERT units with text; the Expressive variant adds pitch and style tokens.                                                   | [Paper](https://arxiv.org/abs/2402.05755) · [Code](https://github.com/facebookresearch/spiritlm) · [Model](https://github.com/facebookresearch/spiritlm/blob/main/checkpoints/README.md) |

#### Additional Works Covered by the Current Survey

| Work      | Year | Focus                                    | Resources |
|-----------|-----:|------------------------------------------|-------------------------------------------|
| CosyVoice | 2024 | Supervised semantic speech tokenization  | [Paper](https://arxiv.org/abs/2407.05407) · [Code](https://github.com/QwenAudio/CosyVoice) · [Model](https://huggingface.co/FunAudioLLM/CosyVoice-300M-Instruct) |
| DC-Spin   | 2025 | Speaker-invariant discrete speech tokens | [Paper](https://www.isca-archive.org/interspeech_2025/chang25_interspeech.html) |

#### 1.2 Continuous Speech Representation

#### Additional Works Covered by the Current Survey

| Work        | Year | Focus                                                | Resources |
|-------------|-----:|------------------------------------------------------|-------------------------------------------|
| AF-Whisper  | 2025 | Paralinguistic speech representation                 | [Paper (Audio Flamingo 3)](https://arxiv.org/abs/2507.08128) · [Code (Audio Flamingo 3)](https://github.com/NVIDIA/audio-flamingo) · [Project (Audio Flamingo 3)](https://research.nvidia.com/labs/adlr/AF3/) |
| MELLE       | 2025 | Autoregressive mel-spectrogram generation            | [Paper](https://aclanthology.org/2025.acl-long.65/) · [Demo](https://melle-demo.github.io/) |
| DiTAR       | 2025 | Autoregressive patch prediction with local diffusion | [Paper](https://proceedings.mlr.press/v267/jia25a.html) · [Demo](https://spicyresearch.github.io/ditar/) |
| CALM        | 2026 | Consistency-based speech generation                  | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/dd51dbce305433cd60910dc5b0147be4-Abstract-Conference.html) · [Code (Pocket TTS)](https://github.com/kyutai-labs/pocket-tts) · [Demo](https://iclr-continuous-audio-language-models.github.io/) |
| Cont-SPT    | 2025 | Continuous speech tokenization                       | [Paper](https://aclanthology.org/2025.findings-naacl.184/) · [Code](https://github.com/Yixing-Li/Continuous-Speech-Tokenizer) |
| VibeVoice   | 2026 | Long-form multi-speaker speech generation            | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a473664dcd474b42147dd35a76311631-Abstract-Conference.html) · [Code](https://github.com/microsoft/VibeVoice) · [Model](https://huggingface.co/microsoft/VibeVoice-1.5B) |
| wav2vec 2.0 | 2020 | Self-supervised speech representation                | [Paper](https://arxiv.org/abs/2006.11477) · [Code](https://github.com/facebookresearch/fairseq/blob/main/examples/wav2vec/README.md) · [Model](https://huggingface.co/facebook/wav2vec2-base) |
| HuBERT      | 2021 | Masked prediction of clustered speech units          | [Paper](https://arxiv.org/abs/2106.07447) · [Code](https://github.com/pytorch/fairseq/tree/master/examples/hubert) |
| WavLM       | 2022 | Speech representation with denoising                 | [Paper](https://arxiv.org/abs/2110.13900) · [Code](https://github.com/microsoft/unilm/blob/master/wavlm/README.md) · [Model](https://huggingface.co/microsoft/wavlm-large) |
| Whisper     | 2023 | Large-scale weakly supervised speech recognition     | [Paper](https://arxiv.org/abs/2212.04356) · [Code](https://github.com/openai/whisper) · [Model](https://huggingface.co/openai/whisper-base) |

**Speech Encoder / Speech Decoder**

| **Name**                                                     | **Year** | **Venue**    | **Component**     | **Representation**    | **Highlight**                                                                                        | Resources |
|--------------------------------------------------------------|----------|--------------|-------------------|-----------------------|------------------------------------------------------------------------------------------------------|-----------|
| [LauraGPT](https://arxiv.org/abs/2310.04673)                 | 2023     | arXiv        | Encoder           | Audio-encoder latent  | Continuous audio-encoder latents on the input side; discrete codec tokens on the output side.        | [Paper](https://arxiv.org/abs/2310.04673) · [Project](https://lauragpt.github.io/) |
| [tGSLM](https://aclanthology.org/2023.emnlp-main.182/)       | 2023     | EMNLP        | Encoder           | Word-sized embeddings | Encodes variable-length speech segments into continuous, roughly word-sized audio embeddings.        | [Paper](https://aclanthology.org/2023.emnlp-main.182/) · [Demo](https://anonymous3193.github.io/tGSLM-examples/) |
| [CosyVoice 2](https://arxiv.org/abs/2412.10117)              | 2024     | arXiv        | Decoder           | Flow-matching mel     | Chunk-aware flow matching enables incremental waveform synthesis; adopted by MinMo and LLaMA-Omni 2. | [Paper](https://arxiv.org/abs/2412.10117) · [Code](https://github.com/QwenAudio/CosyVoice) · [Model](https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B) · [Project](https://qwenaudio.github.io/cosyvoice2/) |
| [Mini-Omni](https://arxiv.org/abs/2408.16725)                | 2024     | arXiv        | Encoder           | Whisper features      | Frozen Whisper features enter the LLM through an adapter; output uses SNAC tokens (hybrid design).   | [Paper](https://arxiv.org/abs/2408.16725) · [Code](https://github.com/gpt-omni/mini-omni) · [Model](https://huggingface.co/gpt-omni/mini-omni) · [Data](https://huggingface.co/datasets/gpt-omni/VoiceAssistant-400K) |
| [Spectron](https://arxiv.org/abs/2305.15255)                 | 2024     | ICLR         | Encoder + decoder | Spectrogram           | Uses unquantized spectrograms as both model input and prediction target.                             | [Paper](https://arxiv.org/abs/2305.15255) · [Data](https://github.com/google-research-datasets/LLAMA1-Test-Set) · [Demo](https://michelleramanovich.github.io/spectron/spectron) |
| [SLAM-Omni](https://aclanthology.org/2025.findings-acl.115/) | 2025     | ACL Findings | Encoder           | Whisper features      | Aligns Whisper encoder features to the LLM space through a linear projector.                         | [Paper](https://aclanthology.org/2025.findings-acl.115/) · [Code (SLAM-LLM)](https://github.com/X-LANCE/SLAM-LLM/blob/main/examples/s2s/README.md) · [Data](https://huggingface.co/datasets/worstchan/VoiceAssistant-400K-SLAM-Omni) · [Project](https://slam-omni.github.io/) |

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

| **Name**                                                | **Year** | **Venue**  | **Type**     | **Interface**            | **Language Core** | **Execution**  | **Highlight**                                                                                  | Resources |
|---------------------------------------------------------|----------|------------|--------------|--------------------------|-------------------|----------------|------------------------------------------------------------------------------------------------|-----------|
| [GALAXY-II](https://doi.org/10.21437/ICSLP.1998-478)    | 1998     | ICSLP      | Architecture | Symbolic messages        | Modular           | Hub-controlled | Programmable hub that coordinates distributed speech and language servers.                     | [Paper](https://doi.org/10.21437/ICSLP.1998-478) · [Project](https://sls.csail.mit.edu/technologies/galaxy.shtml) |
| [RavenClaw](https://doi.org/10.1016/j.csl.2008.10.001)  | 2009     | CSL        | Framework    | Symbolic representations | Modular           | Task-driven    | Separates domain-specific task logic from domain-independent conversational skills.            | [Paper](https://doi.org/10.1016/j.csl.2008.10.001) · [Project](https://www.cs.cmu.edu/~dbohus/ravenclaw-olympus/index-dan.html) |
| [POMDP SDS](https://doi.org/10.1109/JPROC.2012.2225812) | 2013     | Proc. IEEE | Method       | ASR/NLU hypotheses       | Modular           | Belief-driven  | Belief-state reasoning for uncertainty-aware decisions under ASR/NLU errors.                   | [Paper](https://doi.org/10.1109/JPROC.2012.2225812) |
| [Wen et al.](https://aclanthology.org/E17-1042/)        | 2017     | EACL       | Model        | Text                     | Neural TOD        | –              | Text-in/text-out end-to-end neural task-oriented dialogue.                                     | [Paper](https://aclanthology.org/E17-1042/) · [Code](https://github.com/shawnwun/NNDIAL) |
| [Sequicity](https://aclanthology.org/P18-1133/)         | 2018     | ACL        | Model        | Text                     | Seq2seq           | –              | Single seq2seq model with an explicit belief span.                                             | [Paper](https://aclanthology.org/P18-1133/)  |
| [SimpleTOD](https://arxiv.org/abs/2005.00796)           | 2020     | NeurIPS    | Model        | Text                     | Causal LM         | Autoregressive | Serializes belief state, dialogue act, and response for one causal LM.                         | [Paper](https://arxiv.org/abs/2005.00796) · [Code](https://github.com/salesforce/simpletod) |
| [SOLOIST](https://aclanthology.org/2021.tacl-1.49/)     | 2021     | TACL       | Model        | Text                     | Pretrained LM     | Autoregressive | Pretrained autoregressive LM subsumes classical modules; transfer learning + machine teaching. | [Paper](https://aclanthology.org/2021.tacl-1.49/) · [Code](https://github.com/pengbaolin/soloist) |

#### Additional Works Covered by the Current Survey

| Work           | Year | Focus                                         | Resources |
|----------------|-----:|-----------------------------------------------|-------------------------------------------|
| LTS-VoiceAgent | 2026 | Semantically triggered response preparation   | [Paper](https://arxiv.org/abs/2601.19952) |
| DDTSR          | 2026 | Discourse-aware dual-track streaming response | [Paper](https://arxiv.org/abs/2602.23266)|

**Modern Cascades and Capability Integration**

| **Name**                                                            | **Year** | **Venue**  | **Type**  | **Interface**      | **Language Core** | **Execution**          | **Highlight**                                                                             | Resources |
|---------------------------------------------------------------------|----------|------------|-----------|--------------------|-------------------|------------------------|-------------------------------------------------------------------------------------------|-----------|
| [AudioGPT](https://arxiv.org/abs/2304.12995)                        | 2023     | AAAI       | Agent     | Text / tool calls  | ChatGPT           | Tool-orchestrated      | ChatGPT orchestrates ASR/TTS interfaces and external audio foundation models.             | [Paper](https://arxiv.org/abs/2304.12995) · [Code](https://github.com/AIGC-Audio/AudioGPT) · [Project](https://aigc-audio.github.io/AudioGPT.github.io/) |
| [ESPnet-SDS](https://aclanthology.org/2025.naacl-demo.21/)          | 2025     | NAACL Demo | Toolkit   | Configurable       | Configurable      | Configurable           | Unified toolkit and evaluation framework comparing cascaded and end-to-end SDS.           | [Paper](https://aclanthology.org/2025.naacl-demo.21/) · [Code](https://github.com/espnet/espnet) · [Project](https://espnet.github.io/espnet/recipe/sds1.html) · [Demo](https://huggingface.co/spaces/Siddhant/Voice_Assistant_Demo) |
| [Eva](https://www.ifaamas.org/Proceedings/aamas2025/pdfs/p3035.pdf) | 2025     | AAMAS      | Agent     | Text / tool calls  | LLM               | Agent-orchestrated     | ASR–LLM–TTS cascade augmented with telephony, retrieval, and task agents.                 | [Paper](https://www.ifaamas.org/Proceedings/aamas2025/pdfs/p3035.pdf) |
| [FireRedChat](https://arxiv.org/abs/2509.06502)                     | 2025     | arXiv      | System    | Text               | LLM               | External controller    | FireRedASR → LLM → FireRedTTS; also has a semi-cascaded variant (see §2.3.1).             | [Paper](https://arxiv.org/abs/2509.06502) · [Code](https://github.com/FireRedTeam/FireRedChat) · [Demo](https://fireredteam.github.io/demos/firered_chat) |
| [LiveKit Agents](https://docs.livekit.io/agents/)                   | 2026     | Docs       | Framework | Pipeline-dependent | Swappable         | Configurable streaming | Pipeline selection and provider interchangeability (STT–LLM–TTS, realtime, half-cascade). | [Code](https://github.com/livekit/agents) · [Project](https://docs.livekit.io/agents/) |
| [Pipecat](https://docs.pipecat.ai/)                                 | 2026     | Docs       | Framework | Frames             | Swappable         | Frame-streaming        | Frame-based streaming processor pipeline shared by STT, LLM, and TTS.                     | [Code](https://github.com/pipecat-ai/pipecat) · [Project](https://docs.pipecat.ai/) |

**Incremental Processing and Latency Optimization**

| **Name**                                                           | **Year** | **Venue**            | **Type** | **Interface**               | **Language Core** | **Execution**          | **Highlight**                                                                                                     | Resources |
|--------------------------------------------------------------------|----------|----------------------|----------|-----------------------------|-------------------|------------------------|-------------------------------------------------------------------------------------------------------------------|-----------|
| [Schlangen & Skantze](https://aclanthology.org/2011.dnd-2.11/)     | 2011     | Dialogue & Discourse | Method   | Incremental units           | Agnostic          | Incremental            | Formalizes incremental exchange of revisable partial hypotheses between modules.                                  | [Paper](https://aclanthology.org/2011.dnd-2.11/) |
| [InproTK](https://aclanthology.org/W12-1814/)                      | 2012     | NAACL-HLT Workshop   | Toolkit  | Incremental units           | Modular           | Incremental            | Toolkit operationalizing reusable incremental modules.                                                            | [Paper](https://aclanthology.org/W12-1814/) · [Code](https://sourceforge.net/projects/inprotk/files/1.0/) · [Project](https://sourceforge.net/p/inprotk/wiki/Home/) |
| [Skantze & Hjalmarsson](https://doi.org/10.1016/j.csl.2012.05.004) | 2013     | CSL                  | Method   | Incremental representations | Modular           | Incremental            | Coordinates interpretation, planning, realization, and self-monitoring as input unfolds.                          | [Paper](https://doi.org/10.1016/j.csl.2012.05.004) |
| [Telecom Agent](https://arxiv.org/abs/2508.04721)                  | 2025     | arXiv                | Agent    | Text                        | 4-bit LLM         | Concurrent             | Domain ASR/TTS, 4-bit quantized LLM, and RAG with concurrent execution.                                           | [Paper](https://arxiv.org/abs/2508.04721) |
| [DDTSR](https://arxiv.org/abs/2602.23266)                          | 2026     | arXiv                | Method   | Streaming text              | LLM               | Cross-stage overlap    | *Speak while thinking*: low-commitment discourse connectives + overlapped ASR/LLM/TTS (19–51% latency reduction). | [Paper](https://arxiv.org/abs/2602.23266) |
| [LTS-VoiceAgent](https://arxiv.org/abs/2601.19952)                 | 2026     | arXiv                | Agent    | Partial text                | LLM               | Semantically triggered | Dynamic Semantic Trigger decides *when to think* from partial input.                                              | [Paper](https://arxiv.org/abs/2601.19952) |

**Boundary Cases beyond Turn-Level Half-Duplex**

| **Name**                                          | **Year** | **Venue** | **Type** | **Interface**    | **Language Core** | **Execution**        | **Highlight**                                                                                              | Resources |
|---------------------------------------------------|----------|-----------|----------|------------------|-------------------|----------------------|------------------------------------------------------------------------------------------------------------|-----------|
| [X-Talk](https://arxiv.org/abs/2512.18706)        | 2025     | arXiv     | System   | Text events      | LLM agent         | Event-driven         | Modular streaming orchestration with auxiliary acoustic analysis; extends cascades toward duplex behavior. | [Paper](https://arxiv.org/abs/2512.18706) · [Code](https://github.com/RRRealCedric/xtalk-self-evolving) |
| [DuplexCascade](https://arxiv.org/abs/2603.09180) | 2026     | arXiv     | Method   | Text micro-turns | LLM               | VAD-free micro-turns | VAD-free ASR–LLM–TTS cascade where the LLM emits wait/respond/backchannel tokens over micro-turns.         | [Paper](https://arxiv.org/abs/2603.09180) · [Code](https://github.com/sbintuitions/DuplexCascade) · [Model](https://huggingface.co/sbintuitions/DuplexCascade) · [Demo](https://sbintuitions.github.io/DuplexCascadeDemo/) |

#### 2.2 Thinker–Talker

| **Name**                                                                  | **Year** | **Venue** | **Organization**  | **Thinker (input / understanding)**                | **Interface (Talker conditions)**                           | **Talker (generation / streaming)**                           | Resources |
|---------------------------------------------------------------------------|----------|-----------|-------------------|----------------------------------------------------|-------------------------------------------------------------|---------------------------------------------------------------|-----------|
| [Freeze-Omni](https://arxiv.org/abs/2411.00774)                           | 2024     | ICML      | Tencent, NPU, NJU | Streaming encoder + adapter; frozen LLM            | Text tokens + hidden-state prefix KV                        | NAR prefill + AR tokens; streaming codec                      | [Paper](https://arxiv.org/abs/2411.00774) · [Code](https://github.com/VITA-MLLM/Freeze-Omni) · [Model](https://huggingface.co/VITA-MLLM/Freeze-Omni) · [Project](https://freeze-omni.github.io/) |
| [LLaMA-Omni](https://arxiv.org/abs/2409.06666)                            | 2024     | ICLR      | ICT/CAS, UCAS     | Whisper + adapter; speech instructions             | Response hidden states; no separate text input              | NAR/CTC units; chunked vocoding                               | [Paper](https://arxiv.org/abs/2409.06666) · [Code](https://github.com/ictnlp/LLaMA-Omni) · [Model](https://huggingface.co/ICTNLP/Llama-3.1-8B-Omni) |
| [LLaMA-Omni 2](https://arxiv.org/abs/2505.02625)                          | 2025     | arXiv     | ICT/CAS, UCAS     | Whisper + adapter; multi-turn adaptation           | Text embeddings + response states; gated fusion             | AR read/write scheduling; causal flow matching                | [Paper](https://arxiv.org/abs/2505.02625) · [Code](https://github.com/ictnlp/LLaMA-Omni2) · [Model](https://huggingface.co/ICTNLP/LLaMA-Omni2-7B) · [Data](https://huggingface.co/datasets/ICTNLP/InstructS2S-200K) · [Project](https://llama-omni2.github.io/) |
| [MinMo](https://arxiv.org/abs/2501.06282)                                 | 2025     | arXiv     | Alibaba           | SenseVoice + projector; speech, emotion, events    | Text embeddings + query/response states; projection         | AR tokens; fixed interleaving; chunked flow matching          | [Paper](https://arxiv.org/abs/2501.06282) · [Project](https://qwenaudio.github.io/minmo/) |
| [Qwen2.5-Omni](https://arxiv.org/abs/2503.20215)                          | 2025     | arXiv     | Alibaba           | Audio/vision encoders; TMRoPE alignment            | Text embeddings + Thinker states; shared history            | Dual-track AR; sliding-window flow matching                   | [Paper](https://arxiv.org/abs/2503.20215) · [Code](https://github.com/QwenLM/Qwen2.5-Omni) · [Model](https://huggingface.co/Qwen/Qwen2.5-Omni-7B) · [Project](https://qwenlm.github.io/blog/qwen2.5-omni/) |
| [Qwen3-Omni](https://arxiv.org/abs/2509.17765)                            | 2025     | arXiv     | Alibaba           | AuT + vision encoder; temporal-ID alignment        | Historical/streaming text + multimodal states               | AR + residual-codebook MTP; causal ConvNet                    | [Paper](https://arxiv.org/abs/2509.17765) · [Code](https://github.com/QwenLM/Qwen3-Omni) · [Model](https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct) |
| [Step-Audio R1.1 (Mind-Paced Speaking)](https://arxiv.org/abs/2510.09592) | 2025     | arXiv     | StepFun           | Formulation Brain produces segmented reasoning     | Reasoning pace and context                                  | Articulation Brain streams speech                             | [Paper](https://arxiv.org/abs/2510.09592) · [Code](https://github.com/stepfun-ai/Step-Audio-R1) · [Model](https://huggingface.co/stepfun-ai/Step-Audio-R1.1) |
| [Uni-MoE](https://arxiv.org/abs/2405.11273)                               | 2025     | TPAMI     | HITsz             | Audio/speech connectors; modality-specific experts | – (understanding-side example)                              | –                                                             | [Paper](https://arxiv.org/abs/2405.11273) · [Code](https://github.com/HITsz-TMG/UMOE-Scaling-Unified-Multimodal-LLMs) · [Project](https://uni-moe.github.io/) |
| [Uni-MoE-2.0-Omni](https://arxiv.org/abs/2511.12609)                      | 2025     | arXiv     | HITsz             | Continuous audio features into language backbone   | Response text + voice-control prompts                       | Context-aware MoE-TTS; conditions on previous speech segments | [Paper](https://arxiv.org/abs/2511.12609) · [Code](https://github.com/HITsz-TMG/Uni-MoE) · [Project](https://idealistxy.github.io/Uni-MoE-v2.github.io/) |
| [Qwen3.5-Omni](https://arxiv.org/abs/2604.15804)                          | 2026     | arXiv     | Alibaba           | AuT + vision encoder; explicit timestamps          | Historical/streaming text + multimodal states; voice prompt | ARIA interleaving; multi-codebook prediction; causal ConvNet  | [Paper](https://arxiv.org/abs/2604.15804) · [Demo](https://huggingface.co/spaces/Qwen/Qwen3.5-Omni-Online-Demo) |

#### 2.3 Native End-to-End

#### Additional Works Covered by the Current Survey

| Work                    | Year | Focus                                                       | Resources |
|-------------------------|-----:|-------------------------------------------------------------|------------------|
| GPT-Realtime-2.1        | 2026 | Native speech interaction with reasoning and tool use       | [Project](https://developers.openai.com/api/docs/models/gpt-realtime-2.1) |
| Qwen-Audio 3.1 Realtime | 2026 | Acoustic-semantic turn control and target-speaker filtering | [Paper](https://arxiv.org/abs/2609.25176) · [Project](https://qwenaudio.github.io/qwen-audio-3.1-realtime/) |

**From Speech Language Modeling to Real-Time Speech-to-Speech
Interaction**

| **Name**                                           | **Year** | **Venue**      | **Organization** | **Speech Representation**       | **Highlight**                                                                                       | Resources |
|----------------------------------------------------|----------|----------------|------------------|---------------------------------|-----------------------------------------------------------------------------------------------------|-----------|
| [AudioPaLM](https://arxiv.org/abs/2306.12925)      | 2023     | arXiv          | Google           | Unified text/speech vocabulary  | Single decoder-only model over a joint text–speech token vocabulary.                                | [Paper](https://arxiv.org/abs/2306.12925) · [Demo](https://google-research.github.io/seanet/audiopalm/examples/) |
| [SpeechGPT](https://arxiv.org/abs/2305.11000)      | 2023     | EMNLP Findings | FDU              | HuBERT discrete units           | Extends a pretrained LLM with discrete speech units and cross-modal instruction tuning.             | [Paper](https://arxiv.org/abs/2305.11000) · [Code](https://github.com/0nutation/SpeechGPT) · [Model](https://huggingface.co/OpenMOSS-Team/SpeechGPT-7B-com) · [Data](https://huggingface.co/datasets/OpenMOSS-Team/SpeechInstruct) · [Project](https://0nutation.github.io/SpeechGPT.github.io/) |
| [GLM-4-Voice](https://arxiv.org/abs/2412.02612)    | 2024     | arXiv          | THU, Zhipu.AI    | 12.5 Hz single codebook         | ASR-derived VQ tokenizer (175 bps) with a streaming decoder controlling emotion, rate, and dialect. | [Paper](https://arxiv.org/abs/2412.02612) · [Code](https://github.com/zai-org/GLM-4-Voice) · [Model](https://huggingface.co/THUDM/glm-4-voice-9b) |
| [IntrinsicVoice](https://arxiv.org/abs/2410.08035) | 2024     | arXiv          | FDU, Alibaba     | Grouped HuBERT units            | GroupFormer compresses speech to text-like length; sub-100 ms model-side latency.                   | [Paper](https://arxiv.org/abs/2410.08035) |
| [Mini-Omni](https://arxiv.org/abs/2408.16725)      | 2024     | arXiv          | Inspirai, THU    | Whisper in / SNAC out           | Text-instructed speech generation with parallel text–audio inference for low-latency turns.         | [Paper](https://arxiv.org/abs/2408.16725) · [Code](https://github.com/gpt-omni/mini-omni) · [Model](https://huggingface.co/gpt-omni/mini-omni) · [Data](https://huggingface.co/datasets/gpt-omni/VoiceAssistant-400K) |
| [SpeechGPT-Gen](https://arxiv.org/abs/2401.13527)  | 2024     | arXiv          | FDU              | SpeechTokenizer semantic tokens | LLM predicts semantic tokens; a flow-matching module adds perceptual detail.                        | [Paper](https://arxiv.org/abs/2401.13527) · [Code (SpeechGPT)](https://github.com/0nutation/SpeechGPT) · [Project](https://speechgpt-gen.github.io/) |
| [USDM](https://arxiv.org/abs/2402.05706)           | 2024     | NeurIPS        | SNU, NAVER       | Speech tokens                   | Unified speech–text pretraining preserving prosody carried by speech tokens.                        | [Paper](https://arxiv.org/abs/2402.05706) · [Code](https://github.com/naver-ai/usdm) · [Model](https://huggingface.co/collections/naver-ai/usdm) · [Project](https://unifiedsdm.github.io/) |

**Core Architectural Design Space**

| **Name**                                                     | **Year** | **Venue**    | **Organization**     | **Speech Representation**    | **Highlight**                                                                                           | Resources |
|--------------------------------------------------------------|----------|--------------|----------------------|------------------------------|---------------------------------------------------------------------------------------------------------|-----------|
| [Flow-Omni](https://arxiv.org/abs/2412.04917)                | 2024     | arXiv        | THU, Microsoft       | Continuous speech tokens     | Autoregressive LLM + flow matching over continuous-valued speech tokens.                                | [Paper](https://arxiv.org/abs/2412.04917) · [Demo](https://cognitivespeech.github.io/flowomni) |
| [Baichuan-Audio](https://arxiv.org/abs/2502.17239)           | 2025     | arXiv        | Baichuan             | 12.5 Hz multi-codebook       | Multi-codebook tokens keep semantic and acoustic cues; interleaved audio–text generation.               | [Paper](https://arxiv.org/abs/2502.17239) · [Code](https://github.com/baichuan-inc/Baichuan-Audio) · [Model](https://huggingface.co/baichuan-inc/Baichuan-Audio-Instruct) |
| [Kimi-Audio](https://arxiv.org/abs/2504.18425)               | 2025     | arXiv        | Moonshot AI          | Continuous in / discrete out | Hybrid representation with chunk-wise flow-matching detokenizer; \>13M hours of pretraining audio.      | [Paper](https://arxiv.org/abs/2504.18425) · [Code](https://github.com/MoonshotAI/Kimi-Audio) · [Model](https://huggingface.co/moonshotai/Kimi-Audio-7B) · [Data](https://huggingface.co/datasets/moonshotai/Kimi-Audio-GenTest) |
| [SLAM-Omni](https://aclanthology.org/2025.findings-acl.115/) | 2024     | ACL Findings | SJTU, SII, Microsoft | Semantic tokens (grouped)    | Speaker identity moved to the vocoder; grouped semantic-token prediction and historical text prompting. | [Paper](https://aclanthology.org/2025.findings-acl.115/) · [Code (SLAM-LLM)](https://github.com/X-LANCE/SLAM-LLM/blob/main/examples/s2s/README.md) · [Data](https://huggingface.co/datasets/worstchan/VoiceAssistant-400K-SLAM-Omni) · [Project](https://slam-omni.github.io/) |
| [VITA-Audio](https://arxiv.org/abs/2505.03739)               | 2025     | arXiv        | Tencent, NJU, XMU    | Audio tokens                 | Multiple Cross-modal Token Prediction emits several audio tokens per forward pass (3–5× speedup at 7B). | [Paper](https://arxiv.org/abs/2505.03739) · [Code](https://github.com/VITA-MLLM/VITA-Audio) · [Model](https://huggingface.co/VITA-MLLM/VITA-Audio-Boost) · [Data](https://huggingface.co/datasets/VITA-MLLM/VITA-Audio-Data) |

**Recent Progress: Audio-Native Intelligence**

| **Name**                                                  | **Year** | **Venue** | **Organization** | **Speech Representation**     | **Highlight**                                                                                        | Resources |
|-----------------------------------------------------------|----------|-----------|------------------|-------------------------------|------------------------------------------------------------------------------------------------------|-----------|
| [Step-Audio 2](https://arxiv.org/abs/2507.16632)          | 2025     | arXiv     | StepFun          | Latent encoder + audio tokens | Audio-native reasoning with reasoning-oriented RL; paralinguistics shape both content and rendering. | [Paper](https://arxiv.org/abs/2507.16632) · [Code](https://github.com/stepfun-ai/Step-Audio2) · [Model](https://huggingface.co/stepfun-ai/Step-Audio-2-mini) · [Data (StepEval-Audio-Paralinguistic)](https://huggingface.co/datasets/stepfun-ai/StepEval-Audio-Paralinguistic) · [Data (StepEval-Audio-Toolcall)](https://huggingface.co/datasets/stepfun-ai/StepEval-Audio-Toolcall) |
| [MOSS-Speech](https://openreview.net/forum?id=zjaV5zmlkl) | 2025     | ICLR      | SII, FDU, MOSI   | Direct speech pathway         | Modality-specific layer splitting and frozen pretraining reduce explicit text mediation.             | [Paper](https://arxiv.org/abs/2510.00499) · [Code](https://github.com/OpenMOSS/MOSS-Speech) · [Model](https://huggingface.co/collections/OpenMOSS-Team/moss-speech) · [Project](https://moss-speech.open-moss.com/) |

**Industrial Deployment**

| **Name**                                                                                                                                       | **Year** | **Venue** | **Organization** | **Speech Representation** | **Highlight**                                                                                   | Resources |
|------------------------------------------------------------------------------------------------------------------------------------------------|----------|-----------|------------------|---------------------------|-------------------------------------------------------------------------------------------------|-----------|
| [EVI 3](https://www.hume.ai/blog/introducing-evi-3)                                                                                            | 2025     | Product   | Hume AI          | –                         | Jointly models linguistic content and vocal behavior for expressive control.                    | [Project](https://www.hume.ai/blog/introducing-evi-3) |
| [Nova 2 Sonic](https://aws.amazon.com/blogs/aws/introducing-amazon-nova-2-sonic-next-generation-speech-to-speech-model-for-conversational-ai/) | 2025     | Product   | Amazon           | –                         | Streaming speech understanding and multilingual generation for assistants and customer service. | [Code (examples)](https://github.com/aws-samples/amazon-nova-samples/tree/main/speech-to-speech) · [Project](https://aws.amazon.com/blogs/aws/introducing-amazon-nova-2-sonic-next-generation-speech-to-speech-model-for-conversational-ai/) |
| [Gemini 3.8 Live](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/)  | 2026     | Product   | Google           | –                         | Audio input, low-latency speech generation, multimodal context, and reasoning.                  | [Project](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/) |
| [GPT-Realtime-2.1](https://developers.openai.com/api/docs/models/gpt-realtime-2.1)                                                             | 2026     | Product   | OpenAI           | –                         | Native speech I/O with reasoning, instruction following, and tool integration.                  | [Project](https://developers.openai.com/api/docs/models/gpt-realtime-2.1) |
| [Qwen-Audio-3.1-Realtime-Plus](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-3-1-realtime-plus)                                 | 2026     | Product   | Alibaba          | –                         | Push-to-talk turn-based mode with function calling and search.                                  | [Project](https://www.alibabacloud.com/help/en/model-studio/qwen-audio-3-1-realtime-plus) |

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

| **Name**                                         | **Year** | **Venue** | **Organization** | **Control Module**                     | **Highlight**                                                                                          | Resources |
|--------------------------------------------------|----------|-----------|------------------|----------------------------------------|--------------------------------------------------------------------------------------------------------|-----------|
| [Easy Turn](https://arxiv.org/abs/2509.23938)    | 2025     | arXiv     | –                | Bimodal turn detector                  | Fuses acoustic and linguistic cues to classify complete / incomplete / backchannel / wait.             | [Paper](https://arxiv.org/abs/2509.23938) · [Code](https://github.com/ASLP-lab/Easy-Turn) · [Model](https://huggingface.co/ASLP-lab/Easy-Turn) · [Data (Easy-Turn-Trainset)](https://huggingface.co/datasets/ASLP-lab/Easy-Turn-Trainset) · [Data (Easy-Turn-Testset)](https://huggingface.co/datasets/ASLP-lab/Easy-Turn-Testset) · [Project](https://aslp-lab.github.io/Easy-Turn/) |
| [FireRedChat](https://arxiv.org/abs/2509.06502)  | 2025     | arXiv     | Xiaohongshu      | pVAD + semantic EoT + DM               | External controller schedules a replaceable cascaded or semi-cascaded generator.                       | [Paper](https://arxiv.org/abs/2509.06502) · [Code](https://github.com/FireRedTeam/FireRedChat) · [Demo](https://fireredteam.github.io/demos/firered_chat) |
| [FlexDuo](https://arxiv.org/abs/2502.13472)      | 2025     | arXiv     | –                | Listen/Speak/Idle FSM                  | Pluggable three-state controller that filters irrelevant audio and drives any half-duplex model.       | [Paper](https://arxiv.org/abs/2502.13472) |
| [X-Talk](https://arxiv.org/abs/2512.18706)       | 2025     | arXiv     | –                | Event bus + VAD                        | Duplex behavior emerges from an event-driven bus coordinating modular components.                      | [Paper](https://arxiv.org/abs/2512.18706) · [Code](https://github.com/RRRealCedric/xtalk-self-evolving) |
| [FastTurn](https://arxiv.org/abs/2604.01897)     | 2026     | arXiv     | –                | Streaming CTC + acoustic turn detector | Uses partial CTC transcripts and acoustic cues to anticipate end-of-turn, hesitation, and backchannel. | [Paper](https://arxiv.org/abs/2604.01897) · [Code](https://github.com/ASLP-lab/FastTurn) · [Data](https://huggingface.co/datasets/ASLP-lab/FastTurn-Testset) |
| [SoulX-Duplug](https://arxiv.org/abs/2603.14877) | 2026     | arXiv     | Soul AI          | Streaming state predictor              | Plug-and-play semantic VAD with joint ASR supervision for a frozen downstream LLM.                     | [Paper](https://arxiv.org/abs/2603.14877) · [Code](https://github.com/Soul-AILab/SoulX-Duplug) · [Model](https://huggingface.co/Soul-AILab/SoulX-Duplug-0.6B) · [Data](https://huggingface.co/datasets/Soul-AILab/SoulX-Duplug-Eval) |

#### 3.2 Semi-Embedded Semantic Assistance

**Auxiliary Timing Prediction on a Shared Content Backbone**

| **Name**                                        | **Year** | **Venue** | **Shared Representation**                               | **Timing Prediction**                          | **Training**                            | **Response Control**                         | Resources |
|-------------------------------------------------|----------|-----------|---------------------------------------------------------|------------------------------------------------|-----------------------------------------|----------------------------------------------|-----------|
| [Freeze-Omni](https://arxiv.org/abs/2411.00774) | 2025     | ICML      | Final-layer LLM state at chunk boundaries               | Three states: receive; interrupt; no interrupt | Frozen LLM; joint state and text losses | State-guided input handling and regeneration | [Paper](https://arxiv.org/abs/2411.00774) · [Code](https://github.com/VITA-MLLM/Freeze-Omni) · [Model](https://huggingface.co/VITA-MLLM/Freeze-Omni) · [Project](https://freeze-omni.github.io/) |
| [MinMo](https://arxiv.org/abs/2501.06282)       | 2025     | arXiv     | Content-LLM hidden states                               | Duplex predictor: respond or stop output       | Predictor-only duplex alignment         | Start reply or stop speech output            | [Paper](https://arxiv.org/abs/2501.06282) · [Project](https://qwenaudio.github.io/minmo/) |
| [SpokenUS](https://arxiv.org/abs/2603.16783)    | 2026     | arXiv     | LLM states with task goal, profile, and history         | Listen; barge-in; turn-end                     | Joint text, speech, and turn objectives | Smoothed decisions trigger speech generation | [Paper](https://arxiv.org/abs/2603.16783) · [Code](https://github.com/holi-lab/SpokenUS) · [Data](https://huggingface.co/datasets/holi-lab/SpokenTOD) |
| [UAF](https://arxiv.org/abs/2604.19221)         | 2026     | arXiv     | Shared LLM states with speaker, audio, and text context | Separate VAD and turn heads                    | Multi-task objectives; LoRA tuning      | Separate state tracking from text generation | [Paper](https://arxiv.org/abs/2604.19221) |

**Behavior Control and Response Selection on Native Backbones**

| **Name**                                                     | **Year** | **Venue** | **Shared Representation**                              | **Timing Prediction**             | **Training**                          | **Response Control**                | Resources |
|--------------------------------------------------------------|----------|-----------|--------------------------------------------------------|-----------------------------------|---------------------------------------|-------------------------------------|-----------|
| [Controlling Backchannels](https://arxiv.org/abs/2609.29418) | 2026     | arXiv     | Hidden states of the base model (PersonaPlex, F-Actor) | Auxiliary assistant-BC onset head | Backchannel-onset supervision         | Threshold-triggered BC generation   | [Paper](https://arxiv.org/abs/2609.29418) |
| [RePlay](https://arxiv.org/abs/2609.31588)                   | 2026     | arXiv     | Retained PersonaPlex hidden states                     | Turn-timing and retrieval heads   | Turn-head and retrieval-head training | Select and play prerecorded replies | [Paper](https://arxiv.org/abs/2609.31588) |

**Related Speech-Decision Readout (not an online dialogue controller)**

| **Name**                                      | **Year** | **Venue** | **Shared Representation**               | **Timing Prediction**      | **Training**                                    | **Response Control**                     | Resources |
|-----------------------------------------------|----------|-----------|-----------------------------------------|----------------------------|-------------------------------------------------|------------------------------------------|-----------|
| [DuplexJev](https://arxiv.org/abs/2610.02638) | 2026     | arXiv     | Audio- and query-conditioned LLM states | Answer-option token scores | Frozen LLM; option supervision and distillation | Read option scores without full decoding | [Paper](https://arxiv.org/abs/2610.02638) · [Code](https://github.com/adventists-ai/duplexjev) · [Model](https://huggingface.co/adventists-ai/DuplexJev-4B-Para) |

#### 3.3 Native Dynamic Interaction

#### Additional Works Covered by the Current Survey

| Work                    | Year | Focus                                                 | Resources |
|-------------------------|-----:|-------------------------------------------------------|-----------------------------------------------------------------|
| AdaptDuplex             | 2026 | Adaptive conversational-control update windows        | [Paper](https://arxiv.org/abs/2609.29217) · [Project](https://adaptduplex.github.io/) |
| DuplexCascade           | 2026 | VAD-free cascaded full-duplex interaction             | [Paper](https://arxiv.org/abs/2603.09180) · [Code](https://github.com/sbintuitions/DuplexCascade) · [Model](https://huggingface.co/sbintuitions/DuplexCascade) · [Demo](https://sbintuitions.github.io/DuplexCascadeDemo/) |
| DuplexSLA               | 2026 | Synchronized speech, language, and action             | [Paper](https://arxiv.org/abs/2605.20755) · [Code](https://github.com/hyzhang24/DuplexSLA) · [Project](https://hyzhang24.github.io/DuplexSLA/) |
| BayLing-Duplex          | 2026 | Native autoregressive full-duplex dialogue            | [Paper](https://arxiv.org/abs/2606.14528) · [Code](https://github.com/BayLing-Models/BayLing-Duplex) · [Model](https://huggingface.co/BayLing-Models/BayLing-Duplex) |
| SyncLLM                 | 2024 | Concurrent speech-chunk prediction and replacement    | [Paper](https://aclanthology.org/2024.emnlp-main.1192/) · Project: TBD |
| OmniFlatten             | 2025 | Flattened multimodal conversational sequence          | [Paper](https://aclanthology.org/2025.acl-long.709/) · [Demo](https://omniflatten.github.io/) |
| NTPP                    | 2025 | Pairwise causal prediction of parallel speech streams | [Paper](https://arxiv.org/abs/2506.00975) · [Code](https://github.com/Chaos96/NTPP) · [Model](https://huggingface.co/aigc-x/NTPP) |
| DuplexJev               | 2026 | Speech-decision readout without full decoding         | [Paper](https://arxiv.org/abs/2610.02638) · [Code](https://github.com/adventists-ai/duplexjev) · [Model](https://huggingface.co/adventists-ai/DuplexJev-4B-Para) |
| F-Actor                 | 2026 | Prompt-conditioned conversational behavior            | [Paper](https://arxiv.org/abs/2601.11329) · [Code](https://github.com/MaikeZuefle/f-actor) · [Model](https://huggingface.co/maikezu/f-actor) · [Data](https://huggingface.co/datasets/maikezu/f-actor-behavior-sd-mimi) |
| Interactivity Alignment | 2026 | Multi-objective interaction alignment                 | [Paper](https://arxiv.org/abs/2606.11167) · [Data](https://huggingface.co/datasets/kyutai/interactivity-alignment-samples) |
| MoshiRAG                | 2026 | Asynchronous knowledge retrieval during dialogue      | [Paper](https://arxiv.org/abs/2604.12928) · [Code](https://github.com/kyutai-labs/moshi-rag) · [Model](https://huggingface.co/collections/kyutai/moshirag-release) |

**Multi-Stream Parallel Modeling**

| **Name**                                                  | **Year** | **Venue** | **Sequence Layout**            | **Highlight**                                                                                                        | Resources |
|-----------------------------------------------------------|----------|-----------|--------------------------------|----------------------------------------------------------------------------------------------------------------------|-----------|
| [dGSLM](https://aclanthology.org/2023.tacl-1.15/)         | 2023     | TACL      | Dual-tower, two unit streams   | Cross-attention dual-tower Transformer reproduces pauses and overlaps in offline dialogue continuation.              | [Paper](https://aclanthology.org/2023.tacl-1.15/) · [Code](https://github.com/facebookresearch/fairseq/blob/main/examples/textless_nlp/dgslm/README.md) · [Project](https://speechbot.github.io/dgslm/) |
| [Moshi](https://arxiv.org/abs/2410.00037)                 | 2024     | arXiv     | Multi-stream, 80 ms frames     | User audio, assistant audio, and text on a shared grid; Temporal + Depth Transformer and Inner Monologue.            | [Paper](https://arxiv.org/abs/2410.00037) · [Code](https://github.com/kyutai-labs/moshi) · [Model](https://huggingface.co/kyutai/moshiko-pytorch-bf16) |
| [Fun-Audio-Chat-Duplex](https://arxiv.org/abs/2512.20156) | 2025     | arXiv     | Dual-resolution (5 Hz / 25 Hz) | Shared 5 Hz backbone with a 25 Hz speech refinement head; 99.94% turn-taking success on UltraEval-Audio duplex test. | [Paper](https://arxiv.org/abs/2512.20156) · [Code (Fun-Audio-Chat)](https://github.com/FunAudioLLM/Fun-Audio-Chat) · [Project](https://qwenaudio.github.io/funaudiochat/) |
| [LSLM](https://arxiv.org/abs/2408.02622)                  | 2025     | AAAI      | Listening + speaking channels  | Fuses a streaming SSL listening channel into token-based speaking for real-time turn and interruption detection.     | [Paper](https://arxiv.org/abs/2408.02622) · [Demo](https://ddlbojack.github.io/LSLM) |
| [NTPP](https://arxiv.org/abs/2506.00975)                  | 2025     | ICML      | Dual-channel token pairs       | Jointly predicts token pairs of both channels to model overlap, backchannel, and pauses.                             | [Paper](https://arxiv.org/abs/2506.00975) · [Code](https://github.com/Chaos96/NTPP) · [Model](https://huggingface.co/aigc-x/NTPP) |

**Flattened Sequences and Chunk-Based Alternation**

| **Name**                                                   | **Year** | **Venue** | **Sequence Layout**                          | **Highlight**                                                                                                 | Resources |
|------------------------------------------------------------|----------|-----------|----------------------------------------------|---------------------------------------------------------------------------------------------------------------|-----------|
| [SyncLLM](https://aclanthology.org/2024.emnlp-main.1192/)  | 2024     | EMNLP     | Fixed-duration chunk alternation             | Estimates the not-yet-arrived user chunk to prepare the next reply, then replaces it with the observed input. | [Paper](https://aclanthology.org/2024.emnlp-main.1192/) · Project: TBD |
| [OmniFlatten](https://aclanthology.org/2025.acl-long.709/) | 2025     | ACL       | Flattened user-speech / text / speech chunks | Progressive modality → half-duplex → full-duplex training of a standard GPT; silence tokens fill gaps.        | [Paper](https://aclanthology.org/2025.acl-long.709/) · [Demo](https://omniflatten.github.io/) |
| [MiniCPM-o 4.5](https://arxiv.org/abs/2604.27393)          | 2026     | arXiv     | Time-window interleaving (TAIL)              | Time-Aligned Interleaving adjusts text per chunk to playback progress so text does not run ahead of speech.   | [Paper](https://arxiv.org/abs/2604.27393) · [Code (MiniCPM)](https://github.com/OpenBMB/MiniCPM-V) · [Model](https://huggingface.co/openbmb/MiniCPM-o-4_5) |

**Explicit State Tokens**

| **Name**                                               | **Year** | **Venue** | **Sequence Layout**                             | **Highlight**                                                                                                        | Resources |
|--------------------------------------------------------|----------|-----------|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|-----------|
| [SALMONN-omni](https://arxiv.org/abs/2505.17060)       | 2025     | NeurIPS   | Chunked continuous features + <shift>/<think>   | State tokens trigger listen–speak transitions; DPO separates interruptions from acknowledgments.                     | [Paper](https://arxiv.org/abs/2505.17060) · [Code (SALMONN)](https://github.com/bytedance/SALMONN) |
| [BayLing-Duplex](https://arxiv.org/abs/2606.14528)     | 2026     | arXiv     | Flattened sequence with fine-grained end states | Separates text-end from speech-end; silence-token down-weighting raises 3 s turn-taking success from 60.3% to 88.9%. | [Paper](https://arxiv.org/abs/2606.14528) · [Code](https://github.com/BayLing-Models/BayLing-Duplex) · [Model](https://huggingface.co/BayLing-Models/BayLing-Duplex) |
| [Covo-Audio-Chat-FD](https://arxiv.org/abs/2602.09823) | 2026     | arXiv     | THINK / SHIFT / BREAK tokens                    | Output stream continuously emits control tokens that start and stop speaking.                                        | [Paper](https://arxiv.org/abs/2602.09823) · [Code (Covo-Audio)](https://github.com/Tencent/Covo-Audio) |

**Interaction Training and Behavior Control**

| **Name**                                                    | **Year** | **Venue**    | **Sequence Layout**            | **Highlight**                                                                                       | Resources |
|-------------------------------------------------------------|----------|--------------|--------------------------------|-----------------------------------------------------------------------------------------------------|-----------|
| [F-Actor](https://arxiv.org/abs/2601.11329)                 | 2026     | ACL Findings | Prompt-conditioned full-duplex | Instructions set who initiates and how many backchannels / assistant interruptions occur.           | [Paper](https://arxiv.org/abs/2601.11329) · [Code](https://github.com/MaikeZuefle/f-actor) · [Model](https://huggingface.co/maikezu/f-actor) · [Data](https://huggingface.co/datasets/maikezu/f-actor-behavior-sd-mimi) |
| [Interactivity Alignment](https://arxiv.org/abs/2606.11167) | 2026     | arXiv        | Moshi / PersonaPlex            | Multi-objective RL on real pause/turn/backchannel/barge-in segments with a response-quality reward. | [Paper](https://arxiv.org/abs/2606.11167) · [Data](https://huggingface.co/datasets/kyutai/interactivity-alignment-samples) |
| [PersonaPlex](https://arxiv.org/abs/2602.06053)             | 2026     | ICASSP       | Moshi-style multi-stream       | Role descriptions and reference voices in the prompt control persona and voice.                     | [Paper](https://arxiv.org/abs/2602.06053) · [Code](https://github.com/NVIDIA/personaplex) · [Model](https://huggingface.co/nvidia/personaplex-7b-v1) |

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

| **Name**                                           | **Year** | **Venue** | **Loop**                                          | **Highlight**                                                                            | Resources |
|----------------------------------------------------|----------|-----------|---------------------------------------------------|------------------------------------------------------------------------------------------|-----------|
| [AudioGPT](https://arxiv.org/abs/2304.12995)       | 2024     | AAAI      | Speech/text → ChatGPT → audio models              | ChatGPT plans and invokes audio foundation models through ASR/TTS interfaces.            | [Paper](https://arxiv.org/abs/2304.12995) · [Code](https://github.com/AIGC-Audio/AudioGPT) · [Project](https://aigc-audio.github.io/AudioGPT.github.io/) |
| [AudioToolAgent](https://arxiv.org/abs/2510.02995) | 2025     | arXiv     | Central LLM → audio QA / ASR tools                | Central LLM selects tools, issues follow-up queries, and arbitrates conflicting outputs. | [Paper](https://arxiv.org/abs/2510.02995) · [Code](https://github.com/GLJS/AudioToolAgent) |
| [AURA](https://arxiv.org/abs/2506.23049)           | 2025     | arXiv     | Speech → ReAct → calendar/contacts/email/web APIs | Speech-to-speech task agent handling compound multi-turn goals with external tools.      | [Paper](https://arxiv.org/abs/2506.23049) |

**Native Omni Tool Use**

| **Name**                                          | **Year** | **Venue** | **Loop**                                   | **Highlight**                                                                                      | Resources |
|---------------------------------------------------|----------|-----------|--------------------------------------------|----------------------------------------------------------------------------------------------------|-----------|
| [Gander](https://arxiv.org/abs/2609.08977)        | 2026     | arXiv     | Cerebellum ↔ Brain via tool calls          | Real-time interaction layer and task layer connected by tool calling and an orchestration runtime. | [Paper](https://arxiv.org/abs/2609.08977) · [Code](https://github.com/Omni-Interaction-Gander/Omni-Interaction-Agent) · [Model](https://huggingface.co/Gander-Omni/Gander) · [Project](https://omni-interaction-gander.github.io/Omni-Interaction-Agent/) |
| [Qwen3.5-Omni](https://arxiv.org/abs/2604.15804)  | 2026     | arXiv     | Omni Thinker → WebSearch / FunctionCall    | Native omni model with autonomous web search and complex function calling.                         | [Paper](https://arxiv.org/abs/2604.15804) · [Demo](https://huggingface.co/spaces/Qwen/Qwen3.5-Omni-Online-Demo) |
| [SpeechAgent-R](https://arxiv.org/abs/2608.01881) | 2026     | arXiv     | Raw audio → acoustic skills/tools → answer | Multi-turn RL learns to coordinate tools whose intermediate results feed later audio reasoning.    | [Paper](https://arxiv.org/abs/2608.01881) |

#### Additional Works Covered by the Current Survey

| Work                 | Year | Focus                                                           | Resources |
|----------------------|-----:|-----------------------------------------------------------------|-------------------------------------------------|
| SIA                  | 2026 | Revision of speculative tool calls during streaming interaction | [Paper](https://arxiv.org/abs/2605.13360) |
| StepAudio 3 Realtime | 2026 | Spoken task updates and real-time interaction                   | [Paper](https://arxiv.org/abs/2609.14005) · [Project](https://stepaudiollm.github.io/step-audio-3-realtime/) |
| Qwen-Audio-Agent     | 2026 | Task cancellation and delegated speech-agent execution          | [Paper](https://arxiv.org/abs/2609.25195) · [Code](https://github.com/QwenAudio/qwen-audio-agent) · [Project](https://qwenaudio.github.io/qwen-audio-agent/getting-started/quickstart) |
| DuplexAgent-RSI      | 2026 | Versioned task state and stale-result handling                  | [Paper](https://arxiv.org/abs/2610.11299) · [Demo](https://amphionteam.github.io/DuplexAgent-RSI-Demo/) |
| PACE                 | 2026 | Playback-aware repair of interrupted dialogue context           | [Paper](https://arxiv.org/abs/2608.07631) |
| VoxMind              | 2026 | Spoken reasoning and on-demand tool retrieval                   | [Paper](https://aclanthology.org/2026.acl-long.459/) · [Code](https://github.com/MM-Speech/VoxMind) · [Model](https://huggingface.co/leungtianle/VoxMind) · [Data](https://huggingface.co/datasets/leungtianle/AgentChat) |
| SpeechGym            | 2026 | Tool-use and spoken-response policy training                    | [Paper](https://arxiv.org/abs/2608.26432) |
| Duopra               | 2026 | Full-duplex conversation and agency                             | [Code](https://github.com/cyChen2003/duopra) · [Model](https://huggingface.co/Chechen123/Duopra) · [Project](https://cychen2003.github.io/duopra/) |

#### 4.2 Interaction with Agents

<!-- Upload the corresponding survey figure to assets/figures/fig7_agent_collaboration.png -->

<div align="center"><img src="assets/figures/fig7_agent_collaboration.png" width="100%" alt="Agent Collaboration"/></div>

**Frontend–Backend Layered Delegation**

| **Name**                                                                  | **Year** | **Venue** | **Collaboration Pattern**             | **Highlight**                                                                                                                  | Resources |
|---------------------------------------------------------------------------|----------|-----------|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|-----------|
| [Gander](https://arxiv.org/abs/2609.08977)                                | 2026     | arXiv     | Cerebellum / orchestrator / cerebrum  | Explicit task lifecycle (create, continue, fork, cancel, return); FDB-v3 Pass@1 0.400 end-to-end vs. 0.520 backend-only.       | [Paper](https://arxiv.org/abs/2609.08977) · [Code](https://github.com/Omni-Interaction-Gander/Omni-Interaction-Agent) · [Model](https://huggingface.co/Gander-Omni/Gander) · [Project](https://omni-interaction-gander.github.io/Omni-Interaction-Agent/) |
| [GPT-Live](https://openai.com/index/introducing-gpt-live/)                | 2026     | Product   | Full-duplex frontend → frontier model | Full-duplex voice frontend keeps the conversation while search and deep reasoning run behind an asynchronous boundary.         | [Project](https://openai.com/index/introducing-gpt-live/) |
| [Interaction Models](https://thinkingmachines.ai/blog/interaction-models) | 2026     | Blog      | Real-time model → background model    | Real-time audio/video/text model asynchronously delegates long reasoning and tool tasks to a background model sharing context. | [Project](https://thinkingmachines.ai/blog/interaction-models) |

**Peer-to-Peer and Manager–Specialist Collaboration**

| **Name**                                         | **Year** | **Venue** | **Collaboration Pattern**             | **Highlight**                                                                                                    | Resources |
|--------------------------------------------------|----------|-----------|---------------------------------------|------------------------------------------------------------------------------------------------------------------|-----------|
| [OVON](https://arxiv.org/abs/2407.19438)         | 2024     | arXiv     | Universal NL API                      | Service discovery and a common API for voicebots, chatbots, and human agents.                                    | [Paper](https://arxiv.org/abs/2407.19438) · [Project](https://github.com/open-voice-interoperability/docs/tree/main/specifications) |
| [SpeechAgents](https://arxiv.org/abs/2401.03945) | 2024     | arXiv     | Shared voice-message stream           | Role-specific agents read and write a shared voice stream, using speech as a native inter-agent medium.          | [Paper](https://arxiv.org/abs/2401.03945) · [Code](https://github.com/0nutation/speechagents) · [Project](https://0nutation.github.io/SpeechAgents.github.io/) |
| [Audio-Oscar](https://arxiv.org/abs/2606.07397)  | 2026     | arXiv     | Specialist pipeline                   | Role modeling, timeline planning, model selection, critique-and-repair, and mixing via structured intermediates. | [Paper](https://arxiv.org/abs/2606.07397) · [Code](https://github.com/ziye26/Audio-Oscar) · [Project](https://audiooscar.github.io/) |
| [Orchestra-o1](https://arxiv.org/abs/2606.13707) | 2026     | arXiv     | Orchestrator + specialized sub-agents | Decomposes omnimodal (incl. audio) tasks and executes specialized sub-agents in parallel.                        | [Paper](https://arxiv.org/abs/2606.13707) · [Code](https://github.com/zfkarl/Orchestra-o1) · [Model](https://huggingface.co/Karl28/Orchestra-o1-8B) |
| [STEAMROLLER](https://arxiv.org/abs/2601.10223)  | 2026     | AAAI      | Repair agents + master agent          | Parallel repair agents fix stuttered ASR transcripts; gains saturate after a few agents while latency grows.     | [Paper](https://arxiv.org/abs/2601.10223) |

#### Additional Works Covered by the Current Survey

| Work               | Year | Focus                                                    | Resources |
|--------------------|-----:|----------------------------------------------------------|-------------------------------------------------------------------------|
| SALMONN-duo        | 2026 | Frontend–backend spoken-agent delegation                 | [Paper](https://arxiv.org/abs/2609.34247) |
| Interaction Models | 2026 | Real-time frontend and asynchronous background execution | [Project](https://thinkingmachines.ai/blog/interaction-models) |
| Frontend–Backend   | 2026 | Delegated execution with a responsive speech frontend    | [Paper](https://arxiv.org/abs/2609.19334) · [Demo](https://huggingface.co/spaces/frontend-backend-duplex/demo) |

#### 4.3 Interaction with Robotic Embodiment

<!-- Upload the corresponding survey figure to assets/figures/fig8_robotic_embodiment.png -->

<div align="center"><img src="assets/figures/fig8_robotic_embodiment.png" width="100%" alt="Robotic Embodiment"/></div>

**Grounding Spoken Instructions**

| **Name**                                        | **Year** | **Venue**   | **Setting**      | **Highlight**                                                                                                 | Resources |
|-------------------------------------------------|----------|-------------|------------------|---------------------------------------------------------------------------------------------------------------|-----------|
| [MM-ASR](https://arxiv.org/abs/2302.14030)      | 2023     | Interspeech | ALFRED (sim)     | Visual context improves recognition of corrupted spoken instructions and downstream task completion.          | [Paper](https://arxiv.org/abs/2302.14030) · [Code](http://github.com/Cylumn/embodied-multimodal-asr) |
| [ASR–LLM–VLM](https://arxiv.org/abs/2403.12273) | 2024     | arXiv       | Real robot       | Connects speech recognition with pretrained language and vision models to produce robot commands.             | [Paper](https://arxiv.org/abs/2403.12273) · [Code](https://github.com/LinusNEP/TCC_IRoNL) · [Project](https://sites.google.com/view/multimodalautonomousagentsinte/home) |
| [NMM-HRI](https://arxiv.org/abs/2501.00785)     | 2025     | IEEE RAM    | Real manipulator | Fuses transcribed speech, pointing posture, and RGB-D observations to resolve object and location references. | [Paper](https://arxiv.org/abs/2501.00785) · [Code](https://github.com/laiyuzhi/NMM-HRI) |
| [VLAS](https://arxiv.org/abs/2502.13508)        | 2025     | ICLR        | Manipulation     | Action policy conditioned directly on speech and images; Voice RAG retrieves speaker-specific knowledge.      | [Paper](https://arxiv.org/abs/2502.13508) · [Code](https://github.com/whichwhichgone/VLAS) |

**Corrections during Execution**

| **Name**                                                 | **Year** | **Venue** | **Setting**         | **Highlight**                                                                                 | Resources |
|----------------------------------------------------------|----------|-----------|---------------------|-----------------------------------------------------------------------------------------------|-----------|
| [Interactive Language](https://arxiv.org/abs/2210.06407) | 2022     | arXiv     | Real tabletop robot | Successive spoken instructions condition a visuomotor policy in real time.                    | [Paper](https://arxiv.org/abs/2210.06407) · [Code](https://github.com/google-research/language-table) · [Project](https://interactive-language.github.io/) |
| [YAY Robot](https://arxiv.org/abs/2403.12910)            | 2024     | arXiv     | Real robot          | Verbal stops and corrections override the high-level policy and are later used to improve it. | [Paper](https://arxiv.org/abs/2403.12910) · [Code](https://github.com/yay-robot/yay_robot) · [Project](https://yay-robot.github.io/) |
| [ILU–MPC](https://arxiv.org/abs/2508.06095)              | 2025     | arXiv     | Manipulator         | Incremental understanding updates goals, constraints, and speed while the arm is moving.      | [Paper](https://arxiv.org/abs/2508.06095) |

**Clarifying Intent before Action**

| **Name**                                     | **Year** | **Venue** | **Setting** | **Highlight**                                                                                                    | Resources |
|----------------------------------------------|----------|-----------|-------------|------------------------------------------------------------------------------------------------------------------|-----------|
| [RoboOmni](https://arxiv.org/abs/2510.23763) | 2026     | ICLR      | Real robot  | Infers implicit intent from conversation, environmental sound, and vision, then confirms verbally before acting. | [Paper](https://arxiv.org/abs/2510.23763) · [Code](https://github.com/OpenMOSS/RoboOmni) · [Model](https://huggingface.co/OpenMOSS-Team/RoboOmni) · [Data](https://huggingface.co/datasets/OpenMOSS-Team/OmniAction) |

**Full-Duplex Embodied Interaction**

| **Name**                                             | **Year** | **Venue** | **Setting**            | **Highlight**                                                                                             | Resources |
|------------------------------------------------------|----------|-----------|------------------------|-----------------------------------------------------------------------------------------------------------|-----------|
| [VITA-E](https://arxiv.org/abs/2510.21817)           | 2025     | arXiv     | Humanoid robot         | Active and standby models enable concurrent conversation, task switching, and emergency stop.             | [Paper](https://arxiv.org/abs/2510.21817) · [Model](https://huggingface.co/VITA-MLLM/VITA-E) · [Project](https://lxysl.github.io/VITA-E/) |
| [ELLSA](https://arxiv.org/abs/2510.16756)            | 2026     | ICLR      | Simulated manipulation | Streaming multimodal model that speaks while acting and supports action barge-in.                         | [Paper](https://arxiv.org/abs/2510.16756) · [Code](https://github.com/bytedance/SALMONN/tree/ELLSA) · [Model](https://huggingface.co/tsinghua-ee/ELLSA) · [Data (ELLSA_train_data)](https://huggingface.co/datasets/tsinghua-ee/ELLSA_train_data) · [Data (ELLSA_test_data)](https://huggingface.co/datasets/tsinghua-ee/ELLSA_test_data) |
| [MIRA](https://arxiv.org/abs/2609.24547)             | 2026     | arXiv     | Embodied companion     | Interruptible social behavior and co-speech motion; 466 ms median speech-onset-to-abort-dispatch latency. | [Paper](https://arxiv.org/abs/2609.24547) · [Project](https://gagajian.github.io/MIRA/) |
| [Pepper Framework](https://arxiv.org/abs/2603.21013) | 2026     | arXiv     | Pepper robot           | Mutes the microphone during speech (no echo cancellation) and uses touchscreen interruption instead.      | [Paper](https://arxiv.org/abs/2603.21013) · [Code](https://github.com/studerus/pepper-android-realtime-chat) |

#### Additional Works Covered by the Current Survey

| Work   | Year | Focus                                                         | Resources |
|--------|-----:|---------------------------------------------------------------|------------------|
| KnowNo | 2023 | Uncertainty-aware clarification before robot action           | [Paper](https://proceedings.mlr.press/v229/ren23a.html) · [Code](https://github.com/google-research/google-research/blob/master/language_model_uncertainty/README.md) · [Project](https://robot-help.github.io/) |
| HEAR   | 2026 | Retention of transient acoustic evidence for embodied control | [Paper](https://arxiv.org/abs/2603.16086) · [Code](https://github.com/IRMVLab/HEAR) · [Data](https://huggingface.co/datasets/biubiu2/OpenX-Sound) |

#### 4.4 Interaction with Self-Memory and Lifelong Context

<!-- Upload the corresponding survey figure to assets/figures/fig9_memory_interaction.png -->

<div align="center"><img src="assets/figures/fig9_memory_interaction.png" width="100%" alt="Memory Interaction"/></div>

#### Additional Works Covered by the Current Survey

| Work                                        | Year | Focus                                                      | Resources |
|---------------------------------------------|-----:|------------------------------------------------------------|------------------|
| VoiceTrace                                  | 2026 | Speaker-conditioned speech retrieval                       | [Paper](https://arxiv.org/abs/2609.18521) · [Data](https://huggingface.co/datasets/cara-ai/VoiceTrace-Bench) |
| SpeakerMem-R1                               | 2026 | Speaker-labeled personal and group memory                  | [Paper](https://arxiv.org/abs/2609.26780) · [Code](https://github.com/2022hpsk/SpeakerMemR1) · [Project](https://2022hpsk.github.io/SpeakerMemR1/) |
| VoxPolyMem                                  | 2026 | Multi-party relationship and interaction memory            | [Paper](https://arxiv.org/abs/2609.32522) · [Data](https://huggingface.co/datasets/VoxPolyMem/VoxPolyBench) · [Project](https://voxpolymem.github.io/VoxPolyBench/demo/) |
| BELIEFMEM                                   | 2026 | Conversational belief revision                             | [Paper](https://aclanthology.org/2026.findings-emnlp.576/) |
| APEX-MEM                                    | 2026 | Temporal memory graph and conflict resolution              | [Paper](https://aclanthology.org/2026.acl-long.749/) |
| TSHMem                                      | 2026 | Temporal constraints for memory retrieval                  | [Paper](https://aclanthology.org/2026.emnlp-main.1034/) |
| Voice Memory for Agentic Speech Recognition | 2026 | Editable memory for speech-recognition correction          | [Paper](https://arxiv.org/abs/2607.26410) · [Model](https://huggingface.co/huckiyang/voice-memory) · [Demo](https://huckiyang.github.io/voice-memory-notebook/) |
| MemEval                                     | 2026 | Diagnosis of memory extraction, update, retrieval, and use | [Paper](https://aclanthology.org/2026.emnlp-main.1042/) · [Code](https://github.com/vangiecc/MemEval) |
| UTILMEM                                     | 2026 | Evidence integration in downstream responses               | [Paper](https://arxiv.org/abs/2608.30508) · [Code](https://github.com/peijunallin/UtilMem) · [Data](https://huggingface.co/datasets/KrisQ/utilmem) |

**Retention and Maintenance**

| **Name**                                                    | **Year** | **Venue**       | **Modality**   | **Highlight**                                                                                     | Resources |
|-------------------------------------------------------------|----------|-----------------|----------------|---------------------------------------------------------------------------------------------------|-----------|
| [MemoryBank](https://doi.org/10.1609/aaai.v38i17.29946)     | 2024     | AAAI            | Text           | Stores histories, event summaries, and profiles with time-based decay and recall reinforcement.   | [Paper (publication)](https://doi.org/10.1609/aaai.v38i17.29946) · [Paper (preprint)](https://arxiv.org/abs/2305.10250) · [Code](https://github.com/zhongwanjun/MemoryBank-SiliconFriend) |
| [CarMem](https://aclanthology.org/2025.coling-industry.29/) | 2025     | COLING Industry | Voice (in-car) | Extracts preferences into predefined categories and maintains redundant or contradictory entries. | [Paper](https://aclanthology.org/2025.coling-industry.29/) · [Code](https://github.com/johanneskirmayr/CarMem) |

**Consolidation and Organization**

| **Name**                                           | **Year** | **Venue** | **Modality** | **Highlight**                                                                       | Resources |
|----------------------------------------------------|----------|-----------|--------------|-------------------------------------------------------------------------------------|-----------|
| [A-MEM](https://arxiv.org/abs/2502.12110)          | 2025     | NeurIPS   | Text         | Structured notes linked to earlier ones; new information can update existing notes. | [Paper](https://arxiv.org/abs/2502.12110) · [Code](https://github.com/WujiangXu/A-mem) · [Project](https://github.com/WujiangXu/A-mem-sys) |
| [RMM](https://aclanthology.org/2025.acl-long.413/) | 2025     | ACL       | Text         | Multi-granularity summaries with retrieval refined by answer-attributed evidence.   | [Paper](https://aclanthology.org/2025.acl-long.413/) |

**Real-Time Retrieval and Proactive Use**

| **Name**                                                        | **Year** | **Venue** | **Modality**      | **Highlight**                                                                                            | Resources |
|-----------------------------------------------------------------|----------|-----------|-------------------|----------------------------------------------------------------------------------------------------------|-----------|
| [Memoro](https://arxiv.org/abs/2403.02135)                      | 2024     | CHI       | Voice (wearable)  | Wearable audio memory assistant with Query and Queryless modes for minimally disruptive recall.          | [Paper](https://arxiv.org/abs/2403.02135) · [Code](https://github.com/wazeerzulfikar/memoro) |
| [EgoMem](https://arxiv.org/abs/2509.11914)                      | 2025     | arXiv     | Audio-visual      | User identification and retrieval run alongside dialogue with an asynchronous memory-management process. | [Paper](https://arxiv.org/abs/2509.11914) · [Data](https://huggingface.co/datasets/yqyao/EgoMem-eval) |
| [MemoryAids](https://doi.org/10.1109/ICASSP55912.2026.11462192) | 2026     | ICASSP    | Voice (live)      | Monitors live conversation to decide when to recall or record, presenting brief visual prompts.          | [Paper](https://doi.org/10.1109/ICASSP55912.2026.11462192) |
| [VoiceMem](https://arxiv.org/abs/2608.26005)                    | 2026     | arXiv     | Voice (streaming) | Retrieves facts and persona from partial transcripts before the reply is due (134 ms retrieval latency). | [Paper](https://arxiv.org/abs/2608.26005) · [Code](https://github.com/xzf-thu/VoiceMem) · [Model](https://huggingface.co/zhifeixie/VoiceMem_MF_Qwen3_6_35B_A3B_Qlora) · [Data](https://huggingface.co/datasets/zhifeixie/VoiceMem-ChatMem400k) · [Project](https://xzf-thu.github.io/VoiceMem/) |

**Evaluation of Memory Use**

| **Name**                                                         | **Year** | **Venue**    | **Modality** | **Highlight**                                                                                            | Resources |
|------------------------------------------------------------------|----------|--------------|--------------|----------------------------------------------------------------------------------------------------------|-----------|
| [ContextDialog](https://aclanthology.org/2025.findings-acl.470/) | 2025     | ACL Findings | Voice        | Tests recall and use of earlier spoken turns; models struggle even with retrieval augmentation.          | [Paper](https://aclanthology.org/2025.findings-acl.470/) · [Data](https://huggingface.co/datasets/ContextDialog/ContextDialog) · [Project](https://contextdialog.github.io/) |
| [LongMemEval](https://arxiv.org/abs/2410.10813)                  | 2025     | ICLR         | Text         | Extraction, multi-session and temporal reasoning, knowledge updates, and abstention over long histories. | [Paper](https://arxiv.org/abs/2410.10813) · [Code](https://github.com/xiaowu0162/LongMemEval) · [Data](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) |

## Datasets & Benchmarks

<div align="center"><img src="assets/figures/fig10_task.png" width="100%" alt="Speech Tasks"/></div>


### Spoken Response Generation

**Training Sets**

| **Name**                                                          | **Year** | **Venue**      | **Task**              | **Scale**          | **Modality** | **Annotation**                               | Resources |
|-------------------------------------------------------------------|----------|----------------|-----------------------|--------------------|--------------|----------------------------------------------|-----------|
| [SpeechInstruct](https://arxiv.org/abs/2305.11000)                | 2023     | EMNLP Findings | Instruction following | 37,969 QA          | Speech, text | Instruction transcripts; reference responses | [Paper](https://arxiv.org/abs/2305.11000) · [Code (SpeechGPT)](https://github.com/0nutation/SpeechGPT) · [Data](https://huggingface.co/datasets/OpenMOSS-Team/SpeechInstruct) · [Project (SpeechGPT)](https://0nutation.github.io/SpeechGPT.github.io/) |
| [VoiceAssistant-400K](https://arxiv.org/abs/2408.16725)           | 2024     | arXiv          | Assistant QA          | 400K QA            | Speech, text | Question transcripts; reference responses    | [Paper](https://arxiv.org/abs/2408.16725) · [Code (Mini-Omni)](https://github.com/gpt-omni/mini-omni) · [Data](https://huggingface.co/datasets/gpt-omni/VoiceAssistant-400K) |
| [InstructS2S-200K (Llama-Omni1)](https://arxiv.org/abs/2409.06666)              | 2025     | ICLR           | Instruction following | 200K QA            | Speech, text | Instruction transcripts; reference responses | [Paper](https://arxiv.org/abs/2409.06666) · [Code (LLaMA-Omni)](https://github.com/ictnlp/LLaMA-Omni)|
| [InstructS2S-200K (Llama-Omni2)](https://arxiv.org/abs/2505.02625) | 2025     | arXiv          | Multi-turn dialogue   | 200K conversations | Speech, text | Turn transcripts; reference responses        | [Paper](https://arxiv.org/abs/2505.02625) · [Code (LLaMA-Omni 2)](https://github.com/ictnlp/LLaMA-Omni2) · [Data](https://huggingface.co/datasets/ICTNLP/InstructS2S-200K) · [Project (LLaMA-Omni 2)](https://llama-omni2.github.io/) |

**Training and Evaluation Sets**

| **Name**                                                 | **Year** | **Venue** | **Task**                 | **Scale**  | **Modality** | **Annotation**                                    | Resources |
|----------------------------------------------------------|----------|-----------|--------------------------|------------|--------------|---------------------------------------------------|-----------|
| [SpokenWOZ](https://arxiv.org/abs/2305.13040)            | 2023     | NeurIPS   | DST; response generation | 249 h      | Speech, text | Transcripts; dialogue states; dialogue acts       | [Paper](https://arxiv.org/abs/2305.13040) · [Code](https://github.com/AlibabaResearch/DAMO-ConvAI/tree/main/spokenwoz) · [Data](https://huggingface.co/datasets/ssz1111/SpokenWOZ-Train-Audio) · [Project](https://spokenwoz.github.io/) |
| [SD-Eval](https://arxiv.org/abs/2406.13340)              | 2024     | NeurIPS   | Context-aware responding | 1,061.48 h | Audio, text  | Response text; emotion, accent, age, scene labels | [Paper](https://arxiv.org/abs/2406.13340) · [Code](https://github.com/AmphionTeam/SD-Eval) · [Data](https://huggingface.co/datasets/amphion/SD-Eval) |
| [StyleTalk](https://aclanthology.org/2024.acl-long.358/) | 2024     | ACL       | Style-aware responding   | 2,967 QA   | Speech, text | Response text; emotion, speed, volume labels      | [Paper](https://aclanthology.org/2024.acl-long.358/) · [Data](https://github.com/DanielLin94144/StyleTalk) |

**Evaluation Sets**

| **Name**                                                | **Year** | **Venue** | **Task**                                 | **Scale** | **Modality** | **Annotation**                  | Resources |
|---------------------------------------------------------|----------|-----------|------------------------------------------|-----------|--------------|---------------------------------|-----------|
| [ADU-Bench](https://arxiv.org/abs/2412.05167)           | 2024     | arXiv     | Ambiguity resolution                     | 1,390 QA  | Speech, text | Reference responses             | [Paper](https://arxiv.org/abs/2412.05167) · [Code](https://github.com/KuofengGao/ADU-Bench) · [Data](https://huggingface.co/datasets/KuofengGao/ADU-Bench) · [Project](https://adu-bench.github.io/) |
| [VoiceBench](https://arxiv.org/abs/2410.17196)          | 2024     | arXiv     | QA; instructions; safety                 | 5,783 QA  | Speech, text | Answers; constraints            | [Paper](https://arxiv.org/abs/2410.17196) · [Code](https://github.com/MatthewCYM/VoiceBench) · [Data](https://huggingface.co/datasets/hlt-lab/voicebench) · [Project](https://matthewcym.github.io/VoiceBench/) |
| [OpenAudioBench](https://arxiv.org/abs/2502.17239)      | 2025     | arXiv     | Spoken QA; reasoning                     | 2,701 QA  | Speech, text | Reference answers               | [Paper](https://arxiv.org/abs/2502.17239) · [Code (Baichuan-Audio)](https://github.com/baichuan-inc/Baichuan-Audio) · [Data](https://huggingface.co/datasets/baichuan-inc/OpenAudioBench) |
| [TELEVAL](https://arxiv.org/abs/2507.18061)             | 2025     | arXiv     | Spoken QA; conversation                  | 44,772 QA | Audio, text  | Answers; emotion and age labels | [Paper](https://arxiv.org/abs/2507.18061) · [Code](https://github.com/Tele-AI/TELEVAL) · [Data](https://huggingface.co/datasets/Tele-AI/TELEVAL) |
| [URO-Bench](https://arxiv.org/abs/2502.17810)           | 2025     | arXiv     | Multi-turn dialogue                      | 510 QA    | Speech, text | Reference responses             | [Paper](https://arxiv.org/abs/2502.17810) · [Code](https://github.com/Ruiqi-Yan/URO-Bench) · [Data](https://huggingface.co/datasets/Honggao/URO-Bench) |
| [VocalBench](https://arxiv.org/abs/2505.15727)          | 2025     | arXiv     | Multi-turn dialogue                      | 400 QA    | Speech, text | Reference responses             | [Paper](https://arxiv.org/abs/2505.15727) · [Code](https://github.com/SJTU-OmniAgent/VocalBench) · [Data](https://huggingface.co/datasets/VocalNet/VocalBench) |
| [VoiceAssistant-Eval](https://arxiv.org/abs/2509.22651) | 2025     | arXiv     | Dialogue; roleplay; instructions; safety | 6,905 QA  | Speech, text | Reference responses             | [Paper](https://arxiv.org/abs/2509.22651) · [Code](https://github.com/mathllm/VoiceAssistant-Eval) · [Data](https://huggingface.co/datasets/MathLLMs/VoiceAssistant-Eval) · [Project](https://mathllm.github.io/VoiceAssistantEval/) |

### Conversational Control

| **Name**                                                               | **Year** | **Venue** | **Behavior**                                     | **Scenario**                   | Resources |
|------------------------------------------------------------------------|----------|-----------|--------------------------------------------------|--------------------------------|-----------|
| [UltraEval-Audio (duplex)](https://github.com/OpenBMB/UltraEval-Audio) | 2025     | GitHub    | Turn-taking success; spoken QA                   | Duplex test suite              | [Code](https://github.com/OpenBMB/UltraEval-Audio) |
| [Full-Duplex-Bench-v2](https://arxiv.org/abs/2510.07838)               | 2026     | ACL       | Turn-taking; correction; entity tracking; safety | Multi-turn, automated examiner | [Paper](https://arxiv.org/abs/2510.07838) · [Code (v2)](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v2) · [Demo](https://ericsunkuan.github.io/full-duplex-bench-v2-demo/) |

### Agentic Interaction and Memory

| **Name**                                                         | **Year** | **Venue**    | **Behavior**                                 | **Scenario**                    | Resources |
|------------------------------------------------------------------|----------|--------------|----------------------------------------------|---------------------------------|-----------|
| [ContextDialog](https://aclanthology.org/2025.findings-acl.470/) | 2025     | ACL Findings | Spoken context recall                        | Multi-turn voice interaction    | [Paper](https://aclanthology.org/2025.findings-acl.470/) · [Data](https://huggingface.co/datasets/ContextDialog/ContextDialog) · [Project](https://contextdialog.github.io/) |
| [LongMemEval](https://arxiv.org/abs/2410.10813)                  | 2025     | ICLR         | Long-term memory                             | Multi-session text histories    | [Paper](https://arxiv.org/abs/2410.10813) · [Code](https://github.com/xiaowu0162/LongMemEval) · [Data](https://huggingface.co/datasets/xiaowu0162/longmemeval-cleaned) |
| [Full-Duplex-Bench-v3](https://arxiv.org/abs/2604.04847)         | 2026     | arXiv        | Multi-step tool use; turn-taking; disfluency | Real human audio, 4 API domains | [Paper](https://arxiv.org/abs/2604.04847) · [Code (v3)](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v3) · [Demo](https://daniellin94144.github.io/FDB-v3-demo/) |

#### Conversational Control: Additional Benchmarks

| Work                   | Year | Focus                                                      | Paper                                     | Resources |
|------------------------|-----:|------------------------------------------------------------|-------------------------------------------|---------------------------------------------------------------|
| DuplexAct-Bench        | 2026 | Proactive interaction; joint timing and content evaluation | [Paper](https://arxiv.org/abs/2609.39446) | — |
| LPS-TC                 | 2026 | Chunk-level interaction-action labels                      | [Paper](https://arxiv.org/abs/2608.28630) | — |
| SID-Bench              | 2026 | Semantic interruption detection                            | [Paper](https://arxiv.org/abs/2603.24144) | [Code](https://github.com/xkx-hub/SID-bench) · [Data](https://huggingface.co/datasets/kxxia/SID-bench) |
| ECHO                   | 2026 | Yield / Keep decisions under overlap                       | [Paper](https://arxiv.org/abs/2609.17360) | [Data](https://huggingface.co/datasets/shuofeng123/ECHO) |
| Full-Duplex-Bench v1.5 | 2025 | Overlap handling                                           | [Paper](https://arxiv.org/abs/2507.23159) | [Code (v1.5)](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v1_v1.5) |
| HumDial                | 2026 | Turn-taking, rejection, and interruption behavior          | [Paper](https://arxiv.org/abs/2604.21406) | [Code](https://github.com/ASLP-lab/HumDial-FDBench) · [Data](https://huggingface.co/datasets/ASLP-lab/HumDial-FDBench) |
| Full-Duplex-Bench v2   | 2025 | Multi-turn interaction and task outcomes                   | [Paper](https://arxiv.org/abs/2510.07838) | [Code (v2)](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v2) · [Demo](https://ericsunkuan.github.io/full-duplex-bench-v2-demo/) |
| MTR-DuplexBench        | 2025 | Multi-round full-duplex dialogue                           | [Paper](https://arxiv.org/abs/2511.10262) | [Code](https://github.com/ZhangHe0918/MTR-DuplexBench) · [Data](https://huggingface.co/datasets/Jeff0918/MTR-DuplexBench) |
| TurnBench              | 2026 | Turn-taking dynamics and causal detection                  | [Paper](https://arxiv.org/abs/2608.25218) | [Code](https://github.com/SesameAILabs/turnbench) · [Data (turn-benchmark-dev)](https://huggingface.co/datasets/mundo-ai/turn-benchmark-dev) · [Data (turn-benchmark-test)](https://huggingface.co/datasets/mundo-ai/turn-benchmark-test) · [Project](https://turnbench.sesame.com/) |
| Talking Turns          | 2025 | Turn-taking dynamics in live interaction                   | [Paper](https://arxiv.org/abs/2503.01174) | — |
| Duplex-MPE             | 2026 | Multi-party addressing and participation                   | [Paper](https://arxiv.org/abs/2609.31948) | [Code](https://github.com/step-out/Duplex-MPE) · [Data](https://huggingface.co/datasets/ChengqianMa/Duplex-MPE) · [Project](https://step-out.github.io/Duplex-MPE-Page/) |
| MSI-Bench              | 2026 | Multi-speaker interference and premature responses         | [Paper](https://arxiv.org/abs/2609.24812) | [Code](https://github.com/boson-ai/MSI-Bench) · [Data](https://huggingface.co/datasets/M2cha4l1124/MSI-Bench) |
| TPI-Bench              | 2026 | Third-party speech handling                                | [Paper](https://aclanthology.org/2026.acl-long.1902/) | [Code](https://github.com/pleasedpenguin/tpi-va) · [Data](https://huggingface.co/datasets/PleasedPenguin/tpi-va-corpus) · [Project](https://tpi-va.github.io/) |
| ModeratorLM            | 2026 | Role-conditioned turn allocation                           | [Paper](https://www.isca-archive.org/interspeech_2026/mitra26_interspeech.html) | — |

#### Spoken Response Generation: Additional Benchmarks

| Work                 | Year | Focus                                                  | Paper                                                            | Resources |
|----------------------|-----:|--------------------------------------------------------|------------------------------------------------------------------|---------------------------------------------------------------|
| SLURP                | 2020 | Spoken intent and slot understanding                   | [Paper](https://aclanthology.org/2020.emnlp-main.588/) | [Code](https://github.com/pswietojanski/slurp) · [Data](https://github.com/pswietojanski/slurp) |
| SpokenWOZ            | 2023 | Spoken task-oriented dialogue                          | [Paper](https://arxiv.org/abs/2305.13040) | [Code](https://github.com/AlibabaResearch/DAMO-ConvAI/tree/main/spokenwoz) · [Data](https://huggingface.co/datasets/ssz1111/SpokenWOZ-Train-Audio) · [Project](https://spokenwoz.github.io/) |
| VoiceBench           | 2024 | Spoken QA, instruction following, and safety           | [Paper](https://arxiv.org/abs/2410.17196) | [Code](https://github.com/MatthewCYM/VoiceBench) · [Data](https://huggingface.co/datasets/hlt-lab/voicebench) · [Project](https://matthewcym.github.io/VoiceBench/) |
| WildSpeech-Bench     | 2025 | Open-ended spoken response evaluation                  | [Paper](https://arxiv.org/abs/2506.21875) | [Code](https://github.com/Tencent/WildSpeech-Bench) · [Data](https://huggingface.co/datasets/tencent/WildSpeech-Bench) |
| Full-Duplex-Bench v3 | 2026 | Disfluency and tool-use evaluation                     | [Paper](https://arxiv.org/abs/2604.04847) | [Code (v3)](https://github.com/DanielLin94144/Full-Duplex-Bench/tree/main/v3) · [Demo](https://daniellin94144.github.io/FDB-v3-demo/) |
| OpenAudioBench       | 2025 | Spoken QA and reasoning                                | [Paper](https://arxiv.org/abs/2502.17239) | [Code (Baichuan-Audio)](https://github.com/baichuan-inc/Baichuan-Audio) · [Data](https://huggingface.co/datasets/baichuan-inc/OpenAudioBench) |
| τ-Voice              | 2026 | Real-world voice-agent tasks and proactive behavior    | [Paper](https://arxiv.org/abs/2603.13686) | [Code (tau3 branch)](https://github.com/sierra-research/tau2-bench/tree/dev/tau3) |
| MTalk-Bench          | 2025 | Multi-turn spoken response quality                     | [Paper](https://arxiv.org/abs/2508.18240) | [Code](https://github.com/FreedomIntelligence/MTalk-Bench) · [Data](https://huggingface.co/datasets/FreedomIntelligence/MTalk-Bench) · [Project](https://freedomintelligence.github.io/MTalk-Bench/) |
| VocalBench           | 2025 | Vocal conversational abilities                         | [Paper](https://arxiv.org/abs/2505.15727) | [Code](https://github.com/SJTU-OmniAgent/VocalBench) · [Data](https://huggingface.co/datasets/VocalNet/VocalBench) |
| Speechworthy         | 2024 | Listening-based speech preference                      | [Paper](https://aclanthology.org/2024.emnlp-main.595/) | [Code](https://github.com/amazon-science/SpeechworthyLLMs) |
| ADU-Bench            | 2024 | Spoken ambiguity understanding                         | [Paper](https://arxiv.org/abs/2412.05167) | [Code](https://github.com/KuofengGao/ADU-Bench) · [Data](https://huggingface.co/datasets/KuofengGao/ADU-Bench) · [Project](https://adu-bench.github.io/) |
| C3                   | 2025 | Conversational ambiguity and clarification             | [Paper](https://aclanthology.org/2025.emnlp-main.1160/) | [Data](https://huggingface.co/datasets/ChengqianMa/C3) · [Project](https://step-out.github.io/C3-web/) |
| SYAUDIO              | 2026 | Sycophancy under misleading spoken feedback            | [Paper](https://arxiv.org/abs/2601.23149) | [Code](https://github.com/YokyYao/SYAUDIO) · [Data](https://huggingface.co/datasets/YokyYao/SYAUDIO) |
| ContextDialog        | 2025 | Spoken conversational-context recall                   | [Paper](https://aclanthology.org/2025.findings-acl.470/) | [Data](https://huggingface.co/datasets/ContextDialog/ContextDialog) · [Project](https://contextdialog.github.io/) |
| VoxMem               | 2026 | Multi-session spoken memory                            | [Paper](https://arxiv.org/abs/2609.32607) | [Code](https://github.com/swagshaw/voxmem) · [Data](https://huggingface.co/datasets/AudioMemory/voxmembench) · [Project](https://swagshaw.github.io/voxmem/) |
| SD-Eval              | 2024 | Emotion, accent, age, and acoustic-scene understanding | [Paper](https://arxiv.org/abs/2406.13340) | [Code](https://github.com/AmphionTeam/SD-Eval) · [Data](https://huggingface.co/datasets/amphion/SD-Eval) |
| HumDial-EIBench      | 2026 | Emotion tracking and empathetic generation             | [Paper](https://arxiv.org/abs/2604.11594) | [Data](https://huggingface.co/datasets/ASLP-lab/HumDial-EIBench) · [Project](https://aslp-lab.github.io/HumDial-Challenge/) |
| EchoMind             | 2026 | Vocal attributes and socio-affective perception        | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/5b0f168359c170e6c8d2d7be9a713be4-Abstract-Conference.html) | [Code](https://github.com/hlt-cuhksz/EchoMind) · [Data](https://huggingface.co/datasets/hlt-cuhksz/EchoMind) · [Project](https://hlt-cuhksz.github.io/EchoMind/) |
| StressTest           | 2026 | Pragmatic prosody and stress interpretation            | [Paper](https://aclanthology.org/2026.findings-acl.64/) | [Code](https://github.com/slp-rl/StressTest) · [Data](https://huggingface.co/datasets/slprl/StressTest) |
| SpeechRole-Eval      | 2025 | Role fidelity and expressive speech                    | [Paper](https://arxiv.org/abs/2508.02013) | [Code](https://github.com/yuhui1038/SpeechRole) · [Data](https://huggingface.co/datasets/yuhui1038/SpeechRole-Eval) |
| VoiceAssistant-Eval  | 2025 | Spoken assistant quality and role consistency          | [Paper](https://arxiv.org/abs/2509.22651) | [Code](https://github.com/mathllm/VoiceAssistant-Eval) · [Data](https://huggingface.co/datasets/MathLLMs/VoiceAssistant-Eval) · [Project](https://mathllm.github.io/VoiceAssistantEval/) |
| VStyle               | 2025 | Voice-style instruction following                      | [Paper](https://arxiv.org/abs/2509.09716) | [Code](https://github.com/alibaba/vstyle) · [Data](https://huggingface.co/datasets/zhanjun/VStyle) · [Project](https://junzhan2000.github.io/VStyle.github.io/) |
| InteractionBench     | 2026 | Real-time voice interaction quality                    | [Paper](https://arxiv.org/abs/2611.02430) | [Code](https://github.com/avera-labs/InteractionBench) · [Project](https://avera-labs.github.io/InteractionBench/) |
| S2S-Arena            | 2026 | Pairwise speech-to-speech evaluation                   | [Paper](https://aclanthology.org/2026.acl-long.1615/) | [Code](https://github.com/FreedomIntelligence/S2S-Arena) · [Data](https://huggingface.co/datasets/FreedomIntelligence/S2S-Arena) · [Demo](https://huggingface.co/spaces/FreedomIntelligence/S2S-Arena) |
| ParaS2SBench         | 2026 | Paralinguistic speech generation                       | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/734b2e77222680728b9ce78c573eae1e-Abstract-Conference.html) | [Project](https://paras2sbench.github.io/) |

#### Agentic Voice-Agent Benchmarks Covered by the Current Survey

| Benchmark                                  | Year | Scope                                                | Resources |
|--------------------------------------------|-----:|------------------------------------------------------|-------------------------------------------|
| Cekura                                     | 2026 | Simulated phone-call voice-agent evaluation          | [Code](https://github.com/cekura-ai/cekura-bench) · [Data](https://huggingface.co/datasets/cekura/s2s-agent-bench) · [Project](https://benchmarks.cekura.ai/speech-to-speech) |
| Joi-Bench-Task                             | 2026 | Tool execution and spoken result delivery            | [Paper](https://arxiv.org/abs/2611.12118) |
| DuplexLedger                               | 2026 | Transactional memory in full-duplex agents           | [Paper](https://arxiv.org/abs/2610.27581) · [Code](https://github.com/lyx-researcher/DuplexLedger) · [Data](https://huggingface.co/datasets/dontdef/DuplexLedger) |
| APEX-Voice                                 | 2026 | Professional workflow completion                     | [Paper](https://arxiv.org/abs/2609.34973) · [Data](https://huggingface.co/datasets/puneetUMD/APEX-Voice) |
| MIVAS Bench                                | 2026 | Multi-agent voice-agent simulation                   | [Code](https://github.com/bluejay-ai-dev/mivas-bench) · [Data](https://huggingface.co/datasets/bluejay-labs/mivas-bench) |
| DuplexSpeechBench-IFEval                   | 2026 | Instruction following in full-duplex agents          | [Paper](https://arxiv.org/abs/2609.03423) · [Data](https://huggingface.co/datasets/puneetUMD/DSB-IFEval) · [Project](https://dsb-ifeval.github.io/) |
| DuplexSpeechBench-Document Grounding       | 2026 | Document grounding and hallucination                 | [Paper](https://arxiv.org/abs/2610.00316) · [Project](https://dsb-dg.github.io/index.html)|
| Artificial Analysis Speech Agent Arena     | 2026 | Live conversational preference and task success      | [Project](https://artificialanalysis.ai/speech-to-speech/arena) |
| DuplexWorld                                | 2026 | Application-world task execution                     | [Paper](https://arxiv.org/abs/2608.10716) |
| VAmoS Bench                                | 2026 | Stateful customer-support calls                      | [Paper](https://arxiv.org/abs/2607.27453) · [Code](https://github.com/veris-ai/riley-agent) |
| Artificial Analysis Speech-to-Speech Index | 2026 | Speech reasoning and agentic performance             | [Project](https://artificialanalysis.ai/methodology/speech-to-speech-benchmarking) |
| IHBench                                    | 2026 | Post-interruption recovery in workflows              | [Paper](https://arxiv.org/abs/2606.19595) · [Code](https://github.com/boson-ai/ihbench) · [Data](https://huggingface.co/datasets/bosonai/IHBench) |
| EVA-Bench                                  | 2026 | Multi-turn audio task accuracy                       | [Paper](https://arxiv.org/abs/2605.13841) · [Code](https://github.com/ServiceNow/eva) · [Data](https://huggingface.co/datasets/ServiceNow-AI/eva-bench) |
| Audio2Tool                                 | 2026 | Spoken tool calling across device domains            | [Paper](https://www.isca-archive.org/interspeech_2026/pahwa26_interspeech.html) · [Code](https://github.com/audio2tool/Audio2Tool) · [Data](https://huggingface.co/datasets/RVtech/Audio2Tool) · [Project](https://audio2tool.github.io/) |
| VoiceAgentBench                            | 2025 | Multilingual spoken tool calls and workflows         | [Paper](https://arxiv.org/abs/2510.07978) · [Code](https://github.com/ola-krutrim/VoiceAgentBench) · [Data](https://huggingface.co/datasets/krutrim-ai-labs/VoiceAgentBench) |
| MMedFD                                     | 2025 | Real-world Chinese clinical dialogue                 | [Paper](https://arxiv.org/abs/2509.19817) · [Code](https://github.com/Kinetics-JOJO/MMedFD) · [Data](https://huggingface.co/datasets/HanselZz/MMedFD) |
| HealthBench                                | 2025 | Health-related language-model performance and safety | [Paper](https://cdn.openai.com/pdf/bd7a39d5-9e9f-47b3-903c-8b847ca650c7/healthbench_paper.pdf) · [Code (simple-evals)](https://github.com/openai/simple-evals) · [Data](https://huggingface.co/datasets/openai/healthbench) · [Project](https://openai.com/zh-Hans-CN/index/healthbench/) |

### Training Resources

| Resource                 | Year | Scope                                | Resources | Notes                                            |
|--------------------------|-----:|--------------------------------------|--------------------------------------------------------------|--------------------------------------------------|
| TurnBench training audio | 2026 | Dyadic turn-taking                   | [Data](https://huggingface.co/datasets/otoearth/otoSpeech-full-duplex-turn-104h) · [Project](https://turnbench.sesame.com/) | 104 hours; access and license conditions apply   |
| WildTurn                 | 2026 | Action-annotated stereo conversation | [Paper](https://arxiv.org/abs/2608.28630) | Approx. 2,981 hours, as reported in the survey   |
| TPI-Train                | 2026 | Third-party interruption             | [Paper](https://aclanthology.org/2026.acl-long.1902/) · [Code](https://github.com/pleasedpenguin/tpi-va) · [Data](https://huggingface.co/datasets/PleasedPenguin/tpi-va-corpus) · [Project](https://tpi-va.github.io/) | Approx. 88K instances                            |
| When2Speak               | 2026 | Multi-party SPEAK / SILENT decisions | [Paper](https://arxiv.org/abs/2605.05626) · [Data](https://huggingface.co/datasets/duke-trust-lab/When2Speak) | 173K training and 217K total text-only decisions |
| RolePlayConv             | 2026 | Role-conditioned participation       | [Paper](https://www.isca-archive.org/interspeech_2026/mitra26_interspeech.html) | Large-scale synthetic speech; exact scale TBD    |
| StyleTalk                | 2024 | Style-conditioned spoken QA          | [Paper](https://aclanthology.org/2024.acl-long.358/) · [Data](https://github.com/DanielLin94144/StyleTalk) | 2,967 examples                                   |
| StressTest               | 2026 | Stress and prosody understanding     | [Paper](https://aclanthology.org/2026.findings-acl.64/) · [Code](https://github.com/slp-rl/StressTest) · [Data](https://huggingface.co/datasets/slprl/StressTest) | Approx. 17K stress pairs                         |
| Speechworthy             | 2024 | Listening preference                 | [Paper](https://aclanthology.org/2024.emnlp-main.595/) · [Code](https://github.com/amazon-science/SpeechworthyLLMs) | Approx. 20K preference pairs                     |

## Related Surveys

| **Name**                                                            | **Year** | **Venue**             | Resources |
|---------------------------------------------------------------------|----------|-----------------------|-----------|
| [Spoken Dialogue Technology](https://doi.org/10.1145/505282.505285) | 2002     | ACM Computing Surveys | [Paper](https://doi.org/10.1145/505282.505285) |
| [LLM Survey](https://arxiv.org/abs/2303.18223)                      | 2023     | arXiv                 | [Paper](https://arxiv.org/abs/2303.18223) · [Project](https://github.com/RUCAIBox/LLMSurvey) |
| [WavChat](https://arxiv.org/abs/2411.13577)                         | 2024     | arXiv                 | [Paper](https://arxiv.org/abs/2411.13577) · [Project](https://github.com/jishengpeng/WavChat) |
| [LALM Evaluation Survey](https://arxiv.org/abs/2505.15957)          | 2025     | arXiv                 | [Paper](https://arxiv.org/abs/2505.15957) · [Project](https://github.com/ckyang1124/LALM-Evaluation-Survey) |
| [SpeechLM Survey](https://aclanthology.org/2025.acl-long.682/)      | 2025     | ACL                   | [Paper](https://aclanthology.org/2025.acl-long.682/) · [Project](https://github.com/dreamtheater123/Awesome-SpeechLM-Survey) |

Please keep each entry under the subsection that matches the survey, and
describe the work in one factual sentence (no promotional wording).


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
