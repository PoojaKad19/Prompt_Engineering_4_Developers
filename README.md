<p align="center">
  <img src="assets/banner.png" alt="Prompt Engineering for Developers" width="600"/>
</p>

<h1 align="center">🧠 Prompt Engineering for Developers</h1>

<p align="center">
  <em>Hands-on tutorials from the <a href="https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/">ChatGPT Prompt Engineering for Developers</a> course</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Course-DeepLearning.AI-blue?style=for-the-badge&logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAA4AAAAOCAYAAAAfSC3RAAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAA7AAAAOwBeShxvQAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAADPSURBVCiRldExSkNBFAXQ8/4kIZ2tjZU/K7C0F8QtWLkTcQEuwM7CRViksLERYekCAlr4M/PGIkN+Pj/oMMXcO3eGYYzJq1v9DeuCawm+4WkFHzz5xL6g5QJvMnv97gnDGhzyAkdjvsVNAR+5gidJ7U1P4O+eHM6J4RwfwmKJB+eF6yHVVtM3w1kK+sN/cC1a1n+K/CKh3v1V+lwhrvYlNTPsSrxHPdN5kd4lXhf4E3i11D2S3YVtYH+0Y2rlT7C7zhkPpzgLe7G5w5/AIeJFKpjCG9KQAAAABJRU5ErkJggg=="/>
  <img src="https://img.shields.io/badge/Instructor-Andrew%20Ng-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Partner-OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Model-GPT--3.5--Turbo-green?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
</p>

---

## 📖 About

This repository contains **Jupyter Notebook tutorials** based on the highly acclaimed **[ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/)** short course, taught by **Andrew Ng** (DeepLearning.AI) and **Isa Fulford** (OpenAI).

The course provides a comprehensive guide on how to use large language models (LLMs) effectively through well-crafted prompts. It covers everything from foundational principles of prompting to building real-world applications like chatbots and automated email responders.

> **⚠️ Disclaimer:** All course content, concepts, and educational material are the intellectual property of **[DeepLearning.AI](https://www.deeplearning.ai/)** and **[OpenAI](https://openai.com/)**. This repository is for personal learning purposes only. Full credit goes to the original creators.

---

## 🎓 Credits & Acknowledgements

| | |
|---|---|
| 🏫 **Course Provider** | [DeepLearning.AI](https://www.deeplearning.ai/) |
| 👨‍🏫 **Instructors** | [Andrew Ng](https://www.andrewng.org/) & [Isa Fulford](https://twitter.com/isaborasura) |
| 🤖 **AI Partner** | [OpenAI](https://openai.com/) |
| 🔗 **Course Link** | [ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/short-courses/chatgpt-prompt-engineering-for-developers/) |

---

## 📚 Tutorial Overview

| # | Tutorial | Original Name | Description | Key Concepts |
|:-:|----------|---------------|-------------|:------------:|
| 1 | [**Prompting Principles & Tactics**](01_Prompting_Principles_and_Tactics.ipynb) | `L2-Guidelines` | Learn the two core principles for writing effective prompts and explore practical tactics including delimiters, structured outputs, conditional checks, and few-shot prompting | `Delimiters` `Structured Output` `Few-Shot` `Chain-of-Thought` |
| 2 | [**Iterative Prompt Refinement**](02_Iterative_Prompt_Refinement.ipynb) | `L3-Iterative` | Master the iterative process of analyzing, refining, and improving prompts by generating marketing copy from a product fact sheet — addressing issues like length, focus, and formatting | `Prompt Iteration` `Length Control` `Audience Targeting` `HTML Output` |
| 3 | [**Text Summarization Techniques**](03_Text_Summarization_Techniques.ipynb) | `L4-Summarizing` | Explore summarization techniques by condensing product reviews with word limits, topic-focused summaries (shipping, pricing), and using "extract" vs "summarize" strategies | `Summarization` `Focus Control` `Information Extraction` `Batch Processing` |
| 4 | [**Sentiment Analysis & Topic Extraction**](04_Sentiment_Analysis_and_Topic_Extraction.ipynb) | `L5-Inferring` | Use LLMs to infer sentiment, identify emotions, extract product/company names from reviews, and perform zero-shot topic classification on news articles | `Sentiment Analysis` `Emotion Detection` `NER` `Zero-Shot Classification` |
| 5 | [**Language Translation & Proofreading**](05_Language_Translation_and_Proofreading.ipynb) | `L6-Transforming` | Apply LLMs to text transformation tasks: multi-language translation, tone adjustment (slang → formal), JSON-to-HTML format conversion, and grammar/spelling correction | `Translation` `Tone Adjustment` `Format Conversion` `Proofreading` |
| 6 | [**Automated Email Generation**](06_Automated_Email_Generation.ipynb) | `L7-Expanding` | Generate personalized customer service email replies based on review sentiment, and learn how the `temperature` parameter controls output creativity and randomness | `Text Expansion` `Sentiment-Based Reply` `Temperature Control` `Personalization` |
| 7 | [**Building a Custom Chatbot**](07_Building_a_Custom_Chatbot.ipynb) | `L8-Chatbot` | Build an end-to-end "OrderBot" pizza restaurant chatbot using the Chat Completions API, managing conversation context with system, user, and assistant message roles | `Chat Format` `System Messages` `Context Management` `OrderBot` |

---

## 🛠️ Getting Started

### Prerequisites

- Python 3.8+
- OpenAI API Key

### Installation

```bash
# Clone this repository
git clone https://github.com/your-username/Prompt_Engineering_4_Developers.git
cd Prompt_Engineering_4_Developers

# Install dependencies
pip install openai python-dotenv jupyter

# Set up your API key
echo "OPENAI_API_KEY=sk-your-key-here" > .env

# Launch Jupyter Notebook
jupyter notebook
```

---

## 🗂️ Repository Structure

```
Prompt_Engineering_4_Developers/
├── 📄 README.md
├── 🖼️ assets/
│   └── banner.png
├── 📓 01_Prompting_Principles_and_Tactics.ipynb
├── 📓 02_Iterative_Prompt_Refinement.ipynb
├── 📓 03_Text_Summarization_Techniques.ipynb
├── 📓 04_Sentiment_Analysis_and_Topic_Extraction.ipynb
├── 📓 05_Language_Translation_and_Proofreading.ipynb
├── 📓 06_Automated_Email_Generation.ipynb
└── 📓 07_Building_a_Custom_Chatbot.ipynb
```

---

## 🧩 What You'll Learn

```mermaid
graph LR
    A[🎯 Prompting Principles] --> B[🔄 Iterative Refinement]
    B --> C[📝 Summarizing]
    C --> D[🔍 Inferring]
    D --> E[🔀 Transforming]
    E --> F[📤 Expanding]
    F --> G[💬 Building Chatbots]

    style A fill:#FF6B6B,stroke:#333,color:#fff
    style B fill:#FFA07A,stroke:#333,color:#fff
    style C fill:#FFD700,stroke:#333,color:#333
    style D fill:#98FB98,stroke:#333,color:#333
    style E fill:#87CEEB,stroke:#333,color:#333
    style F fill:#9370DB,stroke:#333,color:#fff
    style G fill:#FF69B4,stroke:#333,color:#fff
```

---

## 📜 License

This repository is for **educational purposes only**. All course materials, concepts, and content belong to [DeepLearning.AI](https://www.deeplearning.ai/) and [OpenAI](https://openai.com/).

---

<p align="center">
  <strong>⭐ If you find this helpful, please give it a star! ⭐</strong>
</p>

<p align="center">
  Made with ❤️ for the AI & Developer community
</p>
