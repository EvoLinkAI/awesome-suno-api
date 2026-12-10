[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API：定價、模型、範例與整合指南

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

這是一個面向開發者的 EvoLink AI Music API 實戰倉庫，幫助你看懂 EvoLink AI Music API pricing、比較不同 model，並用一次 API 呼叫快速接入 AI music generation。

## Quick Start：一行程式碼接入 EvoLink AI Music API

用一次 API 呼叫接入 EvoLink AI Music API。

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
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">查看 EvoLink AI Music API Pricing</a> ·
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">取得 API Key</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">閱讀 API 文件</a>
</p>

## 什麼是 EvoLink AI Music API？

EvoLink AI Music API 是一個 AI 音樂生成 API，可依據文字 prompt 生成歌曲、人聲、基於歌詞的音樂以及純伴奏。透過 EvoLink.ai，開發者可以使用統一 API、透明 pricing 與適合生產環境的接入方式來呼叫 EvoLink AI Music generation。

這個倉庫主要幫助開發者：

- 理解 EvoLink AI Music API pricing
- 比較不同 EvoLink AI Music API models
- 根據品質、速度與成本選擇合適的 model
- 把 EvoLink AI Music API 整合到音樂應用、creator tools 與 AI workflows 中

## EvoLink AI Music API 型號與價格

| 型號 | 型號 ID | 每次生成價格 | 適用情境 |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8 Credits（約 $0.118） | 通用首選，著重自然人聲與音樂細節 |
| V6 Mini | `suno-v6-mini-beta` | 8 Credits（約 $0.118） | 快速迭代 |
| V6 Wild | `suno-v6-wild-beta` | 8 Credits（約 $0.118） | 更大膽的音樂表現 |

## 如何使用 EvoLink AI Music API

使用 EvoLink AI Music API 通常分四步：

1. 在 EvoLink.ai 取得 API key
2. 選擇合適的 EvoLink AI Music API model
3. 向 `POST /v1/audios/generations` 發送生成請求
4. 透過 `GET /v1/tasks/{task_id}` 輪詢任務狀態，直到拿到結果

EvoLink AI Music generation 是非同步的。建立請求會先回傳 task ID，之後再取得完成後的音訊結果。

## 請求模式

### Simple mode
如果你希望模型自動生成歌曲結構，可以使用 simple mode。

```json
{
  "model": "suno-v6-beta",
  "prompt": "A cheerful summer pop song about road trips and freedom"
}
```

### Custom mode
如果你希望控制 title、style、lyrics 或 instrumental output，可以使用 custom mode。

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
如果你只想生成純伴奏，把 `instrumental` 設為 `true`。

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## 任務流程

### 1. 建立生成任務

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

範例回應：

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

### 2. 查詢任務狀態

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

完成後的回應範例：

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

## 重要參數

| 參數 | 類型 | 作用 |
|---|---|---|
| `model` | string | 選擇 EvoLink AI Music API model |
| `prompt` | string | prompt 或 lyrics 輸入 |
| `custom_mode` | boolean | 開啟精細控制模式 |
| `instrumental` | boolean | 生成純伴奏結果 |
| `title` | string | custom mode 下的歌曲標題 |
| `style` | string | 風格或流派描述 |
| `negative_tags` | string | 指定不想要的風格或特徵 |
| `persona_id` | string | 重用之前建立的 Persona |

## Model 名稱相容性

舊型號 ID 依然可用，實際路由請見 [API 參考](./docs/api-reference.md#model-ids)。

## 更多語言的 EvoLink AI Music API 範例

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

## EvoLink AI Music API Prompt 最佳實踐

為了獲得更好的 EvoLink AI Music API 輸出，prompt 建議描述清楚：

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

範例 prompt：

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

如果你在寫歌詞，建議使用 `[Verse]`、`[Chorus]`、`[Bridge]` 這類標籤來組織結構。

## 常見使用場景

EvoLink AI Music API 適合用於：

- AI 音樂應用
- creator tools
- lyric-to-song workflows
- 短影音背景音樂
- 遊戲原型
- podcast 片頭與片尾
- 品牌內容生成
- AI 內容自動化流程

## FAQ

### 什麼是 EvoLink AI Music API？
EvoLink AI Music API 是一個 AI music generation API，可依據 prompt 或歌詞生成歌曲、人聲與純伴奏。

### EvoLink AI Music API 多少錢？
三個型號均按生成計費，每次 8 Credits（約 $0.118），與曲目長度無關。

### 哪個 EvoLink AI Music API model 最好？
建議先用 V6。快速迭代選 Mini，想要更大膽的音樂表現可選 Wild。

### EvoLink AI Music API 是同步的嗎？
不是。EvoLink AI Music API 採用非同步生成流程：先建立 task，再透過 `GET /v1/tasks/{task_id}` 查詢狀態。

### EvoLink AI Music API 可以生成純伴奏嗎？
可以。將 `instrumental` 設為 `true` 即可，通常會搭配 `custom_mode` 一起使用。

### EvoLink AI Music API 可以直接使用歌詞嗎？
可以。在 custom mode 下，`prompt` 欄位可直接作為 lyrics 輸入。

## 相關連結

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get API Key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Official Documentation](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
