<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Finn McKie, Machine Learning and AI Engineer, London. The skyline shows which models my stopping rule would have queried on each of 53 trading days.">
</p>

I’m now finishing my MSc in Artificial Intelligence at **Queen Mary University of London**, where I achieved Distinctions in six of my seven taught modules. Alongside my studies, I built [**Kleio**](https://github.com/fmckie/kleio), a free, open-source Mac application for working with different AI models on the same project.

My research focuses on how early I can identify a likely error in a language model’s answer. In Kleio, I’m investigating whether asking a second model to review AI-generated code reduces the time people spend checking it themselves.

## Machine learning and model uncertainty

Knowing how often a model is wrong is different from knowing when it is wrong. I first encountered this distinction in a machine learning project at Queen Mary. I fine-tuned a language model called DistilBERT to [distinguish human writing from AI-generated text](https://github.com/fmckie/cw2-short-text-detection).

Given twenty words, the model distinguished the two reliably. Given five, it performed no better than chance. I therefore designed the detector to withhold a judgement rather than risk wrongly attributing someone’s writing to AI.

The length of a passage gave me some indication of the risk of error before I ran the detector. In [my MSc dissertation](https://github.com/fmckie/Dissertations-supporting-material), I investigated whether I could anticipate errors in a forecasting task in much the same way.

I asked five language models to predict whether the S&P 500 would rise or fall the following trading day. I took the direction chosen by at least three models as the majority forecast. Recent market movements gave some indication of when the vote would be narrowly divided, but no reliable warning of when the majority would be wrong.

Rather than consult all five models every day, I developed a rule to decide when to ask another model and when to stop. In a replay of 53 trading days, this approach, known as **adaptive querying**, would have required **57% fewer model calls** (113 rather than 265). I could not establish whether it preserved accuracy.

<sub>The skyline above shows the replay. Each column represents one trading day and each lit window a model the rule would have consulted.</sub>

## Automated code review in Kleio

I built Kleio because moving between AI applications often meant explaining the same project several times. Kleio brings research, coding and video creation into one workspace. Users can choose a model for each task and run models locally to keep their work on their Mac.

My dissertation showed me why a second opinion needs to be evaluated. A second model can correct an error, but it can also introduce one. In Kleio, rather than ask two models to write separate solutions, I can assign one to write the code and the other to check it against my original request.

With **Autopilot** enabled, the reviewer explains what needs to change if it finds a bug or a missed requirement. Kleio automatically sends those instructions back to the coding agent and submits the revised code for review.

<sub>I built Kleio on Ken Kai’s [GG Framework](https://github.com/KenKaiii/gg-framework). My contributions include the always-on host, device pairing, custom AI helpers, voice and the iPhone companion. [MIT licence](https://github.com/fmckie/kleio/blob/main/LICENSE).</sub>

## Evaluating Kleio

I have found that I spend less time checking code on my own projects with Autopilot. To measure the effect, I plan to benchmark Kleio’s two-model workflow against single-model configurations of **Claude Code** and **OpenAI Codex**.

I will also run the same tasks in Kleio without review and with one model in both roles. This will help me distinguish the benefit of reviewing the code from that of using a different model to do so.

I will measure task success, elapsed time, manual review time and tokens per successful task. Running the same tests before and after review will allow me to count both the errors the revisions correct and those they introduce.

<details>
<summary>Demonstration: identifying a data leak in a machine learning project</summary>

<p>I deliberately included the test data when training a model to recognise handwritten digits. Its reported accuracy was 100%. In this recording, a single local model in Kleio identified the overlap, corrected the training code and reran the tests. Accuracy on unseen digits was 85.8%. I have shortened the waiting time in the recording.</p>

<a href="https://github.com/fmckie/kleio"><img src="assets/kleio-demo.webp" width="100%" alt="Kleio identifies and corrects a data leak in a digit classifier, then reruns the tests."></a>

</details>

## Work with me

I’m based in London and interested in roles that combine machine learning and AI engineering. I particularly enjoy working with people in fields that are new to me, understanding how they make decisions and building software that helps them check the results. [Get in touch](https://x.com/finnaim1960).

<sub><b>Tools:</b> Python, PyTorch, Hugging Face Transformers, scikit-learn, LangGraph, Pydantic AI, pgvector, MCP, FastAPI, Postgres, Redis, Docker, AWS</sub>
