<div align="center">

# 📖 Hadith-Aligned Arabic Story Generation for Children
### *Using Fine-Tuned Large Language Models*

<p>
  <em>An end-to-end system that fine-tunes Arabic-capable LLMs to generate age-appropriate children's stories,<br/>
  then grounds each one in an authentic Hadith through a multi-stage retrieval pipeline.</em>
</p>

<p>
  <img src="https://img.shields.io/badge/Language-Modern%20Standard%20Arabic-2c3e50?style=for-the-badge&labelColor=1a2634" alt="Language"/>
  <img src="https://img.shields.io/badge/Models-ALLaM--7B%20%7C%20Qwen2.5--7B%20%7C%20Llama--3--8B-b8860b?style=for-the-badge&labelColor=1a2634" alt="Models"/>
  <img src="https://img.shields.io/badge/Method-QLoRA%20Fine--Tuning-2c3e50?style=for-the-badge&labelColor=1a2634" alt="Method"/>
</p>

<p>
  <img src="https://img.shields.io/badge/best%20model-ALLaM--7B%20(3.60%2F5)-b8860b?style=flat-square" alt="Best Model"/>
  <img src="https://img.shields.io/badge/hadith%20corpus-34,433%20narrations-1a2634?style=flat-square" alt="Hadith Corpus"/>
  <img src="https://img.shields.io/badge/story%20corpus-996%20pairs-1a2634?style=flat-square" alt="Story Corpus"/>
  <img src="https://img.shields.io/badge/license-MIT-2c3e50?style=flat-square" alt="License"/>
</p>

**Areej Alshutayri · Aseel Almehmadi · Rawnaa Miran · Hadeel Abdulhadi · Fatima Almaashi**
Department of Computer Science and Artificial Intelligence, University of Jeddah

</div>

<br/>

## 🕌 Abstract

Arabic story generation for children remains underexplored, and storytelling explicitly grounded in Islamic moral teaching has received even less attention. This work fine-tunes three instruction-tuned, Arabic-capable LLMs — **ALLaM-7B**, **Qwen2.5-7B**, and **Llama-3-8B** — with **QLoRA** on a structured Modern Standard Arabic children's story corpus, then pairs each generated story with an authentic Hadith drawn from a corpus of **34,433 authenticated narrations**, using a pipeline built on structured query construction, BGE-M3 dense retrieval, cross-encoder re-ranking, and Arabic-aware deduplication. Two domain experts evaluated both the generated stories and the retrieved Hadith. **ALLaM-7B achieved the highest story quality (3.60/5)**, and its outputs — along with Llama-3-8B's — achieved **perfect Hit@3 and MRR (1.000)** on Hadith retrieval. The results show that Arabic-centric model design improves fluency and coherence, and that clearer generated morals directly drive stronger Hadith retrieval.

<br/>

## 🏗️ System Architecture

### Stage 1 — QLoRA Fine-Tuning

Each base model is adapted identically: frozen 4-bit quantized weights are paired with lightweight trainable LoRA adapters injected into the attention projections, so only a small fraction of parameters is updated while the model retains its pretrained capacity.

<div align="center">
<img src="assets/qlora_finetuning_workflow.png" alt="QLoRA Supervised Fine-Tuning Workflow" width="720"/>
<br/>
<sub><b>Figure 1.</b> QLoRA fine-tuning workflow shared identically across all three compared models.</sub>
</div>

<br/>

### Stage 2 — Full Pipeline

```mermaid
flowchart TD
    A["📝 Instruction Attributes<br/>(age, topic, moral, setting, tone)"] --> B["🤖 Fine-Tuned LLM<br/>ALLaM-7B / Qwen2.5-7B / Llama-3-8B"]
    B --> C["📚 Generated Story + Extracted Moral"]
    C --> D["🔎 BGE-M3 Dense Retrieval<br/>(top-50 of 34,433 Hadith)"]
    D --> E["⚖️ Cross-Encoder Re-Ranking"]
    E --> F["🧹 Arabic-Aware Deduplication"]
    F --> G["✅ Top-10 Aligned Hadith"]
    C --> H["🎨 Comic-Style Illustration"]
    C --> I["🔊 Arabic TTS Narration"]
    G --> J["📖 Final Multimodal Story Package"]
    H --> J
    I --> J

    style A fill:#1a2634,stroke:#b8860b,color:#fff
    style J fill:#b8860b,stroke:#1a2634,color:#1a2634
    style B fill:#2c3e50,stroke:#b8860b,color:#fff
    style G fill:#2c3e50,stroke:#b8860b,color:#fff
```

