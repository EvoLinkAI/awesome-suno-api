[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API : guide des tarifs, modèles, exemples et intégration

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

Ce dépôt pratique aide les développeurs à comprendre les tarifs de EvoLink AI Music API, comparer les modèles et intégrer AI music generation avec un seul appel API.

## Quick Start : intégrer EvoLink AI Music API avec un seul appel API

Utilisez EvoLink AI Music API avec un seul appel API.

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
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Voir les tarifs de EvoLink AI Music API</a> ·
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Obtenir une API Key</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">Lire la documentation API</a>
</p>

## Qu’est-ce que EvoLink AI Music API ?

EvoLink AI Music API est une API de génération musicale par IA permettant de créer des chansons, des voix, des morceaux basés sur des lyrics et de la musique instrumentale à partir de prompts textuels. Avec EvoLink.ai, les développeurs accèdent à EvoLink AI Music generation via une API unifiée, une pricing transparente et une intégration adaptée à la production.

Ce dépôt s’adresse aux développeurs qui veulent :

- comprendre la EvoLink AI Music API pricing
- comparer les EvoLink AI Music API models
- choisir le meilleur model selon la qualité, la vitesse ou le coût
- intégrer EvoLink AI Music API dans des apps musicales, creator tools et AI workflows

## Modèles et tarifs de l’API EvoLink AI Music

| Modèle | ID du modèle | Prix par génération | Usage conseillé |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8 crédits (env. $0.118) | Modèle polyvalent avec des voix naturelles et davantage de détail musical |
| V6 Mini | `suno-v6-mini-beta` | 8 crédits (env. $0.118) | Itération rapide |
| V6 Wild | `suno-v6-wild-beta` | 8 crédits (env. $0.118) | Une expression musicale plus audacieuse |

## Comment utiliser EvoLink AI Music API

L’utilisation de EvoLink AI Music API suit généralement quatre étapes :

1. Obtenir une API key sur EvoLink.ai
2. Choisir le bon EvoLink AI Music API model
3. Envoyer une requête de génération à `POST /v1/audios/generations`
4. Vérifier l’état avec `GET /v1/tasks/{task_id}` jusqu’à ce que le résultat soit prêt

EvoLink AI Music generation est asynchrone. La requête de création renvoie d’abord un task ID, puis vous récupérez ensuite le résultat audio final.

## Modes de requête

### Simple mode
Utilisez le simple mode si vous voulez que le modèle génère automatiquement la structure de la chanson.

```json
{
  "model": "suno-v6-beta",
  "prompt": "A cheerful summer pop song about road trips and freedom"
}
```

### Custom mode
Utilisez le custom mode si vous souhaitez contrôler le title, le style, les lyrics ou la sortie instrumentale.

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
Si vous voulez une sortie instrumentale, définissez `instrumental` sur `true`.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## Workflow des tâches

### 1. Créer une tâche de génération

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

Exemple de réponse :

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

### 2. Vérifier l’état de la tâche

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

Exemple de réponse terminée :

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

## Paramètres importants

| Paramètre | Type | Rôle |
|---|---|---|
| `model` | string | sélectionne le EvoLink AI Music API model |
| `prompt` | string | entrée de prompt ou de lyrics |
| `custom_mode` | boolean | active un contrôle plus fin |
| `instrumental` | boolean | génère une sortie instrumentale uniquement |
| `title` | string | titre du morceau en custom mode |
| `style` | string | indication de style ou de genre |
| `negative_tags` | string | styles ou caractéristiques à éviter |
| `persona_id` | string | réutilise une Persona créée précédemment |

## Compatibilité des noms de model

Les anciens ID restent valides. Consultez la [référence de l’API](./docs/api-reference.md#model-ids) pour voir leur correspondance.

## Plus d’exemples EvoLink AI Music API par langage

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

## Meilleurs prompts pour EvoLink AI Music API

Pour obtenir de meilleurs résultats avec EvoLink AI Music API, les prompts devraient décrire :

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

Exemple de prompt :

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

Si vous écrivez des lyrics, utilisez des balises comme `[Verse]`, `[Chorus]` et `[Bridge]` pour organiser la structure.

## Cas d’usage courants

EvoLink AI Music API peut être utilisée pour :

- applications musicales basées sur l’IA
- creator tools
- lyric-to-song workflows
- musique de fond pour vidéos sociales
- prototypes de jeux
- intros et outros de podcasts
- génération de contenu de marque
- pipelines d’automatisation de contenu IA

## FAQ

### Qu’est-ce que EvoLink AI Music API ?
EvoLink AI Music API est une API de génération musicale par IA permettant de créer des chansons, des voix et des instrumentaux à partir de prompts ou de lyrics.

### Combien coûte EvoLink AI Music API ?
Les trois modèles coûtent 8 crédits (env. $0.118) par génération, quelle que soit la durée du morceau.

### Quel est le meilleur EvoLink AI Music API model ?
Commencez par V6. Choisissez Mini pour itérer rapidement ou Wild pour une expression musicale plus audacieuse.

### EvoLink AI Music API est-elle synchrone ?
Non. La génération EvoLink AI Music API est asynchrone. Vous créez d’abord une task, puis vous interrogez son état via `GET /v1/tasks/{task_id}`.

### Puis-je générer de la musique instrumentale avec EvoLink AI Music API ?
Oui. Définissez `instrumental` sur `true`, généralement avec `custom_mode`.

### Puis-je utiliser des lyrics avec EvoLink AI Music API ?
Oui. En custom mode, le champ `prompt` peut être utilisé comme entrée de lyrics.

## Liens associés

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get API Key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Official Documentation](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
