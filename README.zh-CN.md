[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API：定价、模型、示例与集成指南

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

这是一个面向开发者的 EvoLink AI Music API 实战仓库，帮助你看懂 EvoLink AI Music API pricing、比较不同 model，并用一次 API 调用快速接入 AI music generation。

## Quick Start：一行代码接入 EvoLink AI Music API

用一次 API 调用接入 EvoLink AI Music API。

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
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">获取 API Key</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">阅读 API 文档</a>
</p>

## 什么是 EvoLink AI Music API？

EvoLink AI Music API 是一个 AI 音乐生成 API，可根据文本 prompt 生成歌曲、人声、基于歌词的音乐以及纯伴奏。通过 EvoLink.ai，开发者可以使用统一 API、透明 pricing 和适合生产环境的接入方式来调用 EvoLink AI Music generation。

这个仓库主要帮助开发者：

- 理解 EvoLink AI Music API pricing
- 比较不同 EvoLink AI Music API models
- 根据质量、速度和成本选择合适的 model
- 把 EvoLink AI Music API 集成到音乐应用、creator tools 和 AI workflows 中

## EvoLink AI Music API 型号与价格

| 型号 | 型号 ID | 每次生成价格 | 适用场景 |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8 Credits（约 $0.118） | 通用首选，侧重自然人声和音乐细节 |
| V6 Mini | `suno-v6-mini-beta` | 8 Credits（约 $0.118） | 快速迭代 |
| V6 Wild | `suno-v6-wild-beta` | 8 Credits（约 $0.118） | 更大胆的音乐表达 |

## 如何使用 EvoLink AI Music API

使用 EvoLink AI Music API 通常分四步：

1. 在 EvoLink.ai 获取 API key
2. 选择合适的 EvoLink AI Music API model
3. 向 `POST /v1/audios/generations` 发送生成请求
4. 通过 `GET /v1/tasks/{task_id}` 轮询任务状态，直到拿到结果

EvoLink AI Music generation 是异步的。创建请求会先返回 task ID，之后再获取完成后的音频结果。

## 请求模式

### Simple mode
如果你希望模型自动生成歌曲结构，可以使用 simple mode。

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
如果你只想生成纯伴奏，把 `instrumental` 设置为 `true`。

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## 任务流程

### 1. 创建生成任务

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

示例响应：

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

### 2. 查询任务状态

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

完成后的响应示例：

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

## 重要参数

| 参数 | 类型 | 作用 |
|---|---|---|
| `model` | string | 选择 EvoLink AI Music API model |
| `prompt` | string | prompt 或 lyrics 输入 |
| `custom_mode` | boolean | 开启精细控制模式 |
| `instrumental` | boolean | 生成纯伴奏结果 |
| `title` | string | custom mode 下的歌曲标题 |
| `style` | string | 风格或流派描述 |
| `negative_tags` | string | 指定不想要的风格或特征 |
| `persona_id` | string | 复用之前创建的 Persona |

## Model 名称兼容性

旧型号 ID 仍然可用，具体路由见 [API 参考](./docs/api-reference.md#model-ids)。

## 更多语言的 EvoLink AI Music API 示例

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

## EvoLink AI Music API Prompt 最佳实践

为了获得更好的 EvoLink AI Music API 输出，prompt 里建议描述清楚：

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

示例 prompt：

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

如果你在写歌词，建议用 `[Verse]`、`[Chorus]`、`[Bridge]` 这样的标签来组织结构。

## 常见使用场景

EvoLink AI Music API 适合用于：

- AI 音乐应用
- creator tools
- lyric-to-song workflows
- 短视频背景音乐
- 游戏原型
- podcast 片头和片尾
- 品牌内容生成
- AI 内容自动化流程

## FAQ

### 什么是 EvoLink AI Music API？
EvoLink AI Music API 是一个 AI music generation API，可根据 prompt 或歌词生成歌曲、人声和纯伴奏。

### EvoLink AI Music API 多少钱？
三个型号均按生成计费，每次 8 Credits（约 $0.118），与曲目时长无关。

### 哪个 EvoLink AI Music API model 最好？
建议先用 V6。快速迭代选 Mini，想要更大胆的音乐表现可选 Wild。

### EvoLink AI Music API 是同步的吗？
不是。EvoLink AI Music API 采用异步生成流程：先创建 task，再通过 `GET /v1/tasks/{task_id}` 查询状态。

### EvoLink AI Music API 可以生成纯伴奏吗？
可以。把 `instrumental` 设置为 `true` 即可，通常和 `custom_mode` 一起使用。

### EvoLink AI Music API 可以直接用歌词吗？
可以。在 custom mode 下，`prompt` 字段可以直接作为 lyrics 输入。

## 相关链接

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get API Key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Official Documentation](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
