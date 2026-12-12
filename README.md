# Awesome-Image-Text-LVLM-Hallucination

A paper and code index for hallucination in image–text large vision–language models (LVLMs). The scope is limited to papers published at CCF A or B conferences.

The **Date** column shows `YYYY-MM (YYYY-MM)`: formal proceedings publication month, followed by the first publicly available version (e.g., arXiv v1). Entries are sorted by the formal publication month (newest first), then by CCF rank (A before B). **Venue** includes the conference edition year. CCF ranks follow the [CCF 2026 catalogue](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml).

Paper titles link to the proceedings. **Models** lists the evaluated LVLMs or representative models for large benchmarks. **Code** links to official implementations when available. **Training-Free** means the paper's listed method does not require additional training; for analysis-only work it refers to the procedure being indexed.

## Contents

- [Hallucination Induction and Analysis](#hallucination-induction-and-analysis)
- [Hallucination Mitigation and Defense](#hallucination-mitigation-and-defense)
- [Hallucination Detection](#hallucination-detection)
- [Benchmarks](#benchmarks)

## Hallucination Induction and Analysis

| Title | Models | Datasets | Training-Free | Venue | Date | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [Mechanisms of Prompt-Induced Hallucination in Vision–Language Models](https://aclanthology.org/2026.acl-long.1941/) | LLaVA-OneVision-7B, Qwen2-VL-7B, Janus-Pro-7B | CountBench | Yes (analysis) | ACL 2026 | 2026-07 (2026-01) | [GitHub](https://github.com/michalg04/prompt-induced_hallucinations) |
| [Why LVLMs Are More Prone to Hallucinations in Longer Responses: The Role of Context](https://openaccess.thecvf.com/content/ICCV2025/html/Zheng_Why_LVLMs_Are_More_Prone_to_Hallucinations_in_Longer_Responses_ICCV_2025_paper.html) | LLaVA-1.5-7B, Qwen-VL-Chat, MiniGPT-4, Qwen2-VL-7B, Janus-Pro-7B | MS COCO (CHAIR), AMBER, POPE | Yes | ICCV 2025 | 2025-10 (2025-10) | [GitHub](https://github.com/SooLab/HalTrapper) |
| [The Instinctive Bias: Spurious Images lead to Illusion in MLLMs](https://aclanthology.org/2024.emnlp-main.904/) | LLaVA-1.5, MiniGPT-4, mPLUG-Owl2, Qwen-VL, Idefics, GPT-4V, InstructBLIP, CogVLM | CorrelationQA | Yes (analysis) | EMNLP 2024 | 2024-11 (2024-02) | [GitHub](https://github.com/MasaiahHan/CorrelationQA) |

[Back to contents](#contents)

## Hallucination Mitigation and Defense

| Title | Models | Datasets | Training-Free | Venue | Date | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [KVSmooth: Mitigating Hallucination in Multi-modal Large Language Models through Key-Value Smoothing](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_KVSmooth_Mitigating_Hallucination_in_Multi-modal_Large_Language_Models_through_Key-Value_CVPR_2026_paper.html) | LLaVA-1.5, MiniGPT-4, InstructBLIP | MS COCO (CHAIR), OPOPE, AMBER, Object HalBench | Yes | CVPR 2026 | 2026-06 (2026-02) | — |
| [Residual Decoding: Mitigating Hallucinations in Large Vision-Language Models via History-Aware Residual Guidance](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Residual_Decoding_Mitigating_Hallucinations_in_Large_Vision-Language_Models_via_History-Aware_CVPR_2026_paper.html) | LLaVA-1.5-7B, Qwen2.5-VL-7B-Instruct, InstructBLIP (Vicuna-7B) | POPE, MS COCO (CHAIR), HallusionBench, MME, MMBench, MMVP, ScienceQA, MMStar, MM-Vet, SEEDBench2 Plus, LLaVA-Bench | Yes | CVPR 2026 | 2026-06 (2026-02) | — |
| [HulluEdit: Single-Pass Evidence-Consistent Subspace Editing for Mitigating Hallucinations in Large Vision-Language Models](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_HulluEdit_Single-Pass_Evidence-Consistent_Subspace_Editing_for_Mitigating_Hallucinations_in_Large_CVPR_2026_paper.html) | LLaVA-1.5 (7B/13B), MiniGPT-4, mPLUG-Owl2, Qwen-VL-Chat-7B | POPE, MS COCO (CHAIR) | Yes (online SVD) | CVPR 2026 | 2026-06 (2026-02) | [GitHub](https://github.com/VioAgnes/HulluEdit) |
| [One Token, Two Fates: A Unified Framework via Vision Token Manipulation Against MLLMs Hallucination](https://openaccess.thecvf.com/content/CVPR2026/html/Fa_One_Token_Two_Fates_A_Unified_Framework_via_Vision_Token_CVPR_2026_paper.html) | LLaVA-1.5, Shikra, MiniGPT-4, InstructBLIP | POPE (MS COCO, A-OKVQA, GQA), MS COCO (CHAIR), MMHal-Bench, MME | Yes | CVPR 2026 | 2026-06 (2026-03) | [GitHub](https://github.com/Fazhan-cs/OTT) |
| [Nullu: Mitigating Object Hallucinations in Large Vision-Language Models via HalluSpace Projection](https://openaccess.thecvf.com/content/CVPR2025/html/Yang_Nullu_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_via_HalluSpace_CVPR_2025_paper.html) | LLaVA-1.5, MiniGPT-4, mPLUG-Owl2 | MS COCO (CHAIR), POPE/OPOPE, MME, LLaVA-Bench | Yes (offline SVD) | CVPR 2025 | 2025-06 (2024-12) | [GitHub](https://github.com/Ziwei-Zheng/Nullu) |
| [Octopus: Alleviating Hallucination via Dynamic Contrastive Decoding](https://openaccess.thecvf.com/content/CVPR2025/html/Suo_Octopus_Alleviating_Hallucination_via_Dynamic_Contrastive_Decoding_CVPR_2025_paper.html) | LLaVA-1.5-7B, InstructBLIP | AMBER, Object-HalBench, MMHalBench, POPE | No (learned router) | CVPR 2025 | 2025-06 (2025-03) | [GitHub](https://github.com/LijunZhang01/Octopus) |
| [Antidote: A Unified Framework for Mitigating LVLM Hallucinations in Counterfactual Presupposition and Object Perception](https://openaccess.thecvf.com/content/CVPR2025/html/Wu_Antidote_A_Unified_Framework_for_Mitigating_LVLM_Hallucinations_in_Counterfactual_CVPR_2025_paper.html) | LLaVA-1.5 (7B/13B) | CP-Bench, POPE, MS COCO (CHAIR), SHR, ScienceQA, MMBench, MM-Vet, LLaVA-Wild | No (preference optimization) | CVPR 2025 | 2025-06 (2025-04) | [GitHub](https://github.com/Wu0409/Antidote) |
| [DAMRO: Dive into the Attention Mechanism of LVLM to Reduce Object Hallucination](https://aclanthology.org/2024.emnlp-main.439/) | LLaVA-1.5-7B, LLaVA-NeXT-7B, InstructBLIP-7B | MS COCO (CHAIR), POPE, MME | Yes | EMNLP 2024 | 2024-11 (2024-10) | [GitHub](https://github.com/coder-gx/DAMRO) |
| [HALC: Object Hallucination Reduction via Adaptive Focal-Contrast Decoding](https://proceedings.mlr.press/v235/chen24bi.html) | MiniGPT-4 v2, LLaVA-1.5, mPLUG-Owl2 | MS COCO (CHAIR, POPE/OPOPE), MME | Yes | ICML 2024 | 2024-07 (2024-03) | [GitHub](https://github.com/BillChan226/HALC) |
| [Mitigating Object Hallucinations in Large Vision-Language Models through Visual Contrastive Decoding](https://openaccess.thecvf.com/content/CVPR2024/html/Leng_Mitigating_Object_Hallucinations_in_Large_Vision-Language_Models_through_Visual_Contrastive_CVPR_2024_paper.html) | LLaVA-1.5, InstructBLIP, Qwen-VL | POPE (MS COCO, A-OKVQA, GQA), MME, LLaVA-Bench | Yes | CVPR 2024 | 2024-06 (2023-11) | [GitHub](https://github.com/DAMO-NLP-SG/VCD) |
| [OPERA: Alleviating Hallucination in Multi-Modal Large Language Models via Over-Trust Penalty and Retrospection-Allocation](https://openaccess.thecvf.com/content/CVPR2024/html/Huang_OPERA_Alleviating_Hallucination_in_Multi-Modal_Large_Language_Models_via_Over-Trust_CVPR_2024_paper.html) | InstructBLIP, MiniGPT-4, LLaVA-1.5, Shikra | MS COCO (CHAIR), POPE, MME, MMBench | Yes | CVPR 2024 | 2024-06 (2023-11) | [GitHub](https://github.com/shikiw/OPERA) |

[Back to contents](#contents)

## Hallucination Detection

| Title | Models | Datasets | Training-Free | Venue | Date | Code |
| --- | --- | --- | --- | --- | --- | --- |
| [VIB-Probe: Detecting and Mitigating Hallucinations in Vision-Language Models via Variational Information Bottleneck](https://aclanthology.org/2026.acl-long.1078/) | MiniGPT-4, LLaVA-1.5-7B, LLaVA-1.6-Mistral-7B, Qwen2.5-VL-7B-Instruct | POPE, AMBER, M-HalDetect, COCO-Caption | No (trained probe) | ACL 2026 | 2026-07 (2026-01) | — |
| [PAS: Prelim Attention Score for Detecting Object Hallucinations in Large Vision-Language Models](https://openaccess.thecvf.com/content/CVPR2026/html/Hoang_PAS_Prelim_Attention_Score_for_Detecting_Object_Hallucinations_in_Large_CVPR_2026_paper.html) | LLaVA-1.5-7B, MiniGPT-4-7B, Shikra-7B | MS COCO 2014, Pascal VOC 2012 | Yes | CVPR 2026 | 2026-06 (2025-11) | [GitHub](https://github.com/lanl/pas) |
| [DASH: Detection and Assessment of Systematic Hallucinations of VLMs](https://openaccess.thecvf.com/content/ICCV2025/html/Augustin_DASH_Detection_and_Assessment_of_Systematic_Hallucinations_of_VLMs_ICCV_2025_paper.html) | PaliGemma, LLaVA-NeXT (Vicuna, Mistral) | ReLAION-5B (retrieval); MS COCO, Objects365, Spurious ImageNet, Open Images (object classes) | Yes (pretrained components) | ICCV 2025 | 2025-10 (2025-03) | [GitHub](https://github.com/YanNeu/DASH) |
| [HalLoc: Token-level Localization of Hallucinations for Vision Language Models](https://openaccess.thecvf.com/content/CVPR2025/html/Park_HalLoc_Token-level_Localization_of_Hallucinations_for_Vision_Language_Models_CVPR_2025_paper.html) | MiniGPT-4, InstructBLIP, LLaVA, InternVL | HalLoc (VQA, instruction following, captioning) | No (trained HalLocalizer) | CVPR 2025 | 2025-06 (2025-06) | [GitHub](https://github.com/dbsltm/cvpr25_halloc) |

[Back to contents](#contents)

## Benchmarks

| Title | Models | Datasets | Venue | Date | Code |
| --- | --- | --- | --- | --- | --- |
| [FINER: MLLMs Hallucinate under Fine-grained Negative Queries](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_FINER_MLLMs_Hallucinate_under_Fine-grained_Negative_Queries_CVPR_2026_paper.html) | LLaVA-1.6-7B, Qwen2.5-VL-7B, InternVL3.5 (8B/14B/38B), Gemini 2.5 Flash | FINER-CompreCap, FINER-DOCCI | CVPR 2026 | 2026-06 (2026-03) | [GitHub](https://github.com/ExplainableML/finer) |
| [BEAF: Observing BEfore-AFter Changes to Evaluate Hallucination in Vision-Language Models](https://link.springer.com/chapter/10.1007/978-3-031-73247-8_14) | LLaVA-1.5, InstructBLIP, Shikra, mPLUG-Owl | BEAF (MS COCO) | ECCV 2024 | 2024-10 (2024-07) | [GitHub](https://github.com/kaist-ami/BEAF) |
| [HallusionBench: An Advanced Diagnostic Suite for Entangled Language Hallucination and Visual Illusion in Large Vision-Language Models](https://openaccess.thecvf.com/content/CVPR2024/html/Guan_HallusionBench_An_Advanced_Diagnostic_Suite_for_Entangled_Language_Hallucination_and_CVPR_2024_paper.html) | GPT-4V, LLaVA-1.5, Gemini Pro Vision, Claude 3, InstructBLIP, Qwen-VL, et al. | HallusionBench | CVPR 2024 | 2024-06 (2023-10) | [GitHub](https://github.com/tianyi-lab/HallusionBench) |
| [THRONE: An Object-based Hallucination Benchmark for the Free-form Generations of Large Vision-Language Models](https://openaccess.thecvf.com/content/CVPR2024/html/Kaul_THRONE_An_Object-based_Hallucination_Benchmark_for_the_Free-form_Generations_of_CVPR_2024_paper.html) | InstructBLIP, MiniGPT-4, mPLUG-Owl, LLaVA, et al. | THRONE (MS COCO, Objects365) | CVPR 2024 | 2024-06 (2024-05) | [GitHub](https://github.com/amazon-science/THRONE) |
| [Evaluating Object Hallucination in Large Vision-Language Models](https://aclanthology.org/2023.emnlp-main.20/) | LLaVA, MiniGPT-4, InstructBLIP, mPLUG-Owl, MultiModal-GPT | POPE (MS COCO) | EMNLP 2023 | 2023-12 (2023-05) | [GitHub](https://github.com/RUCAIBox/POPE) |

[Back to contents](#contents)
