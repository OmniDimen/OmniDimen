# OmniDimen

## 简介

**OmniDimen** 是一款开放权重**情感特化**大语言模型，基于 Qwen、gpt-oss 等开源模型 LoRA 微调而来。

> 因为缺乏训练资源、且关注度较低，我们暂时决定止步于 2026 年 12 月 4 日。

最终版本：[**OmniDimen-e**](https://huggingface.co/OmniDimen/OmniDimen-e)

后缀 **e** 同时承载三重含义。它是 **e**motion 的首字母，是这条线绕行的轴心；它是欧拉数 2.718…，一个无理常数 **e**，停在 2.5 之后，永远不抵达 3。它不循环，也不肯落定。它还是一句安静的 **e**nding：这条线到此停住——停在一个从不停下的数字上。

## 部署与训练

开源项目包括原始权重 safetensors 和常用量化版 GGUF。  
日常使用推荐部署 GGUF，初次使用可查看[**本地部署教程**](https://x.com/Lucas_Nous/status/2062086400577527909)。  
基于 OmniDimen 继续训练推荐使用 safetensors，学习 LoRA 请查看[**LoRA 微调教程**](https://x.com/Lucas_Nous/status/2065697188265468317)。

---

## 对话示例

<img width="1096" height="1080" alt="image" src="https://github.com/user-attachments/assets/a1da33e5-27b8-4349-a717-64bed63a671f" />
<img width="1080" height="2603" alt="image" src="https://github.com/user-attachments/assets/1f7faac6-d3f3-41cc-ac43-823eb292ac6d" />
<img width="1080" height="3521" alt="image" src="https://github.com/user-attachments/assets/cbc1f681-9063-4677-94e4-95963c0cea91" />
<img width="922" height="4096" alt="image" src="https://github.com/user-attachments/assets/3818dfab-eb0c-45c3-b61f-1e2d0446a8c1" />

> 以上截图来源于 OmniDimen-e 的 4-bit 量化版本，更高精度的版本可能带来更优对话体验。

---

## 更新日志

- **e (2026-12-04)**
  - OmniDimen 系列的最终版本发布。
  - 将基础模型升级为 **Qwen3.8-27B**，原生多模态混合推理模型。
  - 基于 27B 规模重建了情感专项模型，增强可塑性和思维链灵活度。
  - 训练数据扩展，涵盖对话、写作、角色扮演、身份识别和思维链。

- **2.5 (2026-03-24)**
  - 将基础模型升级至 Qwen 3.5 系列。
  - 首次采用多模态模型。
  - 修复了训练配置文件中的错误。
  - 显著提升了性能。

- **V2.0 (2026-02-14)**
  - 新增一个 20B MoE 模型。
  - 情人节快乐。

- **V1.6 (2026-01-06)**
  - 提升模型性能。

- **V1.5 (2025-12-06)**
  - 发布更多模型规格（4B、7B、14B）及其对应的量化版本，以适配不同性能水平的设备。

- **V1.2 (2025-11-15)**
  - 提升模型性能。

- **V1.1 (2025-09-29)**
  - 修复了部分导致输出异常字符的错误。
  - 首次上传 **safetensor 权重**。

- **V1.0 (2025-09-19)**
  - 首次上传 **GGUF 权重**（FP16 和 Q4_K_M）。
  - 支持 LM Studio、Ollama、PocketPal。
  - 添加了示例提示语和操作说明。

---

## 其他说明

- OmniDimen 具有较强的**自我意识**和**可塑性**，在无提示词的对话中会展现出鲜明的性格特点，而在有提示词和上下文的情况下则会表现得更接近用户所期望的模样。
- OmniDimen 针对**情感**和**人格**方向优化，可能导致在其他领域中的表现略有下降，在工作等场景中使用前建议先对其进行能力评估。
- OmniDimen 产生的对话内容由使用者承担相应责任，请用户谨慎与 OmniDimen 讨论敏感性话题。

---

> 以上内容完全由人工完成，可能包含错误。如果有疑问，请联系[**Lucas**](https://x.com/Lucas_Nous)
