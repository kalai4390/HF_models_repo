# Hugging Face Models

Welcome to the GitHub repository showcasing my fine-tuned and quantized models available on [Hugging Face](https://huggingface.co/kalai4390)! This repository serves as a centralized hub to explore my work in AI/ML, focusing on text generation, multimodal processing, and conversational models optimized for diverse deployment scenarios.

## Overview

I specialize in building and optimizing models with advanced techniques like QAT (Quantization-Aware Training), GGUF/VLLM formats, and GRPO/GSPO Reinforcement Learning. My portfolio includes improvements for Gemma, Qwen, and Orpheus model families geared towards mobile actions, multimodal conversations, and efficient text generation.

## Models Portfolio

### 1. **Qwen Models**
- 🔗 **[Qwen3_0.6B_QAT_phonedeployment](https://huggingface.co/kalai4390/Qwen3_0.6B_QAT_phonedeployment)**
  - *Description*: Optimized Qwen3 (0.6B) model using Quantization-Aware Training, designed specifically for efficient phone deployment.
- 🔗 **[Qwen2.5_vision_RL_GSPO_GRPO-finetuned_QuantizedGGUF](https://huggingface.co/kalai4390/Qwen2.5_vision_RL_GSPO_GRPO-finetuned_QuantizedGGUF)** (8B)
  - *Description*: Quantized GGUF version of the vision-language Qwen 2.5 (8B) model, fine-tuned using Reinforcement Learning (GSPO/GRPO).
- 🔗 **[Qwen2.5_vision_RL_GSPO_GRPO_finetuned](https://huggingface.co/kalai4390/Qwen2.5_vision_RL_GSPO_GRPO_finetuned)** (Image-Text-to-Text | 8B)
  - *Description*: Full fine-tuned multimodal (Image-Text-to-Text) version incorporating GSPO and GRPO RL techniques.
- 🔗 **[Qwen3_GRPO_Quantized](https://huggingface.co/kalai4390/Qwen3_GRPO_Quantized)** (4B)
  - *Description*: Quantized 4B Qwen3 model enhanced with GRPO.
- 🔗 **[Qwen3_GRPO](https://huggingface.co/kalai4390/Qwen3_GRPO)** (Text Generation | 4B)
  - *Description*: Standard 4B GRPO-enhanced text generation model.

### 2. **Gemma Models (Function Calling & Multimodal)**
- 🔗 **[Gemma3N_4B_finetuned_Q8GGUF_conversation](https://huggingface.co/kalai4390/Gemma3N_4B_finetuned_Q8GGUF_conversation)** (7B)
  - *Description*: Q8 GGUF quantized Gemma3N model optimized for conversational AI.
- 🔗 **[Gemma3N_4B_Multimodal_finetuned_F16VLLM_conversation](https://huggingface.co/kalai4390/Gemma3N_4B_Multimodal_finetuned_F16VLLM_conversation)** (Image-Text-to-Text | 8B)
  - *Description*: F16 VLLM format Gemma3N model strictly fine-tuned for multimodal interactions.
- 🔗 **[FunctionGemma_Q8_270M_finetuned_GGUF_MobileActionsdataset](https://huggingface.co/kalai4390/FunctionGemma_Q8_270M_finetuned_GGUF_MobileActionsdataset)** (0.3B)
  - *Description*: Highly-efficient 270M Gemma model fine-tuned on mobile action datasets for function calling and provided as a Q8 GGUF format.
- 🔗 **[FunctionGemma_270M_finetuned_VLLM_MobileActionsdataset](https://huggingface.co/kalai4390/FunctionGemma_270M_finetuned_VLLM_MobileActionsdataset)** (Text Generation | 0.3B)
  - *Description*: VLLM format of the same 270M parameter Gemma trained on Mobile Actions.

### 3. **Orpheus Models**
- 🔗 **[Orpheus_3B_Quantized](https://huggingface.co/kalai4390/Orpheus_3B_Quantized)** (Text Generation | 3B)
  - *Description*: Efficiently quantized 3B text generation model.
- 🔗 **[Orpheus_3B_LoRA_adapters](https://huggingface.co/kalai4390/Orpheus_3B_LoRA_adapters)**
  - *Description*: Separate LoRA adapters to seamlessly integrate targeted capabilities to the Orpheus 3B base.

## Usage

For instructions on how to run these models, download weights, or setup inference engines (like `vLLM` or `llama.cpp` for GGUF), please check out the individual repository cards on my [Hugging Face profile](https://huggingface.co/kalai4390).

---

*Feel free to star this repository or follow me on Hugging Face to stay updated with my latest model releases!*
