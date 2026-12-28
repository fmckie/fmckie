<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Finn McKie, Machine Learning and AI Engineer, London. Neural networks: text passes through a network that decides whether a human or AI wrote it. AI engineering: a request goes to an agent with search, data, code and memory, and a check sends the work back until the answer is ready.">
</p>

I’m finishing an MSc in Artificial Intelligence at **Queen Mary University of London**, with Distinctions in six of my seven taught modules. I train and test machine learning models, and I build the software that puts them to use.

| What I do | Where to see it |
| :-- | :-- |
| **Train and deploy models** | [AI-writing detector](https://github.com/fmckie/cw2-short-text-detection) and [news checker](https://github.com/KP-365/Fake_news) |
| **Test whether they can be trusted** | [MSc dissertation](https://github.com/fmckie/Dissertations-supporting-material), on when language models are wrong |
| **Build AI products** | [Kleio](https://github.com/fmckie/kleio), a Mac app where you choose which AI does the work and which one checks it |
| **Run AI in production** | [MD-Pilot](https://md-pilot.com), a research agent for published health articles |

## Four projects, one question

Each project tackles a different part of the same question: when can you trust an AI’s answer?

<img src="assets/timeline.svg" width="100%" alt="Four projects in order. July: news checker, check the story against evidence. August: AI-writing detector, it should know when not to answer. December: MSc dissertation, when to ask a second model. Now: Kleio, a second model checks the first.">

### [1. News checker](https://github.com/KP-365/Fake_news)

<a href="https://github.com/KP-365/Fake_news"><img src="assets/news-checker-demo.webp" width="100%" alt="Screen recording of the news checker. A hoax headline about 5G and coronavirus is labelled fake with 99.37% confidence, rated very stable and refuted by web evidence. A genuine headline about the Federal Reserve is then labelled real with 99.57% confidence, rated stable and supported by web evidence."></a>

A framework for spotting fake news that tests each story in several ways, so you can see the reasons behind the answer:

1. **Classify:** a fine-tuned RoBERTa model labels the story real or fake.
2. **Measure certainty:** the model repeats its prediction 30 times with small random changes, to show how stable the answer is.
3. **Check the evidence:** a web search finds sources, and a second model judges whether they support or refute the claim.
4. **Explain:** Claude can turn those results into plain English, but can’t change the label.

The classifier was 99.6% accurate on 9,398 articles held back from its dataset, compared with 95.3% for a simpler word-based model.

**My part in a team of three:** I built the explanation step, the pipeline that joins all four stages, the web app and its public deployment. I also fixed the training code, packaged the model for use, made the web search more reliable, and ran the baseline and evidence-check evaluations.

<sub>RoBERTa, LoRA, DeBERTa, Claude, Gradio, Hugging Face. Waits in the recording are shortened.</sub>

### [2. AI-writing detector](https://github.com/fmckie/cw2-short-text-detection)

<a href="https://github.com/fmckie/cw2-short-text-detection"><img src="assets/detector.svg" width="100%" alt="Results on 2,386 test posts. With 5 words the detector answered 2% of posts and was right on 45% of those. With 10 words, 18% and 93%. With 15 words, 33% and 98%. With 20 words, 35% and 99%."></a>

I fine-tuned DistilBERT to tell human posts from AI-generated ones, and to decline when it has too little to go on. With twenty words, it answers about a third of posts and gets 99% of those right.

<sub><b>Individual project.</b> PyTorch, Hugging Face Transformers, scikit-learn, conformal prediction.</sub>

### [3. MSc dissertation](https://github.com/fmckie/Dissertations-supporting-material)

<a href="https://github.com/fmckie/Dissertations-supporting-material"><img src="assets/dissertation.svg" width="100%" alt="Three chances to catch a wrong answer. Before asking: recent prices gave no reliable warning of a wrong market forecast. After a reply: on maths questions, reply length and wording pointed to mistakes. Asking another: stopping early would have used 113 model calls instead of 265 over 53 days. A second opinion fixed 96 wrong answers and spoiled 121 right ones over 455 days."></a>

I tested how early you can tell that a group of language models is about to be wrong. My stopping rule would have made 57% fewer model calls over 53 trading days, though I could not establish whether it kept the same accuracy. A second opinion can fix a wrong answer or spoil a right one, so I’m now taking that question into Kleio.

<sub><b>Individual research.</b> I fixed the main tests’ rules before reading the results.</sub>

### [4. Kleio](https://github.com/fmckie/kleio)

<a href="https://github.com/fmckie/kleio"><img src="assets/kleio-deal-email.webp" width="100%" alt="Kleio checking a client email. The writer offers 10% off if the client signs for 12 months, and the AI’s version drops the condition. Typing @help asks a second AI, which spots the mistake, and one click puts it right. With Autopilot on, the second AI then notices by itself that the price has lost the words plus VAT, and it is corrected."></a>

**Kleio is a free Mac app that keeps your work in one place and lets you choose which AI does it.** I open it instead of the Claude app when I want one AI to do the job and a different one to check it.

Here, an AI polishes a client email and drops the condition on a discount. Typing `@help` asks a second model to check it, while Autopilot reviews the work automatically.

Kleio takes the question from my dissertation into software engineering: when is a second model worth asking? Code suits it because you can run the result and see whether the review helped. Next, I plan to benchmark Kleio against Claude Code and Codex, counting the errors a review introduces as well as those it fixes.

Underneath, Kleio is an open-source AI harness: the software that connects a model to your files, tools and memory. Chat, code, video and scheduled AI helpers all run on it, so you can change models without starting again.

<img src="assets/kleio-map.svg" width="100%" alt="How Kleio fits together. A Mac app, and an iPhone app in testing, connect to an always-on Mac that runs the host, device link, AI helpers, voice and the coding and review engine. It works with Claude, ChatGPT, Grok, Kimi or a model on your own Mac. I built the iPhone app, host, device link, AI helpers and voice.">

<sub>The video shows the real app with a scripted example.</sub>

## Also built

**[MD-Pilot](https://md-pilot.com)** is a LangGraph research agent behind 85 health articles, with human review before publication.

## Work with me

I’m in London and looking for machine learning and AI engineering roles. Get in touch on [LinkedIn](https://www.linkedin.com/in/finn-mckie-249541222) or by email at [wfmckie@gmail.com](mailto:wfmckie@gmail.com).

<sub><b>Tools:</b> Python, PyTorch, Hugging Face Transformers, scikit-learn, LangGraph, Pydantic AI, pgvector, MCP, FastAPI, Postgres, Redis, Docker, AWS</sub>
