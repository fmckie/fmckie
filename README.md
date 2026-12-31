<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Finn McKie, Machine Learning and AI Engineer, London. Neural networks: text passes through a network that decides whether a human or AI wrote it. AI engineering: a request goes to an agent with search, data, code and memory, and a check sends the work back until the answer is ready.">
</p>

I’m an AI engineer, and I’ve just submitted the dissertation for my MSc in Artificial Intelligence at **Queen Mary University of London**, with a **predicted Distinction**. At Revolution Advertising I moved from web development into AI engineering, and designed and built MD-Pilot, which turns medical research into articles people can understand.

My main personal project is [**Kleio**](https://github.com/fmckie/kleio), a free Mac app that keeps your work in one place and lets you choose which AI does it.

I have Distinctions in six of my seven taught modules. I train and test machine learning models, and I build the software that puts them to use.

**I’m looking for machine learning and AI engineering roles in London, and I’m available from January 2027.**

| What I do | Project | What came of it |
| :-- | :-- | :-- |
| **Build AI products** | [Kleio](https://github.com/fmckie/kleio) | A free, open-source Mac app where one AI does the work and a different one can check it |
| **Turn messy data into a product** | [Atlas Intel](https://github.com/fmckie/atlas-intel) | More than 20 public sources on one live globe. It picked up the 2021 Suez Canal blockage from ship counts alone |
| **Train models** | [AI-writing detector](https://github.com/fmckie/cw2-short-text-detection) | With 20 words to go on, it answers about a third of posts and gets 99% of those right |
| **Test whether AI can be trusted** | [MSc dissertation](https://github.com/fmckie/Dissertations-supporting-material) | Asking a second model fixed 96 wrong market forecasts but spoiled 121 right ones |
| **Deploy models** | [News checker](https://github.com/KP-365/Fake_news) | A fake-news model turned into a public web app that also checks the evidence. Team of three |

<img src="assets/projects.svg" width="100%" alt="Kleio: AI that adapts to you. It remembers you, and you pick the AI. Atlas Intel: more than 20 sources, with news, ships, flights and markets on one live globe. AI-writing detector: 99% right on the one in three posts it answers, at 20 words. MSc dissertation: 5 models tested to learn when an AI will be wrong. News checker: 3 checks on each story: label, stability and web evidence.">

## Products I’ve built

### [Kleio](https://github.com/fmckie/kleio)

<a href="https://github.com/fmckie/kleio"><img src="assets/kleio-deal-email.webp" width="100%" alt="Kleio checking a client email. The writer offers 10% off if the client signs for 12 months, and the AI’s version drops the condition. Typing @help asks a second AI, which spots the mistake, and one click puts it right. With Autopilot on, the second AI then notices by itself that the price has lost the words plus VAT, and it is corrected."></a>

**Kleio is a free Mac app that keeps your work in one place and lets you choose which AI does it.** I open it instead of the Claude app when I want one AI to do the job and a different one to check it.

Here, an AI polishes a client email and drops the condition on a discount. Typing `@help` asks a second model to check it, while Autopilot reviews the work automatically.

Kleio carries on a question from my dissertation: when is another model worth asking? There I tested adaptive querying, which means asking another model only when it’s likely to help. For now, you ask for a check in Kleio with `@help`, or let Autopilot review finished work. Next, I plan to measure how often a review fixes a mistake and how often it adds one.

Underneath, Kleio is an open-source AI harness: the software that connects a model to your files, tools and memory. Chat, code, video and scheduled AI helpers all run on it, so you can change models without starting again.

<img src="assets/kleio-models.svg" width="100%" alt="One AI does the work and another checks it. In Kleio’s Code sessions, a first AI, such as ChatGPT, does your task and a second AI, such as Claude, checks it, sending it back if it finds a mistake. @help asks for a check whenever you like, and Autopilot checks finished work for you. Works with Claude, ChatGPT, Grok, Kimi or a model on your own Mac.">

<sub>The video shows the real app with a scripted example.</sub>

### [Atlas Intel](https://github.com/fmckie/atlas-intel)

<a href="https://github.com/fmckie/atlas-intel"><img src="assets/atlas-intel.webp" width="100%" alt="A walkthrough of the Atlas Intel app. It starts in orbit, flies down to an airliner over China and opens a file with its route, height and speed, then goes to the port of Rotterdam, shown as a photo and as a map drawn in light. The Markets page then explains why oil fell 9.2% this week, a company file shows what pushed Sasol’s shares, and the daily brief shows how different countries report the same story."></a>

**To follow a world event properly, you have to jump between news sites, ship trackers, maps and market prices, and each one shows only part of the story.** I built Atlas Intel to bring them together in one place, as the tool I’d want to open every morning.

I made the first version in March 2026, then used [Kleio](https://github.com/fmckie/kleio), my own app, to develop it into the system shown here.

My MSc taught me to combine data and question what it says, and I wanted to use that on a problem of my own. Atlas Intel takes more than 20 public sources, which arrive in different formats and update at different speeds, and turns them into one live globe. A daily brief compares coverage from 31 news outlets and shows what each story could affect.

To see whether it could spot real events, I ran it on shipping data going back to 2019. From ship counts alone, it picked up the 2021 Suez Canal blockage, the Red Sea attacks and the effect of the Iran war on the Strait of Hormuz.

<sub><b>Personal project, for learning.</b> Python, FastAPI, TypeScript, Three.js, MapLibre. The first version was modelled on <a href="https://github.com/koala73/worldmonitor">WorldMonitor</a> by Elie Habib, and Atlas still uses some of its code. The clip shows the real app with data from 31 December 2026. I shortened some stops and added one caption. The aircraft model is an illustration. Imagery: NASA, Sentinel-2 cloudless 2016 by EOX (contains modified Copernicus Sentinel data 2016 &amp; 2017) and PDOK, Beeldmateriaal Nederland, all but NASA under CC BY 4.0. Map data © OpenStreetMap contributors.</sub>

## Machine learning and research

These three projects look at the same question: when can you trust an AI’s answer?

### [AI-writing detector](https://github.com/fmckie/cw2-short-text-detection)

<a href="https://github.com/fmckie/cw2-short-text-detection"><img src="assets/detector.webp" width="100%" alt="An example post is cut to 5, 10, 15 and 20 words, and each version goes to a detector trained at that length. The first three give no answer and the 20-word one says the post is AI-written. Below are the real results on 2,386 test posts. With 5 words the detector answered 2% of posts and was right on 45% of those. With 10 words, 18% and 93%. With 15 words, 33% and 98%. With 20 words, 35% and 99%, so it declined about two in three."></a>

I fine-tuned DistilBERT to tell human posts from AI-generated ones, and to decline when it has too little to go on. With twenty words, it answers about a third of posts and gets 99% of those right. When a single post was too short to judge, I tested estimating how much of a whole collection was AI-written instead.

<sub><b>Individual project.</b> PyTorch, Hugging Face Transformers, scikit-learn, conformal prediction. The post and its verdicts are an example. The squares are real results from 2,386 test posts, with a separate detector trained for each length.</sub>

### [Knowing When It Is Wrong: Anticipating Ensemble Uncertainty from Pre-Inference Signals](https://github.com/fmckie/Dissertations-supporting-material)

<a href="https://github.com/fmckie/Dissertations-supporting-material"><img src="assets/three-questions.webp" width="100%" alt="Knowing how often AI is wrong is not knowing when. An animation in three parts. Before asking: a candle chart of the S&amp;P 500 leads to a question mark for tomorrow, and recent prices gave no reliable warning of a wrong answer. After a reply: an AI gets a maths question wrong while saying it is 100% sure, but an unlikely word and a longer reply hint at the mistake. Asking another: a second model fixes one wrong answer and spoils one right answer. Over 455 market days it fixed 96 and spoiled 121."></a>

An AI can sound just as convincing when it’s wrong as when it’s right. I tested five small language models on stock market forecasts and maths questions, to see how early you can tell an answer will be wrong and when it’s worth asking another model.

I found that predicting when the models will disagree isn’t the same as predicting when they’ll be wrong, and spotting a likely mistake doesn’t mean another model will fix it. Each of those decisions needs its own evidence. Where a mistake would be costly, the answer should be checked against something outside the models.

<sub><b>MSc dissertation, individual research.</b> I fixed the main tests’ rules before reading the results. In the animation, the prices and example days are illustrative. The maths reply is real, from a small Gemma model I ran for this example, not from the study.</sub>

### [News checker](https://github.com/KP-365/Fake_news)

<a href="https://github.com/KP-365/Fake_news"><img src="assets/news-checker-demo.webp" width="100%" alt="Screen recording of the news checker. A hoax headline about 5G and coronavirus is labelled fake with 99.37% confidence, rated very stable and refuted by web evidence. A genuine headline about the Federal Reserve is then labelled real with 99.57% confidence, rated stable and supported by web evidence."></a>

A framework for spotting fake news that shows how it reached each answer. These are the two stories in the recording:

| Check | How it decides | 5G hoax | Federal Reserve story |
| :-- | :-- | :-- | :-- |
| **Label** | Scores the story as real and as fake, and the higher score wins | Fake, 99.37% confidence | Real, 99.57% confidence |
| **Stability** | Runs 30 more times with small random changes. Under 2 points of variation is very stable, over 10 is unstable | Very stable, 0.4 points | Stable, 2.4 points |
| **Web evidence** | A second model needs a score of at least 60% to say a source supports or refutes the claim | Refuted, 66% | Supported |

Confidence is how sure the model is of its label, not the chance that the story is true. Claude can explain the results in plain English, but can’t change the label.

**My part in a team of three:** I built the explanation step, the pipeline that joins the three checks and the explanation, the web app and its public deployment. I also fixed the training code, packaged the model for use, made the web search more reliable, and ran the baseline and evidence-check evaluations.

<sub>RoBERTa, LoRA, DeBERTa, Claude, Gradio, Hugging Face. Waits in the recording are shortened.</sub>

## 🧰 Stack

<p align="center">
  <img src="assets/stack/python.svg" width="48" height="48" alt="Python" title="Python">
  <img src="assets/stack/pytorch.svg" width="48" height="48" alt="PyTorch" title="PyTorch">
  <img src="assets/stack/hugging-face.svg" width="48" height="48" alt="Hugging Face" title="Hugging Face">
  <img src="assets/stack/scikit-learn.svg" width="48" height="48" alt="scikit-learn" title="scikit-learn">
  <img src="assets/stack/langgraph.svg" width="48" height="48" alt="LangGraph" title="LangGraph">
  <img src="assets/stack/pydantic-ai.svg" width="48" height="48" alt="Pydantic AI" title="Pydantic AI">
  <img src="assets/stack/claude.svg" width="48" height="48" alt="Claude" title="Claude">
  <img src="assets/stack/mcp.svg" width="48" height="48" alt="MCP" title="MCP">
  <img src="assets/stack/ollama.svg" width="48" height="48" alt="Ollama" title="Ollama">
  <img src="assets/stack/fastapi.svg" width="48" height="48" alt="FastAPI" title="FastAPI">
  <img src="assets/stack/postgres.svg" width="48" height="48" alt="Postgres" title="Postgres">
  <img src="assets/stack/redis.svg" width="48" height="48" alt="Redis" title="Redis">
  <img src="assets/stack/docker.svg" width="48" height="48" alt="Docker" title="Docker">
  <img src="assets/stack/aws.svg" width="48" height="48" alt="AWS" title="AWS">
</p>

<p align="center">
  also&nbsp;&nbsp; <code>pgvector</code> <code>NumPy</code> <code>pandas</code> <code>XGBoost</code> <code>Gradio</code> <code>Git</code>
</p>

## Work with me

I’m in London and looking for machine learning and AI engineering roles. Get in touch on [LinkedIn](https://www.linkedin.com/in/finn-mckie-249541222) or by email at [wfmckie@gmail.com](mailto:wfmckie@gmail.com).
