[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md) | [Español](./README.es.md) | [Deutsch](./README.de.md) | [Français](./README.fr.md) | [日本語](./README.ja.md) | [한국어](./README.ko.md) | [Türkçe](./README.tr.md) | [Русский](./README.ru.md)

# Awesome EvoLink AI Music API: 가격, 모델, 예제 및 통합 가이드

<p align="center">
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=banner&utm_campaign=awesome-suno-api">
    <img src="./assets/banner.jpg" alt="Record player with musical notes" width="100%" />
  </a>
</p>

이 실전형 저장소는 개발자가 EvoLink AI Music API pricing을 이해하고, model을 비교하고, 한 번의 API 호출로 AI music generation을 빠르게 통합할 수 있도록 돕습니다.

## Quick Start: 한 번의 API 호출로 EvoLink AI Music API 연결하기

한 번의 API 호출로 EvoLink AI Music API를 사용할 수 있습니다.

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
  <a href="https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">EvoLink AI Music API Pricing 보기</a> ·
  <a href="https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">API Key 받기</a> ·
  <a href="https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api">API 문서 읽기</a>
</p>

## EvoLink AI Music API란?

EvoLink AI Music API는 텍스트 prompt를 기반으로 곡, vocals, lyrics 기반 트랙, instrumental music을 생성할 수 있는 AI 음악 생성 API입니다. EvoLink.ai를 통해 개발자는 통합 API, 투명한 pricing, 프로덕션 친화적인 통합 방식으로 EvoLink AI Music generation을 사용할 수 있습니다.

이 저장소는 다음과 같은 개발자를 위한 것입니다.

- EvoLink AI Music API pricing을 이해하고 싶은 개발자
- EvoLink AI Music API models를 비교하고 싶은 개발자
- 품질, 속도, 비용에 따라 적절한 model을 선택하고 싶은 개발자
- 음악 앱, creator tools, AI workflows에 EvoLink AI Music API를 통합하고 싶은 개발자

## EvoLink AI Music API 모델 및 가격

| 모델 | 모델 ID | 생성 1회당 가격 | 추천 용도 |
|---|---|---:|---|
| V6 | `suno-v6-beta` | 8크레딧(약 $0.118) | 자연스러운 보컬과 음악적 디테일이 필요한 일반 용도 |
| V6 Mini | `suno-v6-mini-beta` | 8크레딧(약 $0.118) | 빠른 반복 작업 |
| V6 Wild | `suno-v6-wild-beta` | 8크레딧(약 $0.118) | 더 과감한 음악적 표현 |

## EvoLink AI Music API 사용 방법

EvoLink AI Music API 사용은 일반적으로 다음 네 단계로 이루어집니다.

1. EvoLink.ai에서 API key 받기
2. 적절한 EvoLink AI Music API model 선택하기
3. `POST /v1/audios/generations` 로 생성 요청 보내기
4. `GET /v1/tasks/{task_id}` 로 결과가 준비될 때까지 task status 확인하기

EvoLink AI Music generation은 비동기 방식입니다. create request는 먼저 task ID를 반환하고, 이후 완료된 오디오 결과를 가져옵니다.

## 요청 모드

### Simple mode
곡 구조를 모델이 자동 생성하도록 하고 싶다면 simple mode를 사용하세요.

```json
{
  "model": "suno-v6-beta",
  "prompt": "A cheerful summer pop song about road trips and freedom"
}
```

### Custom mode
title, style, lyrics, instrumental output을 더 세밀하게 제어하고 싶다면 custom mode를 사용하세요.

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
instrumental 출력이 필요하면 `instrumental`을 `true`로 설정하세요.

```json
{
  "model": "suno-v6-beta",
  "custom_mode": true,
  "instrumental": true,
  "title": "Skyline Drive",
  "style": "cinematic synthwave, uplifting, driving"
}
```

## 작업 흐름

### 1. 생성 task 만들기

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

응답 예시:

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

### 2. task 상태 조회하기

```bash
curl --request GET \
  --url https://api.evolink.ai/v1/tasks/task-unified-xxx-yyy \
  --header "Authorization: Bearer ${EVOLINK_API_KEY}"
```

완료 응답 예시:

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

## 주요 파라미터

| 파라미터 | 타입 | 역할 |
|---|---|---|
| `model` | string | EvoLink AI Music API model 선택 |
| `prompt` | string | prompt 또는 lyrics 입력 |
| `custom_mode` | boolean | 세밀한 제어 활성화 |
| `instrumental` | boolean | instrumental 전용 출력 생성 |
| `title` | string | custom mode에서의 곡 제목 |
| `style` | string | 스타일 또는 장르 가이드 |
| `negative_tags` | string | 피하고 싶은 스타일 또는 특성 |
| `persona_id` | string | 이전에 만든 Persona 재사용 |

## Model 이름 호환성

기존 모델 ID도 계속 사용할 수 있습니다. 매핑은 [API 레퍼런스](./docs/api-reference.md#model-ids)를 참고하세요.

## 언어별 추가 EvoLink AI Music API 예제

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

## EvoLink AI Music API Prompt 작성 팁

더 좋은 EvoLink AI Music API 결과를 얻으려면 prompt에 다음 요소를 포함하는 것이 좋습니다.

- genre
- mood
- instruments
- vocal style
- tempo
- production feel

예시 prompt:

```text
A dreamy indie pop song with soft female vocals, warm analog synths, gentle drums, and an emotional cinematic chorus
```

lyrics를 작성할 때는 `[Verse]`, `[Chorus]`, `[Bridge]` 같은 태그로 구조를 정리하세요.

## 자주 쓰이는 활용 사례

EvoLink AI Music API는 다음과 같은 용도로 사용할 수 있습니다.

- AI 음악 앱
- creator tools
- lyric-to-song workflows
- 소셜 영상 배경음악
- 게임 프로토타입
- podcast 인트로 / 아웃트로
- 브랜드 콘텐츠 생성
- AI 콘텐츠 자동화 파이프라인

## FAQ

### EvoLink AI Music API란 무엇인가요?
EvoLink AI Music API는 prompt 또는 lyrics를 기반으로 곡, vocals, instrumental을 생성하는 AI 음악 생성 API입니다.

### EvoLink AI Music API는 얼마인가요?
세 모델 모두 트랙 길이에 관계없이 생성 1회당 8크레딧(약 $0.118)입니다.

### 어떤 EvoLink AI Music API model이 가장 좋은가요?
먼저 V6를 사용해 보세요. 빠른 반복 작업에는 Mini, 더 과감한 표현에는 Wild를 선택하세요.

### EvoLink AI Music API는 동기식인가요?
아니요. EvoLink AI Music API 생성은 비동기 방식입니다. 먼저 task를 만들고, 이후 `GET /v1/tasks/{task_id}`로 상태를 확인합니다.

### EvoLink AI Music API로 instrumental music도 만들 수 있나요?
네. `instrumental`을 `true`로 설정하면 됩니다. 보통 `custom_mode`와 함께 사용합니다.

### EvoLink AI Music API에서 lyrics를 직접 사용할 수 있나요?
네. custom mode에서는 `prompt` 필드를 lyrics 입력으로 사용할 수 있습니다.

## 관련 링크

- [EvoLink AI Music API Pricing](https://evolink.ai/ai-music-api?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Get API Key](https://evolink.ai/signup?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)
- [Official Documentation](https://evolink.ai/docs/en/api-manual/audio-series/evolink-ai-music/evolink-ai-music-generation?utm_source=github&utm_medium=readme&utm_campaign=awesome-suno-api)

## License

MIT
