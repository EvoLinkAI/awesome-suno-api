[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API: Pricing, Models, Examples, and Integration Guide

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

<p align="center">
  Compare EvoLink AI Music API pricing, choose the right EvoLink AI Music API model, and integrate AI music generation in one API call.
</p>

<p align="left">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">View EvoLink AI Music API pricing</a> ·
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Get your API key</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Read EvoLink AI Music API docs</a>
</p>

## EvoLink Quick Start

Use EvoLink AI Music API in one API call.

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api"><strong>Model Page</strong></a> &nbsp;·&nbsp;
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api"><strong>Docs</strong></a> &nbsp;·&nbsp;
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api"><strong>API Key</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/EvoLinkAI/evolink-media-mcp"><strong>Media MCP</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/EvoLinkAI/awesome-ai-video-models-api-guide"><strong>Video Models</strong></a>
</p>

```bash
export EVOLINK_API_KEY="your_key_here"

curl --request POST \
  --url https://api.evolink.ai/v1/audios/generations \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "suno-v6-beta",
    "custom_mode": false,
    "instrumental": false,
    "prompt": "A cheerful summer pop song about road trips and freedom"
  }'
```

## Full First-Run Flow

EvoLink AI Music generation is asynchronous. A production integration should create a task, store the task ID, poll or receive a callback, and then save the final audio URL.

```bash
export EVOLINK_API_KEY="your_key_here"
bash examples/curl/complete-flow.sh
```

Complete examples:

- [cURL complete flow](./examples/curl/complete-flow.sh)
- [Python complete flow](./examples/python/complete_flow.py)
- [JavaScript complete flow](./examples/javascript/complete-flow.mjs)

## What Is EvoLink AI Music API?

EvoLink AI Music API is an AI music generation API for creating songs, vocals, lyrics-based tracks, and instrumental music from text prompts. Through EvoLink.ai, developers can access EvoLink AI Music generation with a unified API, transparent pricing, and production-friendly integration.

This repository is built for developers who want to:

- understand EvoLink AI Music API pricing
- compare EvoLink AI Music API models
- choose the best EvoLink AI Music API model for quality, speed, or cost
- integrate EvoLink AI Music API into real-world music apps, creator tools, and AI workflows

## EvoLink AI Music API models and pricing

| Model | Model ID | Price per generation | Best for |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8 credits (about $0.118) | General-purpose default for natural vocals and more musical detail |
| V6 Mini | `suno-v6-mini-beta` | 8 credits (about $0.118) | Fast iteration |
| V6 Wild | `suno-v6-wild-beta` | 8 credits (about $0.118) | Bolder musical expression |

## How to Use EvoLink AI Music API

Using EvoLink AI Music API usually involves four steps:

1. Get an API key from EvoLink.ai
2. Choose the right EvoLink AI Music API model
3. Send a generation request to `POST /v1/audios/generations`
4. Poll task status from `GET /v1/tasks/{task_id}` until the result is ready

EvoLink AI Music generation is asynchronous. The create request returns a task ID, and you fetch the completed audio result afterward.

## Request Modes

### Simple mode
Use simple mode when you want the model to generate the song structure automatically.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": false,
  "instrumental": false,
  "prompt": "A cheerful summer pop song about road trips and freedom"
}
```

### Custom mode
Use custom mode when you want more control over title, style, lyrics, or instrumental output.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": false,
  "title": "Summer Dreams",
  "style": "pop, electronic, upbeat",
  "prompt": "[Verse]\nWindows down on the highway tonight\n[Chorus]\nWe are chasing the summer light"
}
```

### Instrumental generation
If you want instrumental output, set `instrumental` to `true`.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## Task Workflow

### 1. Create a generation task

```bash
curl --request POST \
  --url https://api.evolink.ai/v1/audios/generations \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "suno-v6-beta",
    "custom_mode": false,
    "instrumental": false,
    "prompt": "A cinematic orchestral song with emotional build-up"
  }'
```

Example response:

```json
{
  "id": "task-unified-xxx-yyy",
  "object": "audio.generation.task",
  "created": 1774168248,
  "model": "suno-v6-beta",
  "status": "pending",
  "progress": 0,
  "type": "audio"
}
```

### 2. Query task status

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

Example completed response:

```json
{
  "id": "task-unified-xxx-yyy",
  "status": "completed",
  "progress": 100,
  "model": "suno-v6-beta",
  "result_data": [
    {
      "result_id": "4fcc4507-xxxx-xxxx",
      "title": "Summer Dreams",
      "tags": "pop, electronic, upbeat",
      "duration": 142,
      "audio_url": "https://media.evolink.ai/...",
      "image_url": "https://media.evolink.ai/..."
    }
  ],
  "results": [
    "https://media.evolink.ai/..."
  ]
}
```

Detailed lifecycle docs:

- [API Reference](./docs/api-reference.md)
- [Response Schema](./docs/response-schema.md)
- [Error Handling](./docs/errors.md)
- [Callback / Webhook](./docs/callbacks.md)

## Important Parameters

