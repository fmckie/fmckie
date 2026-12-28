<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Finn McKie, Machine Learning and AI Engineer, London. Neural networks: text passes through a network that decides whether a human or AI wrote it. AI engineering: a request goes to an agent with search, data, code and memory, and a check sends the work back until the answer is ready.">
</p>

I’m finishing an MSc in Artificial Intelligence at **Queen Mary University of London**, with Distinctions in six of my seven taught modules. I train and test machine learning models, and I build the software that puts them to use.

| What I do | Where to see it |
| :-- | :-- |
| **Train and deploy models** | [AI-writing detector](#2-ai-writing-detector) and [news checker](#1-news-checker) |
| **Test whether they can be trusted** | [MSc dissertation](#3-msc-dissertation), on when language models are wrong |
| **Build AI products** | [Kleio](#4-kleio), an open-source Mac app for working with different AI models |
| **Run AI in production** | [MD-Pilot](#also-built), a research agent for published health articles |

## Four projects, one question

Each project tackles a different part of the same question: when can you trust an AI’s answer?

<img src="assets/route.svg" width="100%" alt="Four projects in order. July: news checker, a model can be confident and wrong. August: AI-writing detector, it should know when not to answer. December: MSc dissertation, a reply can reveal a likely mistake. Now: Kleio, a second model checks the first.">

### 1. News checker

**[View the code on GitHub](https://github.com/KP-365/Fake_news)**

<a href="https://github.com/KP-365/Fake_news"><img src="assets/news-checker.webp" width="100%" alt="Screen recording. A genuine NASA headline is typed into the news checker. The classifier labels it fake with 98.42% confidence. The web search then finds sources that support the headline."></a>

Our classifier was 99.6% accurate on unseen articles, yet it is 98% sure that this genuine NASA headline is fake. On 100 uncertain articles, letting the web search overrule it fixed 11 labels but broke 23. The app therefore shows both and leaves the decision to the reader.

<sub><b>Team of three.</b> I built the web app, deployment and explanations, and ran the override test. The recording’s wait is shortened. RoBERTa, LoRA, DeBERTa, Gradio.</sub>

### 2. AI-writing detector

**[View the code on GitHub](https://github.com/fmckie/cw2-short-text-detection)**

<a href="https://github.com/fmckie/cw2-short-text-detection"><img src="assets/detector.svg" width="100%" alt="Results on 2,386 test posts. With 5 words the detector answered 2% of posts and was right on 45% of those. With 10 words, 18% and 93%. With 15 words, 33% and 98%. With 20 words, 35% and 99%."></a>

I fine-tuned DistilBERT to tell human posts from AI-generated ones, and to decline when it has too little to go on. With twenty words, it answers about a third of posts and gets 99% of those right.

<sub><b>Individual project.</b> PyTorch, Hugging Face Transformers, scikit-learn, conformal prediction.</sub>

### 3. MSc dissertation

**[View the notebooks and results on GitHub](https://github.com/fmckie/Dissertations-supporting-material)**

<a href="https://github.com/fmckie/Dissertations-supporting-material"><img src="assets/dissertation.svg" width="100%" alt="Three chances to catch a wrong answer. Before asking: recent prices gave no reliable warning of a wrong market forecast. After a reply: on maths questions, reply length and wording pointed to mistakes. Asking another: stopping early would have used 113 model calls instead of 265 over 53 days. A second opinion fixed 96 wrong answers and spoiled 121 right ones over 455 days."></a>

I tested how early you can tell that a group of language models is about to be wrong. My stopping rule would have made 57% fewer model calls over 53 trading days, though I could not establish whether it kept the same accuracy.

<sub><b>Individual research.</b> I fixed the main tests’ rules before reading the results.</sub>

### 4. Kleio

**[View the code and download on GitHub](https://github.com/fmckie/kleio)**

<a href="https://github.com/fmckie/kleio"><img src="assets/kleio-deal-email.webp" width="100%" alt="Kleio checking a client email. The writer offers 10% off if the client signs for 12 months, and the AI’s version drops the condition. Typing @help asks a second AI, which spots the mistake, and one click puts it right. With Autopilot on, the second AI then notices by itself that the price has lost the words plus VAT, and it is corrected."></a>

A free Mac app where one AI model can do the work and another can check it. Here, an AI polishes a client email and drops the condition on a discount. Typing `@help` asks a second model to check it, while Autopilot reviews the work automatically. Next, I plan to benchmark it against Claude Code and Codex, counting the errors a review introduces as well as those it fixes.

<img src="assets/kleio.svg" width="100%" alt="How Kleio fits together. A Mac app, and an iPhone app in testing, connect to an always-on Mac that runs the host, device link, AI helpers, voice and the coding and review engine. It works with Claude, ChatGPT, Grok, Kimi or a model on your own Mac. I built the iPhone app, host, device link, AI helpers and voice. The Mac app and engine are adapted from GG Framework.">

<sub>Built on Ken Kai’s <a href="https://github.com/KenKaiii/gg-framework">GG Framework</a>. The video shows the real app with a scripted example.</sub>

## Also built

| Project | What it does |
| :-- | :-- |
| [**MD-Pilot**](https://md-pilot.com) | A LangGraph research agent behind 85 health articles, with human review before publication |
| [**AI-image detector**](https://github.com/fmckie/220231053-251104382-cifake-robustness) | A two-person study where training on noisy images raised accuracy on blurred ones by 14 and 22 points |

## Work with me

I’m in London and looking for machine learning and AI engineering roles. Get in touch on [LinkedIn](https://www.linkedin.com/in/finn-mckie-249541222) or by email at [wfmckie@gmail.com](mailto:wfmckie@gmail.com).

<sub><b>Tools:</b> Python, PyTorch, Hugging Face Transformers, scikit-learn, LangGraph, Pydantic AI, pgvector, MCP, FastAPI, Postgres, Redis, Docker, AWS</sub>