<br/>

## 🏆 Key Findings

> **Story quality and retrieval quality are coupled.** The model that writes the clearest, most focused stories also produces the sharpest moral signal for retrieval — improving one half of the system improves the other.

<table>
<tr>
<td width="50%" valign="top">

**Story Generation Quality** (expert-rated, 1–5)

| Model | Overall |
|---|:---:|
| 🥇 **ALLaM-7B** | **3.60** |
| 🥈 Llama-3-8B | 3.23 |
| 🥉 Qwen2.5-7B | 3.03 |

ALLaM-7B led on fluency (4.00) and coherence (3.67), consistent with its Arabic-centric pretraining. All models were strong on instruction-following (3.67–4.00); *variety* was the weakest criterion across the board (2.33–3.17).

</td>
<td width="50%" valign="top">

**Hadith Retrieval Performance**

| Model | Hit@3 | MRR | nDCG@3 |
|---|:---:|:---:|:---:|
| **ALLaM-7B** | 1.000 | 1.000 | 0.954 |
| **Llama-3-8B** | 1.000 | 1.000 | 0.980 |
| Qwen2.5-7B | 0.667 | 0.583 | 0.603 |

ALLaM-7B and Llama-3-8B stories retrieved a relevant Hadith in the top-3 **every time**. Qwen2.5-7B's weaker, less-explicit morals produced a noticeably weaker retrieval signal.

</td>
</tr>
</table>

**Human vs. LLM-as-a-Judge.** An LLM judge agreed on the top model (ALLaM-7B) but was systematically more generous than human experts (+0.43 to +0.83 points) and mis-ranked Qwen2.5-7B above Llama-3-8B — reinforcing that expert human evaluation was necessary as the primary standard for this task.