| Parameter | Type | What it does |
|---|---|---|
| `model` | string | selects the EvoLink AI Music API model |
| `prompt` | string | prompt or lyrics input |
| `custom_mode` | boolean | enables fine-grained control |
| `instrumental` | boolean | generates instrumental-only output |
| `title` | string | song title in custom mode |
| `style` | string | style or genre guidance |
| `negative_tags` | string | styles or qualities to avoid |
| `vocal_gender` | string | `m` or `f`; increases probability of requested vocal gender |
| `style_weight` | number | style adherence weight from `0.0` to `1.0` |
| `weirdness_constraint` | number | creativity/experimental weight from `0.0` to `1.0` |
| `audio_weight` | number | audio feature weight from `0.0` to `1.0` |
| `persona_id` | string | reuses a previously created Persona |
| `persona_model` | string | `style_persona` or `voice_persona` (optional with `persona_id`) |

## Model Name Compatibility

Existing model IDs remain supported. See the [API reference](./docs/api-reference.md#model-ids) for their current routing.

## More EvoLink AI Music API Examples by Language

- [Python Example](#evolink-ai-music-api-example-in-python)
- [JavaScript Example](#evolink-ai-music-api-example-in-javascript)
- [TypeScript Example](#evolink-ai-music-api-example-in-typescript)
- [Go Example](#evolink-ai-music-api-example-in-go)

### EvoLink AI Music API Example in Python

```python
import os
import requests
import time

api_key = os.environ["EVOLINK_API_KEY"]
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

create_resp = requests.post(
    "https://api.evolink.ai/v1/audios/generations",
    headers=headers,
    json={
        "model": "suno-v6-beta",
        "custom_mode": false,
        "instrumental": false,
        "prompt": "An uplifting electronic pop track with bright melodies"
    }
).json()

task_id = create_resp["id"]

while True:
    task = requests.get(
        f"https://api.evolink.ai/v1/tasks/{task_id}",
        headers={"Authorization": f"Bearer {api_key}"}
    ).json()
    if task.get("status") == "completed":
        print(task)
        break
    time.sleep(3)
```

### EvoLink AI Music API Example in JavaScript

```js
const createResp = await fetch("https://api.evolink.ai/v1/audios/generations", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.EVOLINK_API_KEY}`,
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    model: "suno-v6-beta",
    custom_mode: false,
    instrumental: false,
    prompt: "An uplifting electronic pop track with bright melodies"
  })
});

const task = await createResp.json();
console.log(task);
```

For production-ready polling and error handling, use [examples/javascript/complete-flow.mjs](./examples/javascript/complete-flow.mjs).

### EvoLink AI Music API Example in TypeScript

```ts
const response = await fetch("https://api.evolink.ai/v1/audios/generations", {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.EVOLINK_API_KEY}`,
    "Content-Type": "application/json"
  },
  body: JSON.stringify({
    model: "suno-v6-beta",
    custom_mode: true,
    instrumental: true,
    title: "City Lights",
    style: "cinematic electronic"
  })
});

const data = await response.json();
console.log(data);
```

### EvoLink AI Music API Example in Go

```go
package main

import (
  "bytes"
  "fmt"
  "net/http"
  "os"
)

func main() {
  apiKey := os.Getenv("EVOLINK_API_KEY")
  if apiKey == "" {
    panic("Set EVOLINK_API_KEY first")
  }

  body := []byte(`{"model":"suno-v6-beta","custom_mode":false,"instrumental":false,"prompt":"A dreamy indie pop song with warm synths"}`)
  req, _ := http.NewRequest("POST", "https://api.evolink.ai/v1/audios/generations", bytes.NewBuffer(body))
  req.Header.Set("Authorization", "Bearer "+apiKey)
  req.Header.Set("Content-Type", "application/json")

  resp, err := http.DefaultClient.Do(req)
  if err != nil {
    panic(err)
  }
  defer resp.Body.Close()
  fmt.Println(resp.Status)
}
```

## Best Prompts for EvoLink AI Music API

For better EvoLink AI Music API output, prompts should describe:

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

Example prompt:

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

If you are writing lyrics, structure them with tags like `[Verse]`, `[Chorus]`, and `[Bridge]`.

## Common Use Cases

EvoLink AI Music API can be used for:

- AI music apps
- creator tools
- lyric-to-song workflows
- social video background music
- game prototypes
- podcast intros and outros
- branded content generation
- AI content automation pipelines

## FAQ

### What is EvoLink AI Music API?
EvoLink AI Music API is an AI music generation API for creating songs, vocals, and instrumentals from prompts or lyrics.

### How much does EvoLink AI Music API cost?
All three models cost 8 credits (about $0.118) per generation, independent of track length.

### Which EvoLink AI Music API model is best?
Start with V6. Choose Mini for fast iterations or Wild for a bolder result.

### Is EvoLink AI Music API synchronous?
No. EvoLink AI Music API generation is asynchronous. You create a task first, then query task status via `GET /v1/tasks/{task_id}`.

### Can I generate instrumental music with EvoLink AI Music API?
Yes. Set `instrumental` to `true`, typically in `custom_mode`.

### Can I use lyrics with EvoLink AI Music API?
Yes. In custom mode, the `prompt` field can be used as lyrics input.

## Related Links

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get your API key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Read EvoLink AI Music API docs](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
