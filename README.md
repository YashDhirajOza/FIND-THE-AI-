# Find the AI: AI-generated text detector

<p align="center"><img src="docs/demo.webp" alt="Text pasted into the scanner, then the five-node scan returning AI-Like at 88 percent" width="100%"></p>

**One of these was written in the style of a machine. Which one?**

> **A.** In today's rapidly evolving digital landscape, artificial intelligence stands as a testament to human ingenuity. Furthermore, it is crucial to recognize the multifaceted role that technology plays...

> **B.** Missed the 8:15 bus again. My fault, I stopped to argue with the chai guy about whether India should have batted first, and he is wrong, obviously. So I walked...

<details>
<summary><b>See what the engine said</b></summary>

<br>

| | AI score | Verdict |
|---|---:|---|
| **A** (full text, 62 words) | **87** ± 14 | Strong AI likelihood |
| **B** (full text, 82 words) | **6** ± 7 | Likely human |

A gave itself away: 15 stock phrases in four sentences, all about the same length. B wanders, stops short, and argues with a tea seller.

</details>

![Scan result: 87 percent AI-like, with four separate scores](docs/scan.png)

## The four clues

| Clue | The question it asks |
|---|---|
| **Rhythm** | Do sentence lengths vary, or does every one march in step? |
| **Predictability** | Is each word the one you would have guessed? |
| **Vocabulary** | How many of 24 favourite AI phrases turn up? *Delve. Tapestry. Pivotal.* |
| **Disguise** | Does it look like AI text that was reworded to hide? |

The scores are combined, and a wide disagreement between clues widens the margin of error.

## The feature I like most

**It can say "I don't know."** Below 50 words, or when the clues disagree on a short text, it refuses to give a score. A detector that always answers will sooner or later accuse a real person.

## Run it

**No install:** open `index.html` in a browser. A lighter version of the engine runs on the page.

**With the Python engine:**

```bash
cd backend
pip install fastapi uvicorn pydantic numpy
python test_engine.py
uvicorn server:app --port 8000
```

Open <http://127.0.0.1:8000>. The page finds the engine and switches to it.

## Read this before you trust a score

- The engine uses statistical rules by default. It has hooks for GPT-2 and a trained classifier (`load_models_eagerly=True`), but they are off.
- Accuracy is not proven yet. This repo has no evaluation script, so treat the benchmark panel in the app as a placeholder.
- Formal writing and second-language English can look "too regular". **Never use a score as proof against someone.**

## What is inside

`backend/engine.py` holds the scoring, `backend/server.py` the API, and `app.js` the page. [`AI_COUNCIL_DEBATE.md`](AI_COUNCIL_DEBATE.md) is the design debate, held between imaginary experts.

MIT licensed. Made by [Yash Oza](https://yash-oza.vercel.app). [Project page](https://yash-oza.vercel.app/projects/find-the-ai/).
