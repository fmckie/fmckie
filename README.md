<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Finn McKie, AI engineer, London. Learn it. Build it. Write it up.">
</p>

<p align="center">
  <em>The skyline is real data from my dissertation. Each column is a trading day,<br>and each lit window is an AI model my stopping rule chose to ask.</em>
</p>

## I build AI products, and I research how AI can tell when it's wrong

I went from no Python to a production AI agent in 12 months. I'm now finishing an MSc in Artificial Intelligence at Queen Mary University of London, with Distinctions in six of seven taught modules.

I work by one rule: **learn something, build something, write it up.**

## Building

<a href="https://github.com/fmckie/kleio"><img src="assets/kleio-demo.webp" width="100%" alt="Kleio at work on a Mac. Someone types that their model scores 100% in testing but gets new digits wrong. Kleio reads the code, changes the training line so the model no longer sees the test data, and runs the tests. Both pass, and it reports the real accuracy: 85.8%."></a>

<p align="center">
  <em>A real run, with the waiting sped up. I planted the bug: this digit reader was trained on its own test answers, so its 100% was really 85.8%. A free AI model on my own Mac fixed it in just over two minutes.</em>
</p>

### Kleio: one workspace for everything you do with AI

Right now you need one AI app to chat, another to code and another to make videos, and you start from scratch in each one. **[Kleio](https://github.com/fmckie/kleio) is an AI harness that does it all from one Mac app.** Bring your own AI, connect it up and tell Kleio what you need. It can research a question, build an app, make a video or run a team of AI helpers, like Grok Bot. It remembers you, and you can switch AI whenever you like. Free and open source.

<sub>Built on Ken Kai's [GG Framework](https://github.com/KenKaiii/gg-framework). I added the always-on host, the link between your devices, the AI helpers, voice and the iPhone app, which is releasing soon.</sub>

## Researching

<p align="center">
  <a href="https://github.com/fmckie/Dissertations-supporting-material"><img src="assets/stopping.svg" width="49%" alt="57% fewer model calls: 2.1 per question when stopping early, against 5.0 when asking all five models"></a>
  <a href="https://github.com/fmckie/cw2-short-text-detection"><img src="assets/words.svg" width="49%" alt="Five words isn't enough: the detector scores 0.49 at five words and 0.94 at twenty"></a>
</p>

**[Knowing When It Is Wrong](https://github.com/fmckie/Dissertations-supporting-material)** · MSc dissertation<br>
When can you stop asking more AI models? On 500 maths questions, my stopping rule made 57% fewer calls and scored 76.0%, against 76.4% for asking all five (95% interval for the gap: −3.8 to +2.8 points). It saved as much on stock-market forecasts, but nothing I tried there beat a simple baseline. Both results are in the repo.

**[Knowing When Not to Answer](https://github.com/fmckie/cw2-short-text-detection)** · AI-written text detection<br>
Shown five words of a post, a fine-tuned DistilBERT does no better than a coin flip. So I built a detector that declines to judge when there's too little to go on, rather than accuse someone on a guess.

**[Fake news detector](https://github.com/KP-365/Fake_news)** · team of three · [try it live](https://wf1212-fake-news-detector.hf.space)<br>
It classifies an article, checks it against the web and explains the result in plain English. I fine-tuned the classifier, which scored 99.6% on 9,398 unseen articles from the same dataset, and built the explanations and the app.

## Learning

| When | What I learned | What I built with it |
| :-- | :-- | :-- |
| Jul to Dec 2026 | Always-on services, device pairing, signed Mac releases | [Kleio](https://github.com/fmckie/kleio), an open-source Mac app |
| Aug to Dec 2026 | Pre-registered experiments, early stopping | [My dissertation](https://github.com/fmckie/Dissertations-supporting-material) on when to stop asking AI models |
| Aug 2026 | Conformal prediction, calibration | [A text detector](https://github.com/fmckie/cw2-short-text-detection) that can decline to answer |
| Aug 2026 | CNNs, ResNet, robustness testing | A stress test for AI-image detectors, with a teammate |
| Jul 2026 | LoRA fine-tuning, measuring uncertainty | [The fake news detector](https://github.com/KP-365/Fake_news), with a team |
| Apr 2026 | Audio features, model ensembles | A model that guesses a song from someone humming it |
| 2024 to 2025 | Python, LangGraph, AI agents | [MD-Pilot](https://md-pilot.com), a research agent behind 85 healthcare articles, each reviewed by a person |

## Where I'm heading

I want to lead research on AI that knows its own limits: **when should it act, think harder or ask for help?**

- **Now:** Kleio for iPhone, and developing the fake news project into a journal paper with my team.
- **Next:** reinforcement learning, starting with agents that have to learn when thinking is worth the cost.
- **Later:** the same question in quantum error correction, where errors pile up while you wait for a better answer.

## Work with me

I'm open to research engineering, applied science and forward-deployed AI roles in London. **[Say hello on X](https://x.com/finnaim1960)**.

<sub><b>Tools:</b> Python, PyTorch, Hugging Face Transformers, scikit-learn, LangGraph, Pydantic AI, pgvector, MCP, FastAPI, Postgres, Redis, Docker, AWS</sub>
