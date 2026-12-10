[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API: Guía de precios, modelos, ejemplos e integración

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

Este repositorio práctico ayuda a los desarrolladores a entender los precios de EvoLink AI Music API, comparar modelos y conectar AI music generation con una sola llamada API.

## Quick Start: integración de EvoLink AI Music API en una sola llamada

Usa EvoLink AI Music API con una sola llamada API.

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
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Ver precios de EvoLink AI Music API</a> ·
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Obtener API Key</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Leer documentación API</a>
</p>

## ¿Qué es EvoLink AI Music API?

EvoLink AI Music API es una API de generación musical con IA para crear canciones, voces, pistas basadas en letras y música instrumental a partir de prompts de texto. A través de EvoLink.ai, los desarrolladores pueden acceder a EvoLink AI Music generation con una API unificada, precios transparentes y una integración lista para producción.

Este repositorio está pensado para desarrolladores que quieren:

- entender los precios de EvoLink AI Music API
- comparar los modelos de EvoLink AI Music API
- elegir el mejor model según calidad, velocidad o coste
- integrar EvoLink AI Music API en apps musicales, creator tools y AI workflows

## Modelos y precios de EvoLink AI Music API

| Modelo | ID del modelo | Precio por generación | Recomendado para |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8 créditos (aprox. $0.118) | Uso general, con voces naturales y mayor detalle musical |
| V6 Mini | `suno-v6-mini-beta` | 8 créditos (aprox. $0.118) | Iteración rápida |
| V6 Wild | `suno-v6-wild-beta` | 8 créditos (aprox. $0.118) | Una expresión musical más atrevida |

## Cómo usar EvoLink AI Music API

Usar EvoLink AI Music API normalmente implica cuatro pasos:

1. Obtener un API key en EvoLink.ai
2. Elegir el model de EvoLink AI Music API adecuado
3. Enviar una solicitud de generación a `POST /v1/audios/generations`
4. Consultar el estado con `GET /v1/tasks/{task_id}` hasta que el resultado esté listo

EvoLink AI Music generation es asíncrona. La solicitud de creación devuelve primero un task ID y después se consulta el resultado final del audio.

## Modos de solicitud

### Simple mode
Usa simple mode cuando quieras que el modelo genere automáticamente la estructura de la canción.

```json
{
  "model": "suno-v6-beta",
  "prompt": "A cheerful summer pop song about road trips and freedom"
}
```

### Custom mode
Usa custom mode cuando quieras controlar title, style, lyrics o la salida instrumental.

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
Si quieres una salida instrumental, configura `instrumental` como `true`.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## Flujo de tareas

### 1. Crear una tarea de generación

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

Respuesta de ejemplo:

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

### 2. Consultar el estado de la tarea

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

Ejemplo de respuesta completada:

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

## Parámetros importantes

| Parámetro | Tipo | Qué hace |
|---|---|---|
| `model` | string | selecciona el model de EvoLink AI Music API |
| `prompt` | string | entrada de prompt o lyrics |
| `custom_mode` | boolean | activa el control detallado |
| `instrumental` | boolean | genera salida solo instrumental |
| `title` | string | título de la canción en custom mode |
| `style` | string | guía de estilo o género |
| `negative_tags` | string | estilos o rasgos que se deben evitar |
| `persona_id` | string | reutiliza una Persona creada previamente |

## Compatibilidad de nombres de model

Los ID anteriores siguen funcionando. Consulta la [referencia de la API](./docs/api-reference.md#model-ids) para ver su equivalencia.

## Más ejemplos de EvoLink AI Music API por lenguaje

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

## Mejores prompts para EvoLink AI Music API

Para obtener mejores resultados con EvoLink AI Music API, los prompts deberían describir:

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

Ejemplo de prompt:

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

Si escribes lyrics, usa etiquetas como `[Verse]`, `[Chorus]` y `[Bridge]` para organizar la estructura.

## Casos de uso comunes

EvoLink AI Music API puede utilizarse para:

- aplicaciones de música con IA
- creator tools
- lyric-to-song workflows
- música de fondo para vídeos sociales
- prototipos de juegos
- intros y outros de podcasts
- generación de contenido de marca
- pipelines de automatización de contenido con IA

## FAQ

### ¿Qué es EvoLink AI Music API?
EvoLink AI Music API es una API de generación musical con IA para crear canciones, voces e instrumentales a partir de prompts o letras.

### ¿Cuánto cuesta EvoLink AI Music API?
Los tres modelos cuestan 8 créditos (aprox. $0.118) por generación, independientemente de la duración.

### ¿Qué model de EvoLink AI Music API es mejor?
Empieza con V6. Elige Mini para iterar rápido o Wild para una expresión musical más atrevida.

### ¿EvoLink AI Music API es síncrona?
No. La generación en EvoLink AI Music API es asíncrona. Primero creas una task y luego consultas el estado con `GET /v1/tasks/{task_id}`.

### ¿Puedo generar música instrumental con EvoLink AI Music API?
Sí. Configura `instrumental` en `true`, normalmente dentro de `custom_mode`.

### ¿Puedo usar letras con EvoLink AI Music API?
Sí. En custom mode, el campo `prompt` puede usarse como entrada de lyrics.

## Enlaces relacionados

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get API Key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Official Documentation](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
