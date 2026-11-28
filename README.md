# PickProject

A Flask app that suggests student projects using skill level, available time, and category, with a local fallback.

## Features

- Generate ideas from student preferences.
- Return a fallback idea when the provider is unavailable.

## Technology

Python, Flask, Requests, and HTML templates.

## Setup and usage

From the repository root, install the dependencies and start Flask. Open `http://127.0.0.1:5000`.

```sh
python -m pip install -r requirements.txt
python -m flask --app api/index.py run
```

Set `OPENROUTER_API_KEY` for provider-generated ideas. Choose a skill level, time budget, and category in the form.

## Development notes

Claude assisted with styling and debugging.

## Preview

[Open the demo](https://pick-project-zeta.vercel.app)
