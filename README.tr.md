[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API: Fiyatlandırma, Modeller, Örnekler ve Entegrasyon Rehberi

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

Bu pratik depo, geliştiricilerin EvoLink AI Music API fiyatlandırmasını anlamasına, modelleri karşılaştırmasına ve AI music generation’ı tek bir API çağrısıyla entegre etmesine yardımcı olur.

## Quick Start: EvoLink AI Music API’yi tek API çağrısıyla entegre et

EvoLink AI Music API’yi tek bir API çağrısıyla kullanın.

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
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">EvoLink AI Music API fiyatlarını görüntüle</a> ·
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">API Key al</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">API dokümanını oku</a>
</p>

## EvoLink AI Music API nedir?

EvoLink AI Music API, metin prompt’larından şarkılar, vocals, lyrics tabanlı parçalar ve instrumental music üretmek için kullanılan bir yapay zekâ müzik üretim API’sidir. EvoLink.ai üzerinden geliştiriciler, birleşik bir API, şeffaf pricing ve production-ready entegrasyon ile EvoLink AI Music generation’a erişebilir.

Bu depo şu geliştiriciler için hazırlandı:

- EvoLink AI Music API pricing’i anlamak isteyenler
- EvoLink AI Music API models karşılaştırmak isteyenler
- kalite, hız veya maliyete göre en iyi model’i seçmek isteyenler
- EvoLink AI Music API’yi müzik uygulamalarına, creator tools ve AI workflows içine entegre etmek isteyenler

## EvoLink AI Music API modelleri ve fiyatları

| Model | Model kimliği | Üretim başına fiyat | Önerilen kullanım |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8 kredi (yaklaşık $0.118) | Doğal vokaller ve daha ayrıntılı müzik için genel amaçlı model |
| V6 Mini | `suno-v6-mini-beta` | 8 kredi (yaklaşık $0.118) | Hızlı yineleme |
| V6 Wild | `suno-v6-wild-beta` | 8 kredi (yaklaşık $0.118) | Daha cesur müzikal anlatım |

## EvoLink AI Music API nasıl kullanılır?

EvoLink AI Music API kullanımı genellikle dört adım içerir:

1. EvoLink.ai üzerinden bir API key almak
2. Doğru EvoLink AI Music API model’ini seçmek
3. `POST /v1/audios/generations` endpoint’ine üretim isteği göndermek
4. Sonuç hazır olana kadar `GET /v1/tasks/{task_id}` ile görev durumunu sorgulamak

EvoLink AI Music generation asenkron çalışır. Create request önce bir task ID döndürür, ardından tamamlanan ses sonucu alınır.

## İstek modları

### Simple mode
Şarkı yapısının model tarafından otomatik oluşturulmasını istiyorsanız simple mode kullanın.

```json
{
  "model": "suno-v6-beta",
  "prompt": "A cheerful summer pop song about road trips and freedom"
}
```

### Custom mode
title, style, lyrics veya instrumental output üzerinde daha fazla kontrol istiyorsanız custom mode kullanın.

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
Instrumental çıktı istiyorsanız `instrumental` alanını `true` yapın.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## Görev iş akışı

### 1. Bir üretim görevi oluşturun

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

Örnek yanıt:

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

### 2. Görev durumunu sorgulayın

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

Tamamlanmış yanıt örneği:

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

## Önemli parametreler

| Parametre | Tür | Ne işe yarar |
|---|---|---|
| `model` | string | EvoLink AI Music API model’ini seçer |
| `prompt` | string | prompt veya lyrics girdisi |
| `custom_mode` | boolean | ayrıntılı kontrolü etkinleştirir |
| `instrumental` | boolean | yalnızca instrumental çıktı üretir |
| `title` | string | custom mode için şarkı başlığı |
| `style` | string | tarz veya tür yönlendirmesi |
| `negative_tags` | string | kaçınılması gereken stiller veya özellikler |
| `persona_id` | string | daha önce oluşturulmuş Persona’yı yeniden kullanır |

## Model adı uyumluluğu

Eski model kimlikleri çalışmaya devam eder. Eşleştirmeler için [API referansına](./docs/api-reference.md#model-ids) bakın.

## Dil bazlı daha fazla EvoLink AI Music API örneği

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

## EvoLink AI Music API için en iyi prompt’lar

Daha iyi EvoLink AI Music API sonuçları almak için prompt içinde şunları tanımlayın:

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

Örnek prompt:

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

lyrics yazıyorsanız yapıyı düzenlemek için `[Verse]`, `[Chorus]` ve `[Bridge]` gibi etiketler kullanın.

## Yaygın kullanım senaryoları

EvoLink AI Music API şu alanlarda kullanılabilir:

- AI müzik uygulamaları
- creator tools
- lyric-to-song workflows
- sosyal video arka plan müziği
- oyun prototipleri
- podcast intro / outro üretimi
- marka içerik üretimi
- AI içerik otomasyon pipeline’ları

## FAQ

### EvoLink AI Music API nedir?
EvoLink AI Music API, prompt veya lyrics girdilerinden şarkılar, vocals ve instrumentaller üreten bir AI music generation API’sidir.

### EvoLink AI Music API ne kadar tutuyor?
Parça süresinden bağımsız olarak üç model de üretim başına 8 kredi (yaklaşık $0.118) tutar.

### En iyi EvoLink AI Music API model’i hangisi?
V6 ile başlayın. Hızlı yineleme için Mini'yi, daha cesur bir müzikal anlatım için Wild'ı seçin.

### EvoLink AI Music API senkron mu?
Hayır. EvoLink AI Music API üretimi asenkrondur. Önce bir task oluşturur, sonra durumu `GET /v1/tasks/{task_id}` ile sorgularsınız.

### EvoLink AI Music API ile instrumental music üretebilir miyim?
Evet. `instrumental` alanını `true` olarak ayarlayın; genellikle `custom_mode` ile birlikte kullanılır.

### EvoLink AI Music API ile lyrics kullanabilir miyim?
Evet. custom mode içinde `prompt` alanı lyrics girdisi olarak kullanılabilir.

## İlgili bağlantılar

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get API Key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Official Documentation](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