**Inter-annotator agreement** was low on subjective story criteria (Cohen's κ = 0.076) but higher on Hadith relevance (κ = 0.316); despite differing absolute scoring standards between the two experts, **both independently ranked the models identically** (ALLaM-7B > Llama-3-8B > Qwen2.5-7B).

<br/>

## 📊 Data at a Glance

<div align="center">

| Resource | Value |
|---|:---:|
| MSA story pairs (total / used for fine-tuning) | 996 / 650 |
| Hadith corpus (6 canonical Sunni collections) | 34,433 narrations |
| ↳ Sahih Muslim | 7,590 |
| ↳ Sahih al-Bukhari | 7,370 |
| ↳ Sunan an-Nasa'i | 5,774 |
| ↳ Sunan Abi Dawud | 5,260 |
| ↳ Sunan Ibn Majah | 4,227 |
| ↳ Jami' al-Tirmidhi | 4,212 |

</div>

<br/>

## 🧩 Pipeline Stages

| Stage | Description |
|:---:|---|
| **1️⃣ Story Generation** | Three Arabic LLMs fine-tuned via QLoRA produce instruction-aligned, age-appropriate stories that conclude with an explicit moral. |
| **2️⃣ Hadith Retrieval** | A three-stage pipeline (BGE-M3 dense retrieval → cross-encoder re-ranking → Arabic-aware deduplication) retrieves the most contextually appropriate Hadith for each story's moral. |
| **3️⃣ Human Evaluation** | Two domain experts (Islamic studies and Arabic linguistics) rate stories on five criteria and grade the relevance of the top-3 retrieved Hadiths. |
| **4️⃣ Multimodal Output** | Comic-style illustrations, Arabic TTS narration, and matched ambient audio are generated for each story. |

<br/>

## 📁 Repository Structure

```
.
├── assets/
│   └── qlora_finetuning_workflow.png
├── multimodal_ALLaM.ipynb        # End-to-end: generation + retrieval + image + narration
├── retriever_per_model.ipynb     # Standalone Hadith retrieval pipeline (all 3 models)
│
├── Formatted-MSA-Dataset.csv     # 996 instruction–story pairs (fine-tuning corpus)
├── hadith_dataset.zip            # 34,433 Hadith narrations + BGE-M3 embeddings
│
├── Generators.zip                # Per-model generation scripts
├── Generator_results.zip         # Generated stories per model (CSV)
└── Retriever_results.zip         # Top-10 retrieved Hadiths per story, per model
```

<details>
<summary><b>📓 Notebooks — click to expand</b></summary>
<br/>

| File | Description |
|---|---|
| `multimodal_ALLaM.ipynb` | End-to-end multimodal generation notebook: story generation with ALLaM + Hadith retrieval + image synthesis + Arabic TTS narration. |
| `retriever_per_model.ipynb` | Standalone Hadith retrieval pipeline (BGE-M3 + cross-encoder + deduplication). Runs over pre-generated stories from all three models and outputs the top-10 Hadith candidates per story. |

</details>

<details>
<summary><b>📊 Datasets — click to expand</b></summary>
<br/>

| File | Description |
|---|---|
| `Formatted-MSA-Dataset.csv` | The Modern Standard Arabic children's story corpus (996 instruction–story pairs), used to fine-tune the three LLMs. |
| `hadith_dataset.zip` | The authenticated Hadith corpus (34,433 narrations) drawn from the six canonical Sunni collections, with pre-computed BGE-M3 embeddings. |

</details>

<details>
<summary><b>📄 Generated Outputs — click to expand</b></summary>
<br/>

| File | Description |
|---|---|
| `Generators.zip` | Per-model generation scripts used to produce the evaluation stories. |
| `Generator_results.zip` | Generated stories from each fine-tuned model (Qwen, Llama, ALLaM), saved as CSVs — each row has input attributes, generated story, extracted moral, and retrieval queries. |
| `Retriever_results.zip` | Top-10 retrieved Hadiths per generated story, per model, under two conditions: with and without an LLM-generated story summary in the query. |

</details>

<br/>

## 🧠 Fine-Tuning Configuration

All three adapters share identical QLoRA hyperparameters to isolate the effect of the base model:

<div align="center">

| Hyperparameter | Value |
|:---:|:---:|
| Quantization | 4-bit NormalFloat (NF4) |
| Compute dtype | bfloat16 |
| LoRA rank / scaling | r = 32 / α = 16 |
| Target modules | `q_proj`, `k_proj`, `v_proj`, `o_proj` |
| Learning rate | 4 × 10⁻⁵ |
| Epochs | 2 |
| Decoding (temp. / top-p) | 0.8 / 0.9 |
| Max generation length | 400 tokens |

</div>

**Base models (HuggingFace):**

- 🟢 [`humain-ai/ALLaM-7B-Instruct-preview`](https://huggingface.co/humain-ai/ALLaM-7B-Instruct-preview) — 7.0B params
- 🔵 [`Qwen/Qwen2.5-7B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) — 7.6B params
- 🟣 [`meta-llama/Meta-Llama-3-8B-Instruct`](https://huggingface.co/meta-llama/Meta-Llama-3-8B-Instruct) — 8.0B params

<br/>

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/hdla22/Hadith-Aligned-Arabic-Stories.git
cd Hadith-Aligned-Arabic-Stories

# Install dependencies
pip install -r requirements.txt

# Unzip datasets and results
unzip hadith_dataset.zip
unzip Generators.zip
unzip Generator_results.zip
unzip Retriever_results.zip
```

Then open either notebook in Jupyter or Google Colab:

```bash
jupyter notebook multimodal_ALLaM.ipynb
# or
jupyter notebook retriever_per_model.ipynb
```

<br/>

## ⚠️ Limitations

- Evaluation was conducted on a limited number of stories — results are an initial comparison, not a broad generalization.
- Evaluated examples covered only a small set of Islamic values.
- The fine-tuning corpus (650 pairs) is modest in size, which likely constrained narrative variety.

<br/>

## 👥 Team

<div align="center">

| Name |
|:---:|
| Areej Alshutayri |
| **Aseel Almehmadi** |
| Rawnaa Miran |
| Hadeel Abdulhadi |
| Fatima Almaashi |

*Acknowledgment: Prof. Hanan Al-Nemri and Dr. Ibrahim Mohammed for their expert evaluation contributions.*

</div>

<br/>

## 📜 Citation

```bibtex
@misc{alshutayri2026islamic,
  title  = {Hadith-Aligned Arabic Story Generation for Children Using Fine-Tuned Large Language Models},
  author = {Alshutayri, Areej and Almehmadi, Aseel and Miran, Rawnaa and Abdulhadi, Hadeel and Almaashi, Fatima},
  year   = {2026},
}
```

<br/>

<div align="center">

Made with 🤍 for Arabic NLP and Islamic education research

</div>
