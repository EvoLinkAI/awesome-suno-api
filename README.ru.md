[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API: цены, модели, примеры и руководство по интеграции

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

Этот практический репозиторий помогает разработчикам разобраться в EvoLink AI Music API pricing, сравнить models и интегрировать AI music generation одним API-вызовом.

## Quick Start: интеграция EvoLink AI Music API одним API-вызовом

Используйте EvoLink AI Music API одним API-вызовом.

```bash
curl --request POST \
  --url https://api.evolink.ai/v1/audios/generations \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "suno-v6-beta",
    "prompt": "A cheerful summer pop song about road trips and freedom"
  }'
```

<p align="left">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Посмотреть EvoLink AI Music API Pricing</a> ·
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Получить API Key</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Открыть API-документацию</a>
</p>

## Что такое EvoLink AI Music API?

EvoLink AI Music API — это AI API для генерации музыки, которая умеет создавать песни, vocals, tracks на основе lyrics и instrumental music по текстовым prompt’ам. Через EvoLink.ai разработчики получают доступ к EvoLink AI Music generation через unified API, прозрачную pricing и интеграцию, подходящую для production.

Этот репозиторий создан для разработчиков, которым нужно:

- понять EvoLink AI Music API pricing
- сравнить EvoLink AI Music API models
- выбрать лучший model по качеству, скорости или стоимости
- интегрировать EvoLink AI Music API в музыкальные приложения, creator tools и AI workflows

## Модели и цены EvoLink AI Music API

| Модель | ID модели | Цена за генерацию | Подходит для |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8 кредитов (около $0.118) | Универсальная модель с естественным вокалом и детальным звучанием |
| V6 Mini | `suno-v6-mini-beta` | 8 кредитов (около $0.118) | Быстрые итерации |
| V6 Wild | `suno-v6-wild-beta` | 8 кредитов (около $0.118) | Более смелое музыкальное звучание |

## Как использовать EvoLink AI Music API

Обычно работа с EvoLink AI Music API состоит из четырёх шагов:

1. Получить API key на EvoLink.ai
2. Выбрать подходящий EvoLink AI Music API model
3. Отправить запрос на генерацию в `POST /v1/audios/generations`
4. Проверять статус через `GET /v1/tasks/{task_id}`, пока результат не будет готов

EvoLink AI Music generation работает асинхронно. Create request сначала возвращает task ID, а готовый аудиорезультат вы получаете позже.

## Режимы запроса

### Simple mode
Используйте simple mode, если хотите, чтобы модель сама сгенерировала структуру песни.

```json
{
  "model": "suno-v6-beta",
  "prompt": "A cheerful summer pop song about road trips and freedom"
}
```

### Custom mode
Используйте custom mode, если хотите точнее управлять title, style, lyrics или instrumental output.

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
Если вам нужен instrumental output, установите `instrumental` в `true`.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## Workflow задач

### 1. Создание задачи генерации

```bash
curl --request POST \
  --url https://api.evolink.ai/v1/audios/generations \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}" \
  --header 'Content-Type: application/json' \
  --data '{
    "model": "suno-v6-beta",
    "prompt": "A cinematic orchestral song with emotional build-up"
  }'
```

Пример ответа:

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

### 2. Проверка статуса задачи

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

Пример завершённого ответа:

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

## Важные параметры

| Параметр | Тип | Что делает |
|---|---|---|
| `model` | string | выбирает EvoLink AI Music API model |
| `prompt` | string | prompt или ввод lyrics |
| `custom_mode` | boolean | включает более точный контроль |
| `instrumental` | boolean | генерирует только instrumental output |
| `title` | string | название песни в custom mode |
| `style` | string | описание стиля или жанра |
| `negative_tags` | string | стили или особенности, которых нужно избегать |
| `persona_id` | string | повторно использует ранее созданную Persona |

## Совместимость названий model

Прежние ID моделей по-прежнему работают. Сопоставление указано в [справочнике API](./docs/api-reference.md#model-ids).

## Больше примеров EvoLink AI Music API по языкам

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
    prompt: "An uplifting electronic pop track with bright melodies"
  })
});

const task = await createResp.json();
console.log(task);
```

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

  body := []byte(`{"model":"suno-v6-beta","prompt":"A dreamy indie pop song with warm synths"}`)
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

## Лучшие prompt для EvoLink AI Music API

Чтобы получить лучшие результаты от EvoLink AI Music API, prompt должен описывать:

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

Пример prompt:

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

Если вы пишете lyrics, используйте теги вроде `[Verse]`, `[Chorus]` и `[Bridge]` для организации структуры.

## Частые сценарии использования

EvoLink AI Music API подходит для:

- AI music apps
- creator tools
- lyric-to-song workflows
- фоновой музыки для social video
- игровых прототипов
- podcast intro / outro
- генерации брендового контента
- AI content automation pipelines

## FAQ

### Что такое EvoLink AI Music API?
EvoLink AI Music API — это AI music generation API для создания песен, vocals и instrumentals из prompt или lyrics.

### Сколько стоит EvoLink AI Music API?
Все три модели стоят 8 кредитов (около $0.118) за генерацию независимо от длины трека.

### Какой EvoLink AI Music API model лучший?
Начните с V6. Выберите Mini для быстрых итераций или Wild для более смелого звучания.

### EvoLink AI Music API синхронный?
Нет. Генерация EvoLink AI Music API асинхронна. Сначала вы создаёте task, затем проверяете её статус через `GET /v1/tasks/{task_id}`.

### Можно ли генерировать instrumental music через EvoLink AI Music API?
Да. Установите `instrumental` в `true`, обычно вместе с `custom_mode`.

### Можно ли использовать lyrics в EvoLink AI Music API?
Да. В custom mode поле `prompt` может использоваться как ввод для lyrics.

## Полезные ссылки

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get API Key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Official Documentation](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
