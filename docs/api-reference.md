# EvoLink AI Music API Reference

## Create Audio Generation Task

```http
POST https://api.evolink.ai/v1/audios/generations
Authorization: Bearer ${EVOLINK_API_KEY}
Content-Type: application/json
```

Required:

| Parameter | Type | Description |
|---|---|---|
| `model` | string | Music generation model ID, such as `suno-v6-beta` |
| `prompt` | string | Prompt or lyrics input, unless using instrumental custom mode |
| `custom_mode` | boolean | `false` for simple mode, `true` for title/style/lyrics control |
| `instrumental` | boolean | `false` for vocals, `true` for instrumental output |

Optional:

| Parameter | Type | Description |
|---|---|---|
| `title` | string | Song title in custom mode |
| `style` | string | Genre, mood, instrumentation, or production guidance |
| `negative_tags` | string | Styles or qualities to avoid |
| `vocal_gender` | string | `m` or `f`; increases probability of the requested vocal gender |
| `style_weight` | number | Style adherence weight from `0.0` to `1.0`; `0` is treated as unset |
| `weirdness_constraint` | number | Creativity/experimental weight from `0.0` to `1.0`; `0` is treated as unset |
| `audio_weight` | number | Audio feature weight from `0.0` to `1.0`; `0` is treated as unset |
| `persona_id` | string | Reuses a previously created Persona |
| `persona_model` | string | `style_persona` or `voice_persona` (optional with `persona_id`) |
| `callback_url` | string | HTTPS endpoint for asynchronous task notification |

## Model IDs

| Model | Model ID |
|---|---|
| V6 | `suno-v6-beta` |
| V6 Mini | `suno-v6-mini-beta` |
| V6 Wild | `suno-v6-wild-beta` |

Existing clients can keep their model IDs. The legacy routing is:

| Legacy ID (with or without `-beta`) | Served by |
|---|---|
| `suno-v4`, `suno-v4.5`, `suno-v4.5plus`, `suno-v5`, `suno-v5.5` | V6 |
| `suno-v4.5all` | V6 Mini |

The V6 model IDs listed above can also be used without the `-beta` suffix.

## Query Task Status

```http
GET https://api.evolink.ai/v1/tasks/{task_id}
Authorization: Bearer ${EVOLINK_API_KEY}
```

Use this endpoint until the task is `completed` or `failed`.
