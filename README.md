# fine-tuned-a-small-LLM-in-the-clouds-for-free
# 🌾 Indian Agriculture AI Assistant (Fine-Tuned Llama 3.2 1B)

[![Open In Colab](https://google.com)](https://google.com)

## 📌 Project Overview
This project fine-tunes Meta's **Llama 3.2 1B** language model on **22,615 Indian Agriculture Q&A pairs** (`KisanVaani/agriculture-qa-english-only`) using **Unsloth** and **QLoRA** (4-bit quantization) on a free Google Colab T4 GPU.

The goal is to adapt a lightweight, fast-running LLM to answer domain-specific farming questions covering crop management, pest control, soil health, and fertilizer schedules.

---

## 🛠️ Tech Stack & Tools
* **Base Model:** `unsloth/Llama-3.2-1B-Instruct`
* **Dataset:** [KisanVaani/agriculture-qa-english-only](https://huggingface.co) (22,615 Q&A pairs)
* **Fine-Tuning Framework:** Unsloth + Hugging Face TRL (`SFTTrainer`)
* **Technique:** QLoRA (4-bit LoRA adapters)
* **Hardware:** Google Colab Free Tier (NVIDIA T4 GPU)

---

## 💬 Sample Model Outputs (Before vs. After / Testing)

The attention mask is not set and cannot be inferred from input because pad token is same as eos token. As a consequence, you may observe unexpected behavior. Please pass your input's `attention_mask` to obtain reliable results.

AI Answer: Paddy farming typically involves using a combination of fertilizers to promote healthy crop growth and maximize yields. Here are some common fertilizers used for paddy farming:

1. **Nitrogen (N)**: Nitrogen is essential for leaf growth and development. Urea (46-0-0), ammonium sulfate (21-0-0), and ammonium nitrate (46-0-0) are commonly used nitrogen-based fertilizers.
2. **Phosphorus (P)**: Phosphorus promotes root growth, flower formation, and grain development. Diammonium phosphate (11-46-0), triple superphosphate (13-46-13), and monoammonium phosphate (11-46-0) are popular phosphorus-based fertilizers.
3. **Potassium (K)**: Potassium helps with overall plant health, resistance to disease, and water balance. Potassium chloride (0-0-60), potassium sulfate (0-0-50), and potassium nitrate (0-0-60) are commonly used potassium-based fertilizers.
4. **Micronutrients**: Micronutrients like iron, zinc, manganese, copper, and boron are essential for plant growth and development. These nutrients can

AI Answer: Farming is a vital activity that involves cultivating and harvesting crops, raising livestock, and managing the land to produce food and other agricultural products. Here's a comprehensive guide on how to do farming:

**Preparation**

1. **Choose a farm**: Select a suitable location for your farm, considering factors like climate, soil quality, water availability, and market demand.
2. **Plan your farm**: Develop a business plan, including your goals, production costs, and marketing strategies.
3. **Prepare the land**: Clear the land of debris, weeds, and rocks. Till the soil to a depth of 8-10 inches to loosen and aerate it.
4. **Build infrastructure**: Construct a barn, silo, or other necessary structures to support your farm operations.

**Crop Farming**

1. **Select crops**: Choose crops that are suitable for your climate, soil type, and market demand.
2. **Prepare seed**: Clean and disinfect seeds, and sow them in the prepared soil.
3. **Maintain soil health**: Apply fertilizers, pesticides, and other chemicals as needed to maintain soil health and prevent pests and diseases.
4. **Water and irrigate**: Provide adequate water for your crops, using irrigation systems or natural rainfall.
5.

---

## 🚀 How to Run This Project Yourself
1. Click the **"Open In Colab"** badge at the top of this README.
2. In Google Colab, ensure your runtime is set to **Runtime -> Change runtime type -> T4 GPU**.
3. Run the cells from top to bottom to install Unsloth, load the KisanVaani dataset, train the LoRA adapters, and test the model via the interactive Python chat loop at the bottom.
