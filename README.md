# Tamga

[Русская версия](README.ru.md)

Tamga is a website and a Telegram bot for learning Bashkir, a Turkic language spoken mostly in Bashkortostan, Russia. Students translate five short fragments a day. Their answers are compared, and the translations people agree on go into a database that can be used later to train translators and speech tools.

A *tamga* is the mark a Bashkir family used to sign its property.

![Home page: daily goal, level, achievements and recent translations](docs/home.png)

We made it for task 3 of Cyber 102, an all-Russian hackathon, and took third place.

## How a translation gets into the database

1. A teacher uploads a text, or an audio recording with a transcript. The program cuts it into sentences and remembers where each one came from (work, chapter, sentence number, or the seconds in the recording).
2. A student sees a sentence with a ready translation and either confirms it or fixes it. In about 30% of tasks the translation is wrong on purpose. If you confirm a wrong one, the task doesn't count.
3. Every answer is a vote. From three answers on, a version with at least 60% of the votes is accepted. If two strong versions are left, an expert decides.

People rarely write the same translation in the same words, so similar answers are counted together. Case, punctuation and word order are ignored, synonyms are looked up in [`synonyms.txt`](app/synonyms.txt), and forms of one word are merged. The code is in [`app/extra.py`](app/extra.py).

## Decisions behind it

- We plant wrong translations because otherwise it is easiest to press "correct" five times and leave. The check runs on the server, so the page never knows which translation is the wrong one.
- Rankings use points earned from answers. Points can also be spent to bring back a lost streak, and that doesn't lower your place.
- Students join a class with a code from their teacher. The full list of schools in Bashkortostan is too long to scroll through on a phone.
- The site and the bot share one database, so a task finished in Telegram shows up on the site.

There are also roles for teachers, moderators and experts, a class report in CSV, Bashkir text-to-speech, and an export API with docs at `/docs`. The [Russian README](README.ru.md) covers all of it, including how to put it on a server.

## Run it

On Windows, open `start.bat`. It installs what it needs and opens http://127.0.0.1:8000.

By hand, with Python 3.12:

```
python -m venv .venv
.venv\Scripts\activate          # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
cd app
uvicorn main:app --reload
```

Demo accounts are `student@demo.ru`, `teacher@demo.ru`, `expert@demo.ru` and `admin@demo.ru`, password `demo123`. The interface is in Russian and Bashkir.

Tests, from the project folder:

```
pip install -r requirements-dev.txt
python -m pytest -q tests
```

Built with FastAPI, SQLAlchemy, aiogram and plain JavaScript. It uses SQLite locally and PostgreSQL in Docker.

## Team

- Iana Marina: idea, product and system design
- Sofya Grosheva: testing, help with the visual design

The code was written with the help of an AI assistant.

## Data

The phrases come from [Bashkir Trilingual Parallel Phrasebooks](https://huggingface.co/datasets/bashkorttele/trilingual-parallel-phrasebooks-bgpu) (Akmulla Bashkir State Pedagogical University and the Bashkir language foundation, CC BY 4.0). The speech model is [facebook/mms-tts-bak](https://huggingface.co/facebook/mms-tts) (CC BY-NC 4.0, non-commercial use only).
