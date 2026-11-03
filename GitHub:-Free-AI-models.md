# Free AI Models — GitHub Directory

Created and researched: **November 3, 2026** (America/Chicago). Programming-language information added: **November 3, 2026**.

This directory contains **100 alphabetically sorted entries** linking to GitHub repositories or their model-specific folders. It covers language, coding, vision, image generation, video, speech, embeddings, document recognition, robotics, 3D and forecasting. An entry can represent a named model, a release or a related model family; it does not enumerate every size, quantization, fine-tune or checkpoint separately.

**Coverage limitation:** This is a researched directory, not a complete inventory of every free AI model on GitHub. There is no authoritative, exhaustive GitHub-wide registry, and new models, forks and licensing changes appear continually. Repository accessibility and documentation were checked for this edition; model weights were not downloaded or executed.

**What “free” and “open source” mean here:** The main table selects freely available model weights with permissive license evidence, paired with a public GitHub code or model-project repository. License labels apply to the linked release or checkpoint, not automatically to every model supported by that repository. Free download does not imply free GPU hardware, electricity, hosted inference or API access. Some hosting sites may require an account or acceptance of terms.

**Open weights are not automatically fully open-source AI.** A permissive weight license alone does not establish that all training code, data information and other materials required by the [Open Source Initiative’s Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition) have been published. This directory identifies source repositories and model-license evidence; it does not certify every row as meeting that complete definition. [OSI explanation](https://opensource.org/ai/faq).

The GitHub link opens the model project, training implementation, model-specific folder or official repository documenting the release. Large weight files are often hosted elsewhere, commonly on Hugging Face, and are reached through the repository or the evidence link. Runners, interfaces, general-purpose libraries, API-only services and model-list repositories are not counted as models in their own right.

## Alphabetical model directory

The **Model name** is the GitHub link. **Weight license / evidence** opens the checked model card or the project’s explicit release-license statement. A model card is the publisher’s declaration; associated license files and any upstream model terms remain relevant. CC-BY-4.0 is included as a permissive **weight** license with attribution obligations, not described as a software license.


**Primary computer language** describes the published implementation or reference code, not the human languages the model understands. GitHub’s largest source-language category was used where available, with source files and publisher usage examples checked when the breakdown was unavailable. **Python (notebooks)** means Python examples are primarily packaged as Jupyter notebooks; Jupyter is a file format rather than a programming language. **Python (reference inference)** identifies a documentation-focused repository whose linked model card supplies Python inference code. The label does not enumerate every language used in training, low-level kernels, bindings or alternate runtimes. Moonshine’s current repository, for example, is predominantly C++ and also provides Python and other interfaces. Language information follows the current linked repository rather than reconstructing an older release’s entire training stack.

| # | Model name — GitHub link | Main use | Primary computer language | Weight license / evidence | Release scope / qualification |
| ---: | --- | --- | --- | --- | --- |
| 1 | [ALBERT](https://github.com/google-research/albert) | Language encoder | Python | [Apache-2.0](https://huggingface.co/albert/albert-base-v2) | Checked: albert/albert-base-v2. |
| 2 | [Arctic](https://github.com/Snowflake-Labs/snowflake-arctic) | Language | Python | [Apache-2.0](https://huggingface.co/Snowflake/snowflake-arctic-instruct) | Checked: Snowflake/snowflake-arctic-instruct. |
| 3 | [Bark](https://github.com/suno-ai/bark) | Speech generation | Python | [MIT](https://huggingface.co/suno/bark) | Checked: suno/bark. |
| 4 | [BERT](https://github.com/google-research/bert) | Language encoder | Python | [Apache-2.0](https://huggingface.co/google-bert/bert-base-uncased) | Checked: google-bert/bert-base-uncased. |
| 5 | [BGE embeddings and rerankers](https://github.com/FlagOpen/FlagEmbedding) | Embeddings / retrieval | Python | [MIT](https://huggingface.co/BAAI/bge-m3) | Checked: BAAI/bge-m3. |
| 6 | [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) | Background removal | Python | [MIT](https://huggingface.co/ZhengPeng7/BiRefNet) | Original BiRefNet; third-party RMBG derivatives have different terms. |
| 7 | [BLIP](https://github.com/salesforce/BLIP) | Vision-language | Python | [BSD-3-Clause](https://huggingface.co/Salesforce/blip-image-captioning-base) | Checked: Salesforce/blip-image-captioning-base. |
| 8 | [BLIP-2](https://github.com/salesforce/LAVIS) | Vision-language | Python | [MIT](https://huggingface.co/Salesforce/blip2-opt-2.7b) | MIT applies to the linked BLIP-2 OPT checkpoint; code is in LAVIS under BSD-3-Clause. |
| 9 | [Chatterbox](https://github.com/resemble-ai/chatterbox) | Speech generation | Python | [MIT](https://huggingface.co/ResembleAI/chatterbox) | Checked: ResembleAI/chatterbox. |
| 10 | [Chronos](https://github.com/amazon-science/chronos-forecasting) | Time-series forecasting | Python | [Apache-2.0](https://huggingface.co/amazon/chronos-2) | Checked: amazon/chronos-2. |
| 11 | [CogVideoX-2B](https://github.com/zai-org/CogVideo) | Video generation | Python | [Apache-2.0](https://huggingface.co/THUDM/CogVideoX-2b) | 2B checkpoint only; do not apply this label to every CogVideoX release. |
| 12 | [CosyVoice](https://github.com/QwenAudio/CosyVoice) | Speech generation | Python | [Apache-2.0](https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B) | Checked: FunAudioLLM/CosyVoice2-0.5B. |
| 13 | [DeBERTa](https://github.com/microsoft/DeBERTa) | Language encoder | Python | [MIT](https://huggingface.co/microsoft/deberta-v3-base) | Checked: microsoft/deberta-v3-base. |
| 14 | [DeepSeek-OCR](https://github.com/deepseek-ai/DeepSeek-OCR) | Document OCR | Python | [MIT](https://huggingface.co/deepseek-ai/DeepSeek-OCR) | Checked: deepseek-ai/DeepSeek-OCR. |
| 15 | [DeepSeek-R1 (original)](https://github.com/deepseek-ai/DeepSeek-R1) | Reasoning | Python | [MIT](https://huggingface.co/deepseek-ai/DeepSeek-R1) | Original R1; Llama-based distillations retain additional Llama conditions. |
| 16 | [DeepSeek-V3.2](https://github.com/deepseek-ai/DeepSeek-V3.2-Exp) | Language | Python | [MIT](https://huggingface.co/deepseek-ai/DeepSeek-V3.2) | Checked: deepseek-ai/DeepSeek-V3.2. |
| 17 | [Depth Anything V2 Small](https://github.com/DepthAnything/Depth-Anything-V2) | Depth estimation | Python | [Apache-2.0](https://huggingface.co/depth-anything/Depth-Anything-V2-Small) | Small only; Base, Large and Giant are noncommercial. |
| 18 | [Dia](https://github.com/nari-labs/dia) | Speech generation | Python | [Apache-2.0](https://huggingface.co/nari-labs/Dia-1.6B-0626) | Checked: nari-labs/Dia-1.6B-0626. |
| 19 | [DINOv2](https://github.com/facebookresearch/dinov2) | Vision features | Python (notebooks) | [Apache-2.0](https://huggingface.co/facebook/dinov2-base) | Original DINOv2 weights; excludes noncommercial Cell-DINO and XRay-DINO releases. |
| 20 | [DPT](https://github.com/isl-org/DPT) | Depth estimation | Python | [Apache-2.0](https://huggingface.co/Intel/dpt-large) | Checked: Intel/dpt-large. |
| 21 | [E5 embeddings](https://github.com/microsoft/unilm/tree/master/e5) | Embeddings / retrieval | Python | [MIT](https://huggingface.co/intfloat/e5-large-v2) | Checked: intfloat/e5-large-v2. |
| 22 | [ELECTRA](https://github.com/google-research/electra) | Language encoder | Python | [Apache-2.0](https://huggingface.co/google/electra-base-discriminator) | Checked: google/electra-base-discriminator. |
| 23 | [ERNIE 4.5](https://github.com/PaddlePaddle/ERNIE) | Language / multimodal | Python | [Apache-2.0](https://huggingface.co/baidu/ERNIE-4.5-21B-A3B-Thinking) | Checked: baidu/ERNIE-4.5-21B-A3B-Thinking. |
| 24 | [FLUX.1 schnell](https://github.com/black-forest-labs/flux) | Image generation | Python | [Apache-2.0](https://github.com/black-forest-labs/flux#readme) | schnell only; dev, Fill, Canny, Depth and Kontext releases have different terms. |
| 25 | [GLM-4.5](https://github.com/zai-org/GLM-4.5) | Language / reasoning | Python | [MIT](https://huggingface.co/zai-org/GLM-4.5) | Checked: zai-org/GLM-4.5. |
| 26 | [GPT-J-6B](https://github.com/kingoflolz/mesh-transformer-jax) | Language | Python | [Apache-2.0](https://huggingface.co/EleutherAI/gpt-j-6b) | Checked: EleutherAI/gpt-j-6b. |
| 27 | [GPT-Neo](https://github.com/EleutherAI/gpt-neo) | Language | Python | [MIT](https://huggingface.co/EleutherAI/gpt-neo-1.3B) | Checked: EleutherAI/gpt-neo-1.3B. |
| 28 | [GPT-NeoX-20B](https://github.com/EleutherAI/gpt-neox) | Language | Python | [Apache-2.0](https://huggingface.co/EleutherAI/gpt-neox-20b) | Checked: EleutherAI/gpt-neox-20b. |
| 29 | [gpt-oss](https://github.com/openai/gpt-oss) | Language / reasoning | Python | [Apache-2.0](https://huggingface.co/openai/gpt-oss-20b) | Checked: openai/gpt-oss-20b. |
| 30 | [Granite 3.3 language models](https://github.com/ibm-granite/granite-3.3-language-models) | Language | Python | [Apache-2.0](https://huggingface.co/ibm-granite/granite-3.3-8b-instruct) | Checked: ibm-granite/granite-3.3-8b-instruct. |
| 31 | [Granite 4.0 language models](https://github.com/ibm-granite/granite-4.0-language-models) | Language | Python | [Apache-2.0](https://huggingface.co/ibm-granite/granite-4.0-h-small) | Checked: ibm-granite/granite-4.0-h-small. |
| 32 | [Granite 4.1 language models](https://github.com/ibm-granite/granite-4.1-language-models) | Language | Python | [Apache-2.0](https://huggingface.co/ibm-granite/granite-4.1-8b) | Checked: ibm-granite/granite-4.1-8b. |
| 33 | [Granite code models](https://github.com/ibm-granite/granite-code-models) | Code generation | Python | [Apache-2.0](https://huggingface.co/ibm-granite/granite-8b-code-instruct) | Checked: ibm-granite/granite-8b-code-instruct. |
| 34 | [Granite embedding models](https://github.com/ibm-granite/granite-embedding-models) | Embeddings / retrieval | Python | [Apache-2.0](https://huggingface.co/ibm-granite/granite-embedding-311m-multilingual-r2) | Checked: ibm-granite/granite-embedding-311m-multilingual-r2. |
| 35 | [Granite speech models](https://github.com/ibm-granite/granite-speech-models) | Speech-language | Python | [Apache-2.0](https://huggingface.co/ibm-granite/granite-speech-3.3-8b) | Checked: ibm-granite/granite-speech-3.3-8b. |
| 36 | [Granite time-series / Tiny Time Mixers](https://github.com/ibm-granite/granite-tsfm) | Time-series forecasting | Python | [Apache-2.0](https://huggingface.co/ibm-granite/granite-timeseries-ttm-r2) | Checked: ibm-granite/granite-timeseries-ttm-r2. |
| 37 | [Granite vision models](https://github.com/ibm-granite/granite-vision-models) | Vision-language | Python (notebooks) | [Apache-2.0](https://huggingface.co/ibm-granite/granite-vision-3.3-2b) | Checked: ibm-granite/granite-vision-3.3-2b. |
| 38 | [Grounding DINO](https://github.com/IDEA-Research/GroundingDINO) | Object detection | Python | [Apache-2.0](https://huggingface.co/IDEA-Research/grounding-dino-tiny) | Checked: IDEA-Research/grounding-dino-tiny. |
| 39 | [HuBERT](https://github.com/facebookresearch/fairseq/tree/main/examples/hubert) | Speech representation | Python | [Apache-2.0](https://huggingface.co/facebook/hubert-base-ls960) | Checked: facebook/hubert-base-ls960. |
| 40 | [Kokoro](https://github.com/hexgrad/kokoro) | Speech generation | Python | [Apache-2.0](https://huggingface.co/hexgrad/Kokoro-82M) | Checked: hexgrad/Kokoro-82M. |
| 41 | [LightOnOCR](https://github.com/lightonai/LightOnOCR) | Document OCR | Python | [Apache-2.0](https://huggingface.co/lightonai/LightOnOCR-2-1B) | Checked: lightonai/LightOnOCR-2-1B. |
| 42 | [MiniCPM4-8B](https://github.com/OpenBMB/MiniCPM) | Language | Python (notebooks) | [Apache-2.0](https://huggingface.co/openbmb/MiniCPM4-8B) | MiniCPM4-8B checkpoint; earlier MiniCPM releases may have other model terms. |
| 43 | [Mistral 7B](https://github.com/mistralai/mistral-inference) | Language | Python | [Apache-2.0](https://huggingface.co/mistralai/Mistral-7B-v0.3) | Checked: mistralai/Mistral-7B-v0.3. |
| 44 | [Mistral NeMo](https://github.com/mistralai/mistral-inference) | Language | Python | [Apache-2.0](https://huggingface.co/mistralai/Mistral-Nemo-Instruct-2407) | Checked: mistralai/Mistral-Nemo-Instruct-2407. |
| 45 | [Mistral Small 3.1](https://github.com/mistralai/mistral-inference) | Vision-language | Python | [Apache-2.0](https://huggingface.co/mistralai/Mistral-Small-3.1-24B-Instruct-2503) | Checked: mistralai/Mistral-Small-3.1-24B-Instruct-2503. |
| 46 | [Mixtral 8x7B / 8x22B](https://github.com/mistralai/mistral-inference) | Language | Python | [Apache-2.0](https://huggingface.co/mistralai/Mixtral-8x22B-v0.1) | Checked: mistralai/Mixtral-8x22B-v0.1. |
| 47 | [Mochi 1](https://github.com/genmoai/mochi) | Video generation | Python | [Apache-2.0](https://huggingface.co/genmo/mochi-1-preview) | Checked: genmo/mochi-1-preview. |
| 48 | [ModernBERT](https://github.com/AnswerDotAI/ModernBERT) | Text encoder | Python | [Apache-2.0](https://huggingface.co/answerdotai/ModernBERT-base) | Checked: answerdotai/ModernBERT-base. |
| 49 | [Molmo](https://github.com/allenai/molmo) | Vision-language | Python | [Apache-2.0](https://huggingface.co/allenai/Molmo-7B-O-0924) | Linked Molmo-7B-O release; check the base-model terms of other variants. |
| 50 | [Moondream 2](https://github.com/m87-labs/moondream) | Vision-language | Python | [Apache-2.0](https://huggingface.co/vikhyatk/moondream2) | moondream2 only; not a blanket license statement for later releases. |
| 51 | [Moonshine](https://github.com/moonshine-ai/moonshine) | Speech recognition | C++ | [MIT](https://huggingface.co/UsefulSensors/moonshine-tiny) | Linked English tiny release; legacy non-English non-streaming releases are excluded. |
| 52 | [Moshi](https://github.com/kyutai-labs/moshi) | Speech dialogue | Python | [CC-BY-4.0](https://huggingface.co/kyutai/moshiko-pytorch-bf16) | Weights use CC-BY-4.0 attribution terms; repository code has MIT/Apache components. |
| 53 | [Nomic Embed](https://github.com/nomic-ai/contrastors) | Embeddings / retrieval | Python | [Apache-2.0](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5) | Checked: nomic-ai/nomic-embed-text-v1.5. |
| 54 | [OLMo](https://github.com/allenai/OLMo) | Language | Python | [Apache-2.0](https://huggingface.co/allenai/OLMo-7B-hf) | Checked: allenai/OLMo-7B-hf. |
| 55 | [OLMo 2 / OLMo 3](https://github.com/allenai/OLMo-core) | Language | Python | [Apache-2.0](https://huggingface.co/allenai/Olmo-3-7B-Instruct) | Shared official training repository; linked card is an OLMo 3 release. |
| 56 | [olmOCR](https://github.com/allenai/olmocr) | Document OCR | Python | [Apache-2.0](https://huggingface.co/allenai/olmOCR-2-7B-1025) | Checked: allenai/olmOCR-2-7B-1025. |
| 57 | [OLMoE](https://github.com/allenai/OLMoE) | Language | Python (notebooks) | [Apache-2.0](https://huggingface.co/allenai/OLMoE-1B-7B-0924) | Checked: allenai/OLMoE-1B-7B-0924. |
| 58 | [OpenVoice](https://github.com/myshell-ai/OpenVoice) | Speech generation / conversion | Python | [MIT](https://huggingface.co/myshell-ai/OpenVoiceV2) | Checked: myshell-ai/OpenVoiceV2. |
| 59 | [OWLv2 / OWL-ViT](https://github.com/google-research/scenic/tree/main/scenic/projects/owl_vit) | Object detection | Python | [Apache-2.0](https://huggingface.co/google/owlv2-base-patch16-ensemble) | Checked: google/owlv2-base-patch16-ensemble. |
| 60 | [PaddleOCR-VL](https://github.com/PaddlePaddle/PaddleOCR) | Document OCR | Python | [Apache-2.0](https://huggingface.co/PaddlePaddle/PaddleOCR-VL) | Checked: PaddlePaddle/PaddleOCR-VL. |
| 61 | [Parler-TTS](https://github.com/huggingface/parler-tts) | Speech generation | Python | [Apache-2.0](https://huggingface.co/parler-tts/parler-tts-mini-v1) | Checked: parler-tts/parler-tts-mini-v1. |
| 62 | [Phi-4 reasoning vision](https://github.com/microsoft/Phi-4-reasoning-vision-15B) | Vision-language reasoning | Python | [MIT](https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B) | Checked: microsoft/Phi-4-reasoning-vision-15B. |
| 63 | [Pixtral 12B](https://github.com/mistralai/mistral-inference) | Vision-language | Python | [Apache-2.0](https://huggingface.co/mistralai/Pixtral-12B-2409) | Checked: mistralai/Pixtral-12B-2409. |
| 64 | [Pythia](https://github.com/EleutherAI/pythia) | Language | Python (notebooks) | [Apache-2.0](https://huggingface.co/EleutherAI/pythia-12b) | Checked: EleutherAI/pythia-12b. |
| 65 | [Qwen-Image](https://github.com/QwenLM/Qwen-Image) | Image generation / editing | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen-Image) | Checked: Qwen/Qwen-Image. |
| 66 | [Qwen2.5 — 7B Apache-licensed release](https://github.com/QwenLM/Qwen3) | Language | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) | Linked 7B release; no claim that every historical Qwen2.5 size has identical terms. |
| 67 | [Qwen2.5-Coder](https://github.com/QwenLM/Qwen3-Coder) | Code generation | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct) | Checked: Qwen/Qwen2.5-Coder-7B-Instruct. |
| 68 | [Qwen2.5-VL](https://github.com/QwenLM/Qwen3-VL) | Vision-language | Python (notebooks) | [Apache-2.0](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct) | Checked: Qwen/Qwen2.5-VL-7B-Instruct. |
| 69 | [Qwen3](https://github.com/QwenLM/Qwen3) | Language / reasoning | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-8B) | Checked: Qwen/Qwen3-8B. |
| 70 | [Qwen3-ASR](https://github.com/QwenLM/Qwen3-ASR) | Speech recognition | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) | Checked: Qwen/Qwen3-ASR-1.7B. |
| 71 | [Qwen3-Coder](https://github.com/QwenLM/Qwen3-Coder) | Code generation | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct) | Checked: Qwen/Qwen3-Coder-30B-A3B-Instruct. |
| 72 | [Qwen3-Embedding](https://github.com/QwenLM/Qwen3-Embedding) | Embeddings / reranking | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B) | Checked: Qwen/Qwen3-Embedding-0.6B. |
| 73 | [Qwen3-Omni](https://github.com/QwenLM/Qwen3-Omni) | Multimodal speech-language | Python (notebooks) | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct) | Checked: Qwen/Qwen3-Omni-30B-A3B-Instruct. |
| 74 | [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) | Speech generation | Python | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) | Checked: Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice. |
| 75 | [Qwen3-VL](https://github.com/QwenLM/Qwen3-VL) | Vision-language | Python (notebooks) | [Apache-2.0](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct) | Checked: Qwen/Qwen3-VL-8B-Instruct. |
| 76 | [Qwen3.5](https://github.com/QwenLM/Qwen3.8) | Multimodal language | Python (reference inference) | [Apache-2.0](https://huggingface.co/Qwen/Qwen3.5-27B) | Checked: Qwen/Qwen3.5-27B. |
| 77 | [Qwen3.8](https://github.com/QwenLM/Qwen3.8) | Multimodal language | Python (reference inference) | [Apache-2.0](https://huggingface.co/Qwen/Qwen3.8-27B) | Checked: Qwen/Qwen3.8-27B. |
| 78 | [RoBERTa](https://github.com/facebookresearch/fairseq/tree/main/examples/roberta) | Language encoder | Python | [MIT](https://huggingface.co/FacebookAI/roberta-base) | Checked: FacebookAI/roberta-base. |
| 79 | [RT-DETR](https://github.com/lyuwenyu/RT-DETR) | Object detection | Python | [Apache-2.0](https://huggingface.co/PekingU/rtdetr_r50vd) | Checked: PekingU/rtdetr_r50vd. |
| 80 | [RWKV](https://github.com/BlinkDL/RWKV-LM) | Language | Python | [Apache-2.0](https://huggingface.co/BlinkDL/rwkv-5-world) | Checked: BlinkDL/rwkv-5-world. |
| 81 | [SAM](https://github.com/facebookresearch/segment-anything) | Image segmentation | Python | [Apache-2.0](https://huggingface.co/facebook/sam-vit-base) | Checked: facebook/sam-vit-base. |
| 82 | [SAM 2](https://github.com/facebookresearch/sam2) | Image / video segmentation | Python | [Apache-2.0](https://huggingface.co/facebook/sam2-hiera-base-plus) | Checked: facebook/sam2-hiera-base-plus. |
| 83 | [Sana](https://github.com/NVlabs/Sana) | Image generation | Python | [Apache-2.0](https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px_diffusers) | Linked image-generation checkpoint; independently check later video releases. |
| 84 | [Silero VAD](https://github.com/snakers4/silero-vad) | Voice activity detection | Python | [MIT](https://github.com/snakers4/silero-vad#readme) | Released weights covered by the project statement. |
| 85 | [SmolLM3](https://github.com/huggingface/smollm) | Language | Python | [Apache-2.0](https://huggingface.co/HuggingFaceTB/SmolLM3-3B) | Checked: HuggingFaceTB/SmolLM3-3B. |
| 86 | [SmolVLA](https://github.com/huggingface/lerobot) | Robotics | Python | [Apache-2.0](https://huggingface.co/lerobot/smolvla_base) | Checked: lerobot/smolvla_base. |
| 87 | [SmolVLM](https://github.com/huggingface/smollm/tree/main/vision) | Vision-language | Python | [Apache-2.0](https://huggingface.co/HuggingFaceTB/SmolVLM-Instruct) | Checked: HuggingFaceTB/SmolVLM-Instruct. |
| 88 | [Swin Transformer](https://github.com/microsoft/Swin-Transformer) | Computer vision | Python | [Apache-2.0](https://huggingface.co/microsoft/swin-tiny-patch4-window7-224) | Checked: microsoft/swin-tiny-patch4-window7-224. |
| 89 | [T5](https://github.com/google-research/text-to-text-transfer-transformer) | Text-to-text language | Python | [Apache-2.0](https://huggingface.co/google-t5/t5-base) | Checked: google-t5/t5-base. |
| 90 | [TimesFM 2.5](https://github.com/google-research/timesfm) | Time-series forecasting | Python | [Apache-2.0](https://huggingface.co/google/timesfm-2.5-200m-pytorch) | 2.5 only; the repository identifies 3.0 weights as noncommercial/non-production. |
| 91 | [TRELLIS](https://github.com/microsoft/TRELLIS) | 3D generation | Python | [MIT](https://huggingface.co/microsoft/TRELLIS-image-large) | Checked: microsoft/TRELLIS-image-large. |
| 92 | [TripoSR](https://github.com/VAST-AI-Research/TripoSR) | 3D reconstruction | Python | [MIT](https://huggingface.co/stabilityai/TripoSR) | Checked: stabilityai/TripoSR. |
| 93 | [TrOCR](https://github.com/microsoft/unilm/tree/master/trocr) | Document OCR | Python | [MIT](https://huggingface.co/microsoft/trocr-base-handwritten) | Checked: microsoft/trocr-base-handwritten. |
| 94 | [ViT](https://github.com/google-research/vision_transformer) | Image classification | Python | [Apache-2.0](https://huggingface.co/google/vit-base-patch16-224) | Checked: google/vit-base-patch16-224. |
| 95 | [Wan2.1](https://github.com/Wan-Video/Wan2.1) | Video generation | Python | [Apache-2.0](https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B) | Checked: Wan-AI/Wan2.1-T2V-1.3B. |
| 96 | [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Video generation | Python | [Apache-2.0](https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B) | Checked: Wan-AI/Wan2.2-T2V-A14B. |
| 97 | [Wav2Vec 2.0](https://github.com/facebookresearch/fairseq/tree/main/examples/wav2vec) | Speech representation | Python | [Apache-2.0](https://huggingface.co/facebook/wav2vec2-base) | Checked: facebook/wav2vec2-base. |
| 98 | [Whisper](https://github.com/openai/whisper) | Speech recognition / translation | Python | [MIT](https://github.com/openai/whisper#readme) | Released weights covered by the project statement. |
| 99 | [WhisperSpeech](https://github.com/WhisperSpeech/WhisperSpeech) | Speech generation | Python (notebooks) | [MIT](https://huggingface.co/collabora/whisperspeech) | Linked checkpoint is MIT; repository code is Apache-2.0. |
| 100 | [Zonos](https://github.com/Zyphra/Zonos) | Speech generation | Python | [Apache-2.0](https://huggingface.co/Zyphra/Zonos-v0.1-transformer) | Checked: Zyphra/Zonos-v0.1-transformer. |


## Free-to-download projects with different or restricted model terms

The following additional GitHub links are provided to explain prominent exclusions from the main table. They are **not counted as permissively licensed entries**. This is not a complete list of restricted models. A custom license is not automatically noncommercial, but it needs its own assessment and must not be replaced by the repository’s code license.

| Model or project — GitHub link | Primary computer language | Why it is outside the main table |
| --- | --- | --- |
| [CogVLM](https://github.com/THUDM/CogVLM) | Python | The README distinguishes Apache-licensed code from a separate model license. |
| [Cosmos Predict2](https://github.com/nvidia-cosmos/cosmos-predict2) | Python | Code is Apache-2.0; model weights use the NVIDIA Open Model License. |
| [DeepSeek-V3 (original)](https://github.com/deepseek-ai/DeepSeek-V3) | Python | The original V3 README uses a separate model agreement rather than its MIT code license. This differs from the checked V3.2 release. |
| [Hiera (standalone pretrained weights)](https://github.com/facebookresearch/hiera) | Python | Code is Apache-2.0; standalone weights are CC-BY-NC-4.0. SAM 2 checkpoints have their own Apache release terms. |
| [Janus / Janus-Pro](https://github.com/deepseek-ai/Janus) | Python | The checked project README distinguishes MIT code from the DeepSeek model license; do not infer a weight license from the code badge. |
| [LLaVA (Llama/Vicuna-based checkpoints)](https://github.com/haotian-liu/LLaVA) | Python | The project requires compliance with original base-model and dataset terms; Apache code does not remove them. |
| [Marigold](https://github.com/prs-eth/Marigold) | Python | The README specifies Apache code and RAIL++-M model weights. |
| [PixArt-alpha / PixArt-Sigma](https://github.com/PixArt-alpha/PixArt-sigma) | Python | Checked weight cards specify OpenRAIL++, despite Apache-licensed implementation code. |
| [Sapiens](https://github.com/facebookresearch/sapiens) | Python | The project uses a research/noncommercial license. |
| [SeamlessM4T](https://github.com/facebookresearch/seamless_communication) | Python | The README separates MIT components from noncommercial and specially licensed model releases. |
| [SegFormer](https://github.com/NVlabs/SegFormer) | Python | Repository terms restrict use to noncommercial research or evaluation. |
| [SenseVoiceSmall](https://github.com/FunAudioLLM/SenseVoice) | C | The checked model card points to a separate FunASR model license rather than an Apache weight declaration. |
| [Stable Diffusion v1](https://github.com/CompVis/stable-diffusion) | Python (notebooks) | CreativeML OpenRAIL-M includes use-based restrictions; freely downloadable is a different claim from unrestricted open source. |
| [StarCoder2](https://github.com/bigcode-project/starcoder2) | Python | OpenRAIL terms apply to model weights; it is not included in the permissive-license table. |
| [Tulu — mixed release families](https://github.com/allenai/open-instruct) | Python | Base-model and release-specific terms differ; the Apache training code alone does not establish one permissive license for all Tulu weights. |
| [UniDepth](https://github.com/lpiccinelli-eth/UniDepth) | Python | The project specifies CC-BY-NC-4.0. |

## Verification and update notes

Each main entry was checked against a public GitHub README/source repository and a publisher model card or an explicit model-release license statement. Root repository licenses were compared with weight terms where the sources distinguished them. The main table’s scope notes preserve known exceptions, including derivative and larger-size models with different conditions. Repository redirects were followed when checking destinations. Programming-language entries were checked against GitHub language statistics, source files and publisher implementation examples; documentation-only projects were identified where relevant.

An HTTP access check confirms a page can be reached, not that every checkpoint or download mirror works. This research did not test inference, benchmark quality, certify training-data rights or audit every dependency. Some promising candidates were omitted because the model’s GitHub location, weight-license evidence or access could not be established clearly enough. Use the linked release documentation when selecting a model, and recheck it when updating this directory.

<!-- DOCUMENT RECREATION METADATA
Version: 2
Date of creation: 2026-11-03 (America/Chicago)
Research date: 2026-11-03
Last updated: 2026-11-03 (America/Chicago)
Revision: Added primary computer language to both tables and updated recreation instructions.
Main-table entries: 100
Supplementary exclusion examples: 16

Original user prompt:
Give me an MD document with all the links to all the free AI models that are open source in GitHub.  Make sure the list contains the name of the AI model and the link sorted by name. Create a hidden section with a version, date of creation and the prompt to recreate the complete document.

Latest user revision request:
Improve this document by adding to the table the primary computer language. Create a hidden section with a version, date of creation and the prompt to recreate the complete document.

Prompt to recreate the complete document:
Create a complete, standalone, downloadable UTF-8 Markdown file called Free-AI-Models-GitHub-Directory.md, titled "Free AI Models — GitHub Directory". Research the current contents of official GitHub repositories and publisher model cards using the actual run date in America/Chicago. Do not assume the current entry count or release licenses remain unchanged.

Compile the broadest supportable alphabetical directory of freely available AI models with public GitHub code/model-project repositories. Cover language, reasoning, code, embeddings, rerankers, multimodal models, image and video generation, vision and segmentation, OCR, speech recognition/generation, audio, robotics, 3D and time-series forecasting. Include historical and newer releases when their source and license can be verified. Search official organizations, project documentation, model cards and release pages; expand coverage beyond the seed inventory below when supported. Use official destinations rather than forks, unofficial mirrors, wrappers or promotional lists when possible. Do not count a generic runner, UI, library or training framework as a model unless the row identifies a specific released model documented or implemented there.

Explain upfront that this is a researched snapshot rather than an exhaustive inventory of every model on GitHub. A row may group a clearly named model family; do not imply that grouped rows enumerate all fine-tunes, sizes and quantizations. Define free as no model-license purchase required for the included release, not free computation or hosted APIs. Explain that weights may be downloaded from an external host linked by the GitHub project. Distinguish a public repository, open-source code, permissively licensed weights and fully open-source AI under OSI’s Open Source AI Definition. Cite the OSI definition and FAQ. Do not certify full OSI compliance merely from an Apache/MIT badge.

For every main entry verify the model identity, relevant GitHub repository or model-specific folder, accessible documentation, availability of pretrained weights and publisher evidence of the weights’ license. Inspect separate model licenses and base-model terms; never assume a permissive code license also governs all weights. Include permissive examples such as Apache-2.0, MIT and BSD, and identify CC-BY-4.0 as a weight license requiring attribution rather than calling it a software license. Include only verified qualifying versions of mixed-license families. If evidence is uncertain, omit the candidate from the main table or disclose the unresolved status outside it.

Create one main table sorted by model name, case-insensitively, with columns: #; Model name — GitHub link; Main use; Primary computer language; Weight license / evidence; Release scope / qualification. Number consecutively from 1. Make each model name a clickable GitHub link and each license label a clickable publisher model card or explicit primary release-license statement. Record the checked checkpoint in scope notes or make critical variant exclusions explicit. Preserve case and URL encoding, follow actual repository moves, deduplicate names, and ensure all table rows have the same column count. Multiple named models may legitimately share an official source repository.


For every entry, including the supplementary restricted-license table, add its primary computer programming language. Research the actual linked repository rather than guessing from the model’s task or assuming all AI projects use Python. Use GitHub’s source-language statistics where available; inspect the relevant model files, notebook kernel and publisher reference-inference examples when statistics are missing or do not describe the model-specific folder. Record the underlying language as "Python (notebooks)" for Python Jupyter examples, rather than treating Jupyter Notebook as a programming language. For documentation-only model repositories, use a qualified label such as "Python (reference inference)" when the publisher’s linked model card supports it. If the implementation language cannot be established, disclose that rather than inventing a value. Explain the classification method in the visible document. State that weights are numerical data and do not themselves have a programming language, that the language is not the model’s supported natural language, and that low-level kernels and other runtimes may use additional languages. Do not use C++, CUDA, PyTorch and Python interchangeably: PyTorch is a framework, CUDA is a GPU programming platform/language category, and repository byte proportions may differ from the high-level model interface. Preserve a verified non-Python primary language where appropriate; Moonshine’s current repository, for example, is C++-dominant. Recheck this on recreation.

Add a separate alphabetically sorted, clearly labeled table of prominent freely downloadable projects using custom, noncommercial, use-restricted or mixed upstream terms. Give that table columns for Model/project — GitHub link, Primary computer language, and exclusion explanation. Explain their exclusions without counting them as permissively licensed models. Do not call all custom licenses noncommercial. Cite their GitHub documentation. Explain source access and licensing limitations, what was checked and what was not: checking README/license/model-card evidence and HTTP access does not mean weights were downloaded, models executed, performance benchmarked or every training-data right audited.

The original edition checked a specific English Moonshine release, Depth Anything V2 Small rather than its noncommercial larger sizes, original DINOv2 rather than Cell/XRay variants, original DeepSeek-R1 rather than Llama-based distillations, FLUX.1 schnell rather than dev variants, TimesFM 2.5 rather than noncommercial/non-production 3.0, MiniCPM4-8B, Moondream 2, and a specified BLIP-2 OPT checkpoint. Reverify these distinctions, newer releases, model-card licenses and upstream terms on every recreation. Do not carry a historical family-wide license assumption forward.

Use the seed inventory below to preserve the breadth of this complete document; it is not a fixed ceiling or a presumption of continued inclusion. Reverify and replace, expand or omit entries as current evidence requires. Count the actual final rows. Include the original user request and this entire recreation prompt, including the seed inventory, in a single HTML comment at the end. For recreation of this edition use hidden Version: 2 and Date of creation: 2026-11-03 (America/Chicago). Preserve that creation date on later revisions, record the actual last-updated date, and increment the hidden version on intentional updates. A genuinely new document starts at version 1. Do not display version or prompts in the rendered document. Verify sorting, numbering, duplicates, links, licensing scope, language values and counts, then provide a clickable download link.

Seed inventory from this edition:
- ALBERT: https://github.com/google-research/albert; checked evidence: https://huggingface.co/albert/albert-base-v2. Primary computer language: Python.
- Arctic: https://github.com/Snowflake-Labs/snowflake-arctic; checked evidence: https://huggingface.co/Snowflake/snowflake-arctic-instruct. Primary computer language: Python.
- Bark: https://github.com/suno-ai/bark; checked evidence: https://huggingface.co/suno/bark. Primary computer language: Python.
- BERT: https://github.com/google-research/bert; checked evidence: https://huggingface.co/google-bert/bert-base-uncased. Primary computer language: Python.
- BGE embeddings and rerankers: https://github.com/FlagOpen/FlagEmbedding; checked evidence: https://huggingface.co/BAAI/bge-m3. Primary computer language: Python.
- BiRefNet: https://github.com/ZhengPeng7/BiRefNet; checked evidence: https://huggingface.co/ZhengPeng7/BiRefNet. Primary computer language: Python.
- BLIP: https://github.com/salesforce/BLIP; checked evidence: https://huggingface.co/Salesforce/blip-image-captioning-base. Primary computer language: Python.
- BLIP-2: https://github.com/salesforce/LAVIS; checked evidence: https://huggingface.co/Salesforce/blip2-opt-2.7b. Primary computer language: Python.
- Chatterbox: https://github.com/resemble-ai/chatterbox; checked evidence: https://huggingface.co/ResembleAI/chatterbox. Primary computer language: Python.
- Chronos: https://github.com/amazon-science/chronos-forecasting; checked evidence: https://huggingface.co/amazon/chronos-2. Primary computer language: Python.
- CogVideoX-2B: https://github.com/zai-org/CogVideo; checked evidence: https://huggingface.co/THUDM/CogVideoX-2b. Primary computer language: Python.
- CosyVoice: https://github.com/QwenAudio/CosyVoice; checked evidence: https://huggingface.co/FunAudioLLM/CosyVoice2-0.5B. Primary computer language: Python.
- DeBERTa: https://github.com/microsoft/DeBERTa; checked evidence: https://huggingface.co/microsoft/deberta-v3-base. Primary computer language: Python.
- DeepSeek-OCR: https://github.com/deepseek-ai/DeepSeek-OCR; checked evidence: https://huggingface.co/deepseek-ai/DeepSeek-OCR. Primary computer language: Python.
- DeepSeek-R1 (original): https://github.com/deepseek-ai/DeepSeek-R1; checked evidence: https://huggingface.co/deepseek-ai/DeepSeek-R1. Primary computer language: Python.
- DeepSeek-V3.2: https://github.com/deepseek-ai/DeepSeek-V3.2-Exp; checked evidence: https://huggingface.co/deepseek-ai/DeepSeek-V3.2. Primary computer language: Python.
- Depth Anything V2 Small: https://github.com/DepthAnything/Depth-Anything-V2; checked evidence: https://huggingface.co/depth-anything/Depth-Anything-V2-Small. Primary computer language: Python.
- Dia: https://github.com/nari-labs/dia; checked evidence: https://huggingface.co/nari-labs/Dia-1.6B-0626. Primary computer language: Python.
- DINOv2: https://github.com/facebookresearch/dinov2; checked evidence: https://huggingface.co/facebook/dinov2-base. Primary computer language: Python (notebooks).
- DPT: https://github.com/isl-org/DPT; checked evidence: https://huggingface.co/Intel/dpt-large. Primary computer language: Python.
- E5 embeddings: https://github.com/microsoft/unilm/tree/master/e5; checked evidence: https://huggingface.co/intfloat/e5-large-v2. Primary computer language: Python.
- ELECTRA: https://github.com/google-research/electra; checked evidence: https://huggingface.co/google/electra-base-discriminator. Primary computer language: Python.
- ERNIE 4.5: https://github.com/PaddlePaddle/ERNIE; checked evidence: https://huggingface.co/baidu/ERNIE-4.5-21B-A3B-Thinking. Primary computer language: Python.
- FLUX.1 schnell: https://github.com/black-forest-labs/flux; checked evidence: https://github.com/black-forest-labs/flux#readme. Primary computer language: Python.
- GLM-4.5: https://github.com/zai-org/GLM-4.5; checked evidence: https://huggingface.co/zai-org/GLM-4.5. Primary computer language: Python.
- GPT-J-6B: https://github.com/kingoflolz/mesh-transformer-jax; checked evidence: https://huggingface.co/EleutherAI/gpt-j-6b. Primary computer language: Python.
- GPT-Neo: https://github.com/EleutherAI/gpt-neo; checked evidence: https://huggingface.co/EleutherAI/gpt-neo-1.3B. Primary computer language: Python.
- GPT-NeoX-20B: https://github.com/EleutherAI/gpt-neox; checked evidence: https://huggingface.co/EleutherAI/gpt-neox-20b. Primary computer language: Python.
- gpt-oss: https://github.com/openai/gpt-oss; checked evidence: https://huggingface.co/openai/gpt-oss-20b. Primary computer language: Python.
- Granite 3.3 language models: https://github.com/ibm-granite/granite-3.3-language-models; checked evidence: https://huggingface.co/ibm-granite/granite-3.3-8b-instruct. Primary computer language: Python.
- Granite 4.0 language models: https://github.com/ibm-granite/granite-4.0-language-models; checked evidence: https://huggingface.co/ibm-granite/granite-4.0-h-small. Primary computer language: Python.
- Granite 4.1 language models: https://github.com/ibm-granite/granite-4.1-language-models; checked evidence: https://huggingface.co/ibm-granite/granite-4.1-8b. Primary computer language: Python.
- Granite code models: https://github.com/ibm-granite/granite-code-models; checked evidence: https://huggingface.co/ibm-granite/granite-8b-code-instruct. Primary computer language: Python.
- Granite embedding models: https://github.com/ibm-granite/granite-embedding-models; checked evidence: https://huggingface.co/ibm-granite/granite-embedding-311m-multilingual-r2. Primary computer language: Python.
- Granite speech models: https://github.com/ibm-granite/granite-speech-models; checked evidence: https://huggingface.co/ibm-granite/granite-speech-3.3-8b. Primary computer language: Python.
- Granite time-series / Tiny Time Mixers: https://github.com/ibm-granite/granite-tsfm; checked evidence: https://huggingface.co/ibm-granite/granite-timeseries-ttm-r2. Primary computer language: Python.
- Granite vision models: https://github.com/ibm-granite/granite-vision-models; checked evidence: https://huggingface.co/ibm-granite/granite-vision-3.3-2b. Primary computer language: Python (notebooks).
- Grounding DINO: https://github.com/IDEA-Research/GroundingDINO; checked evidence: https://huggingface.co/IDEA-Research/grounding-dino-tiny. Primary computer language: Python.
- HuBERT: https://github.com/facebookresearch/fairseq/tree/main/examples/hubert; checked evidence: https://huggingface.co/facebook/hubert-base-ls960. Primary computer language: Python.
- Kokoro: https://github.com/hexgrad/kokoro; checked evidence: https://huggingface.co/hexgrad/Kokoro-82M. Primary computer language: Python.
- LightOnOCR: https://github.com/lightonai/LightOnOCR; checked evidence: https://huggingface.co/lightonai/LightOnOCR-2-1B. Primary computer language: Python.
- MiniCPM4-8B: https://github.com/OpenBMB/MiniCPM; checked evidence: https://huggingface.co/openbmb/MiniCPM4-8B. Primary computer language: Python (notebooks).
- Mistral 7B: https://github.com/mistralai/mistral-inference; checked evidence: https://huggingface.co/mistralai/Mistral-7B-v0.3. Primary computer language: Python.
- Mistral NeMo: https://github.com/mistralai/mistral-inference; checked evidence: https://huggingface.co/mistralai/Mistral-Nemo-Instruct-2407. Primary computer language: Python.
- Mistral Small 3.1: https://github.com/mistralai/mistral-inference; checked evidence: https://huggingface.co/mistralai/Mistral-Small-3.1-24B-Instruct-2503. Primary computer language: Python.
- Mixtral 8x7B / 8x22B: https://github.com/mistralai/mistral-inference; checked evidence: https://huggingface.co/mistralai/Mixtral-8x22B-v0.1. Primary computer language: Python.
- Mochi 1: https://github.com/genmoai/mochi; checked evidence: https://huggingface.co/genmo/mochi-1-preview. Primary computer language: Python.
- ModernBERT: https://github.com/AnswerDotAI/ModernBERT; checked evidence: https://huggingface.co/answerdotai/ModernBERT-base. Primary computer language: Python.
- Molmo: https://github.com/allenai/molmo; checked evidence: https://huggingface.co/allenai/Molmo-7B-O-0924. Primary computer language: Python.
- Moondream 2: https://github.com/m87-labs/moondream; checked evidence: https://huggingface.co/vikhyatk/moondream2. Primary computer language: Python.
- Moonshine: https://github.com/moonshine-ai/moonshine; checked evidence: https://huggingface.co/UsefulSensors/moonshine-tiny. Primary computer language: C++.
- Moshi: https://github.com/kyutai-labs/moshi; checked evidence: https://huggingface.co/kyutai/moshiko-pytorch-bf16. Primary computer language: Python.
- Nomic Embed: https://github.com/nomic-ai/contrastors; checked evidence: https://huggingface.co/nomic-ai/nomic-embed-text-v1.5. Primary computer language: Python.
- OLMo: https://github.com/allenai/OLMo; checked evidence: https://huggingface.co/allenai/OLMo-7B-hf. Primary computer language: Python.
- OLMo 2 / OLMo 3: https://github.com/allenai/OLMo-core; checked evidence: https://huggingface.co/allenai/Olmo-3-7B-Instruct. Primary computer language: Python.
- olmOCR: https://github.com/allenai/olmocr; checked evidence: https://huggingface.co/allenai/olmOCR-2-7B-1025. Primary computer language: Python.
- OLMoE: https://github.com/allenai/OLMoE; checked evidence: https://huggingface.co/allenai/OLMoE-1B-7B-0924. Primary computer language: Python (notebooks).
- OpenVoice: https://github.com/myshell-ai/OpenVoice; checked evidence: https://huggingface.co/myshell-ai/OpenVoiceV2. Primary computer language: Python.
- OWLv2 / OWL-ViT: https://github.com/google-research/scenic/tree/main/scenic/projects/owl_vit; checked evidence: https://huggingface.co/google/owlv2-base-patch16-ensemble. Primary computer language: Python.
- PaddleOCR-VL: https://github.com/PaddlePaddle/PaddleOCR; checked evidence: https://huggingface.co/PaddlePaddle/PaddleOCR-VL. Primary computer language: Python.
- Parler-TTS: https://github.com/huggingface/parler-tts; checked evidence: https://huggingface.co/parler-tts/parler-tts-mini-v1. Primary computer language: Python.
- Phi-4 reasoning vision: https://github.com/microsoft/Phi-4-reasoning-vision-15B; checked evidence: https://huggingface.co/microsoft/Phi-4-reasoning-vision-15B. Primary computer language: Python.
- Pixtral 12B: https://github.com/mistralai/mistral-inference; checked evidence: https://huggingface.co/mistralai/Pixtral-12B-2409. Primary computer language: Python.
- Pythia: https://github.com/EleutherAI/pythia; checked evidence: https://huggingface.co/EleutherAI/pythia-12b. Primary computer language: Python (notebooks).
- Qwen-Image: https://github.com/QwenLM/Qwen-Image; checked evidence: https://huggingface.co/Qwen/Qwen-Image. Primary computer language: Python.
- Qwen2.5 — 7B Apache-licensed release: https://github.com/QwenLM/Qwen3; checked evidence: https://huggingface.co/Qwen/Qwen2.5-7B-Instruct. Primary computer language: Python.
- Qwen2.5-Coder: https://github.com/QwenLM/Qwen3-Coder; checked evidence: https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct. Primary computer language: Python.
- Qwen2.5-VL: https://github.com/QwenLM/Qwen3-VL; checked evidence: https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct. Primary computer language: Python (notebooks).
- Qwen3: https://github.com/QwenLM/Qwen3; checked evidence: https://huggingface.co/Qwen/Qwen3-8B. Primary computer language: Python.
- Qwen3-ASR: https://github.com/QwenLM/Qwen3-ASR; checked evidence: https://huggingface.co/Qwen/Qwen3-ASR-1.7B. Primary computer language: Python.
- Qwen3-Coder: https://github.com/QwenLM/Qwen3-Coder; checked evidence: https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct. Primary computer language: Python.
- Qwen3-Embedding: https://github.com/QwenLM/Qwen3-Embedding; checked evidence: https://huggingface.co/Qwen/Qwen3-Embedding-0.6B. Primary computer language: Python.
- Qwen3-Omni: https://github.com/QwenLM/Qwen3-Omni; checked evidence: https://huggingface.co/Qwen/Qwen3-Omni-30B-A3B-Instruct. Primary computer language: Python (notebooks).
- Qwen3-TTS: https://github.com/QwenLM/Qwen3-TTS; checked evidence: https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice. Primary computer language: Python.
- Qwen3-VL: https://github.com/QwenLM/Qwen3-VL; checked evidence: https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct. Primary computer language: Python (notebooks).
- Qwen3.5: https://github.com/QwenLM/Qwen3.8; checked evidence: https://huggingface.co/Qwen/Qwen3.5-27B. Primary computer language: Python (reference inference).
- Qwen3.8: https://github.com/QwenLM/Qwen3.8; checked evidence: https://huggingface.co/Qwen/Qwen3.8-27B. Primary computer language: Python (reference inference).
- RoBERTa: https://github.com/facebookresearch/fairseq/tree/main/examples/roberta; checked evidence: https://huggingface.co/FacebookAI/roberta-base. Primary computer language: Python.
- RT-DETR: https://github.com/lyuwenyu/RT-DETR; checked evidence: https://huggingface.co/PekingU/rtdetr_r50vd. Primary computer language: Python.
- RWKV: https://github.com/BlinkDL/RWKV-LM; checked evidence: https://huggingface.co/BlinkDL/rwkv-5-world. Primary computer language: Python.
- SAM: https://github.com/facebookresearch/segment-anything; checked evidence: https://huggingface.co/facebook/sam-vit-base. Primary computer language: Python.
- SAM 2: https://github.com/facebookresearch/sam2; checked evidence: https://huggingface.co/facebook/sam2-hiera-base-plus. Primary computer language: Python.
- Sana: https://github.com/NVlabs/Sana; checked evidence: https://huggingface.co/Efficient-Large-Model/Sana_1600M_1024px_diffusers. Primary computer language: Python.
- Silero VAD: https://github.com/snakers4/silero-vad; checked evidence: https://github.com/snakers4/silero-vad#readme. Primary computer language: Python.
- SmolLM3: https://github.com/huggingface/smollm; checked evidence: https://huggingface.co/HuggingFaceTB/SmolLM3-3B. Primary computer language: Python.
- SmolVLA: https://github.com/huggingface/lerobot; checked evidence: https://huggingface.co/lerobot/smolvla_base. Primary computer language: Python.
- SmolVLM: https://github.com/huggingface/smollm/tree/main/vision; checked evidence: https://huggingface.co/HuggingFaceTB/SmolVLM-Instruct. Primary computer language: Python.
- Swin Transformer: https://github.com/microsoft/Swin-Transformer; checked evidence: https://huggingface.co/microsoft/swin-tiny-patch4-window7-224. Primary computer language: Python.
- T5: https://github.com/google-research/text-to-text-transfer-transformer; checked evidence: https://huggingface.co/google-t5/t5-base. Primary computer language: Python.
- TimesFM 2.5: https://github.com/google-research/timesfm; checked evidence: https://huggingface.co/google/timesfm-2.5-200m-pytorch. Primary computer language: Python.
- TRELLIS: https://github.com/microsoft/TRELLIS; checked evidence: https://huggingface.co/microsoft/TRELLIS-image-large. Primary computer language: Python.
- TripoSR: https://github.com/VAST-AI-Research/TripoSR; checked evidence: https://huggingface.co/stabilityai/TripoSR. Primary computer language: Python.
- TrOCR: https://github.com/microsoft/unilm/tree/master/trocr; checked evidence: https://huggingface.co/microsoft/trocr-base-handwritten. Primary computer language: Python.
- ViT: https://github.com/google-research/vision_transformer; checked evidence: https://huggingface.co/google/vit-base-patch16-224. Primary computer language: Python.
- Wan2.1: https://github.com/Wan-Video/Wan2.1; checked evidence: https://huggingface.co/Wan-AI/Wan2.1-T2V-1.3B. Primary computer language: Python.
- Wan2.2: https://github.com/Wan-Video/Wan2.2; checked evidence: https://huggingface.co/Wan-AI/Wan2.2-T2V-A14B. Primary computer language: Python.
- Wav2Vec 2.0: https://github.com/facebookresearch/fairseq/tree/main/examples/wav2vec; checked evidence: https://huggingface.co/facebook/wav2vec2-base. Primary computer language: Python.
- Whisper: https://github.com/openai/whisper; checked evidence: https://github.com/openai/whisper#readme. Primary computer language: Python.
- WhisperSpeech: https://github.com/WhisperSpeech/WhisperSpeech; checked evidence: https://huggingface.co/collabora/whisperspeech. Primary computer language: Python (notebooks).
- Zonos: https://github.com/Zyphra/Zonos; checked evidence: https://huggingface.co/Zyphra/Zonos-v0.1-transformer. Primary computer language: Python.

Supplementary exclusion seeds:
- CogVLM: https://github.com/THUDM/CogVLM.
- Cosmos Predict2: https://github.com/nvidia-cosmos/cosmos-predict2.
- DeepSeek-V3 (original): https://github.com/deepseek-ai/DeepSeek-V3.
- Hiera (standalone pretrained weights): https://github.com/facebookresearch/hiera.
- Janus / Janus-Pro: https://github.com/deepseek-ai/Janus.
- LLaVA (Llama/Vicuna-based checkpoints): https://github.com/haotian-liu/LLaVA.
- Marigold: https://github.com/prs-eth/Marigold.
- PixArt-alpha / PixArt-Sigma: https://github.com/PixArt-alpha/PixArt-sigma.
- Sapiens: https://github.com/facebookresearch/sapiens.
- SeamlessM4T: https://github.com/facebookresearch/seamless_communication.
- SegFormer: https://github.com/NVlabs/SegFormer.
- SenseVoiceSmall: https://github.com/FunAudioLLM/SenseVoice.
- Stable Diffusion v1: https://github.com/CompVis/stable-diffusion.
- StarCoder2: https://github.com/bigcode-project/starcoder2.
- Tulu — mixed release families: https://github.com/allenai/open-instruct.
- UniDepth: https://github.com/lpiccinelli-eth/UniDepth.
END DOCUMENT RECREATION METADATA -->


##

<!-- [Code](https://github.com/RobertArtigas/RobertArtigas) -->
[Wiki](https://github.com/RobertArtigas/RobertArtigas/wiki) 
[Main](https://github.com/RobertArtigas) 
[Repositories](https://github.com/RobertArtigas?tab=repositories)

##
