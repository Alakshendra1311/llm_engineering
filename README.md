# LLM Engineering: My 8-Week Journey

This repo holds my work from an 8-week hands-on course on building apps with
Large Language Models (LLMs), the AI models behind tools like ChatGPT and Claude.

Each week has its own folder. Inside, the notebooks are numbered by day
(`day1.ipynb`, `day2.ipynb`, ...), so you can follow along in order.

## What's inside

| Week | Topic | What I built |
|------|-------|--------------|
| [Week 1](week1) | **First steps with LLMs** | Called an AI model from Python and built a tool that reads a website and summarizes it. |
| [Week 2](week2) | **Chatbots and user interfaces** | Used several AI providers (OpenAI, Anthropic, Google), added a simple web UI with Gradio, and built an airline customer-support assistant that can use tools. |
| [Week 3](week3) | **Open-source models** | Ran free, open models with Hugging Face on Google Colab, learned how text is split into tokens, and built a meeting-minutes generator from audio. |
| [Week 4](week4) | **AI that writes code** | Built a tool that turns Python code into much faster C++ code and compared different models at the job. |
| [Week 5](week5) | **RAG (giving AI your own documents)** | Built an "expert" assistant that answers questions from a company knowledge base, then measured how good its answers are. |
| [Week 6](week6) | **Capstone, part 1: predicting prices** | Cleaned a large Amazon product dataset and trained models, from classic machine learning to LLMs, to guess a product's price from its description. |
| [Week 7](week7) | **Capstone, part 2: fine-tuning** | Fine-tuned an open-source model (with a method called QLoRA) to get better at price prediction. |
| [Week 8](week8) | **Capstone, part 3: AI agents** | Combined everything into a team of AI agents that scans for online deals, estimates fair prices and flags bargains, deployed to the cloud with Modal. |

## How to run it

You'll need **Python 3.11+** and API keys for the providers you want to use.

1. **Clone the repo**
   ```bash
   git clone https://github.com/Alakshendra1311/llm_engineering.git
   cd llm_engineering
   ```

2. **Install the main libraries**
   ```bash
   pip install openai anthropic google-generativeai gradio python-dotenv \
       requests beautifulsoup4 transformers langchain langchain-openai \
       langchain-chroma chromadb modal jupyterlab
   ```

3. **Add your API keys.** Create a file named `.env` in the main folder:
   ```
   OPENAI_API_KEY=your-key-here
   ANTHROPIC_API_KEY=your-key-here
   GOOGLE_API_KEY=your-key-here
   HF_TOKEN=your-key-here
   ```
   You only need keys for the services you actually use. Never commit this file:
   it's already listed in `.gitignore`.

4. **Open the notebooks**
   ```bash
   jupyter lab
   ```
   Start with `week1/day1.ipynb`.

> **Note:** Some notebooks (mainly Weeks 3 and 7) need a GPU and are meant to be
> run in [Google Colab](https://colab.research.google.com/). Links are inside
> those notebooks.

## Credits

Based on the **LLM Engineering** course by Ed Donner. The original course
materials are at [ed-donner/llm_engineering](https://github.com/ed-donner/llm_engineering)
(MIT License). This repo has my own copy of the weekly notebooks along with my
exercises and changes.
