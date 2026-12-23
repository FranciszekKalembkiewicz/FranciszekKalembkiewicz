## Franciszek Kalembkiewicz

I work in AI Ops. I run language models on our own GPU servers, build the services around them and check that they really do their job.

Things I've worked on so far:

- running and scheduling language, vision, speech and OCR models on GPU servers (vLLM, LiteLLM, Docker)
- comparing language models on real tasks and automating those tests (FastAPI, MLflow)
- finding and masking personal data in Polish documents
- processing documents at scale, from OCR to classification
- reinforcement learning, computer vision and simulation, mostly at university and after hours

My work code sits in a private GitLab. What you see here are my own and university projects.

## Projects

### [pl-pseudonymization](https://github.com/FranciszekKalembkiewicz/pl-pseudonymization)

<img src="assets/pl-pseudonymization.svg" width="400" align="right" alt="Personal data replaced with labels">

My engineering thesis. The service hides personal data in Polish text before the text goes to an external language model, then puts the data back into the answer. On the main test set it found 1,510 of 1,512 pieces of personal data. It can also inflect the restored names, because Polish grammar needs that.

Python, FastAPI, HerBERT, Docker

<br clear="right">

### [minecraft-rl-agent](https://github.com/FranciszekKalembkiewicz/minecraft-rl-agent)

<img src="assets/minecraft-rl-agent.svg" width="400" align="right" alt="Arena with twelve spawn points and growing waves">

An agent that learns to fight on a live Minecraft server. I wrote the server plugin, the training environment and the link between them, then trained separate policies for melee and ranged fights.

Python, Java, Stable-Baselines3, Gymnasium

<br clear="right">

### [document-confidentiality-classifier](https://github.com/FranciszekKalembkiewicz/document-confidentiality-classifier)

<img src="assets/document-confidentiality-classifier.svg" width="400" align="right" alt="Documents sorted into four confidentiality levels">

A student team project with Volvo Group, which I led. It reads a document, assigns one of four confidentiality levels and flags personal data. A classifier decides first and a local language model takes a second look when the classifier isn't sure.

Python, FastAPI, scikit-learn, Presidio, Ollama

<br clear="right">

### [football-season-simulator](https://github.com/FranciszekKalembkiewicz/football-season-simulator)

<img src="assets/football-season-simulator.svg" width="400" align="right" alt="Premier League title odds">

How will the season end? The simulator plays the remaining matches of four European leagues 10,000 times and gives each team its chance of the title, European places and relegation.

Python, pandas, NumPy

<br clear="right">

[LinkedIn](https://www.linkedin.com/in/franciszekkalembkiewicz)
