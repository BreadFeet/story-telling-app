# story-telling-app 실행 가이드

장르(Fantasy, Mystery, Romance, Sci-Fi)와 분위기(Happy, Sad, Sarcastic, Funny)를 고르면
AI가 짧은 이야기를 써 주는 Next.js 앱입니다.

이 앱은 OpenAI 서버가 아니라 **내 PC에서 돌아가는 언어 모델 서버**(text-generation-webui)에 연결해서 동작합니다.
그래서 실행하려면 아래 두 가지를 모두 켜 두어야 합니다.

```
[브라우저] → [이 앱 (Next.js, localhost:3000)] → [text-generation-webui API (127.0.0.1:5000)] → [로컬 모델]
```

---

## 1. 준비물

| 필요한 것 | 확인 방법 | 없으면 |
|---|---|---|
| Node.js 18 이상 (작성 당시 v20.15.0) | `node -v` | https://nodejs.org 에서 LTS 설치 |
| npm (Node.js와 함께 설치됨) | `npm -v` | Node.js 설치하면 같이 생김 |
| Git | `git --version` | https://git-scm.com |
| text-generation-webui + 모델 파일 | 아래 2번 참고 | 아래 2번 참고 |

---

## 2. 언어 모델 서버 켜기 (text-generation-webui)

### `http://127.0.0.1:5000/v1` 주소는 어디서 왔나?

- [text-generation-webui](https://github.com/oobabooga/text-generation-webui)는 내 PC에서 오픈소스 언어 모델(Mistral, Vicuna 등)을 돌려 주는 프로그램입니다.
- **API 옵션(`--api`)을 켜고 실행하면** OpenAI와 똑같은 형식의 API 서버를 `5000`번 포트에 열어 줍니다.
  - `127.0.0.1` = 내 컴퓨터 자신 (localhost)
  - `5000` = text-generation-webui의 기본 API 포트
  - `/v1` = OpenAI API와 같은 경로 형식 (`/v1/chat/completions`, `/v1/completions` 등)
- 그래서 앱 코드(`app/api/chat/route.ts`)에서 OpenAI 라이브러리를 쓰면서 `baseURL`만 이 주소로 바꿔서 로컬 모델에 연결합니다.

### 처음 한 번만: 설치

> 설치 방법은 버전마다 조금씩 바뀝니다. 안 되면 text-generation-webui 저장소의 README를 확인하세요.

```powershell
cd C:\원하는\폴더
git clone https://github.com/oobabooga/text-generation-webui
cd text-generation-webui
.\start_windows.bat
```

- 처음 실행하면 GPU 종류(NVIDIA / AMD / CPU 등)를 묻고 필요한 것들을 자동으로 설치합니다. 시간이 꽤 걸립니다.
- 설치가 끝나면 브라우저에서 `http://127.0.0.1:7860` 으로 웹 화면이 열립니다. (이건 사람이 쓰는 화면이고, 앱이 쓰는 API는 5000번입니다.)

### 처음 한 번만: 모델 받기

- 웹 화면의 **Model** 탭에서 Hugging Face 모델 이름을 넣고 Download 하거나,
- `.gguf` 파일을 직접 받아서 모델 폴더에 넣습니다.
  - 버전에 따라 `models/` 또는 `user_data/models/` 폴더입니다.
- 예전에 쓰던 모델 (참고):
  - `mistral-7b-instruct-v0.1.Q4_K_M.gguf` (약 4GB, 이야기 쓰기용으로 추천)
  - `vicuna-7b-v1.5.Q4_K_M.gguf`
  - `mistralai/Mistral-7B-v0.1`

### 매번: API 켜고 실행하기

방법 A. 실행할 때 옵션 붙이기

```powershell
cd C:\...\text-generation-webui
.\start_windows.bat --api
```

방법 B. 항상 API가 켜지게 설정해 두기

- `CMD_FLAGS.txt` 파일(버전에 따라 `user_data/CMD_FLAGS.txt`)을 열고 아래 한 줄 추가 후 저장
  ```
  --api
  ```
- 모델까지 자동으로 불러오려면: `--api --model mistral-7b-instruct-v0.1.Q4_K_M.gguf`

실행 후 할 일:

1. 웹 화면(`http://127.0.0.1:7860`)의 **Model** 탭에서 모델을 고르고 **Load** 클릭
   (모델이 로드되지 않으면 API가 응답하지 않습니다.)
2. 콘솔 창에 `OpenAI-compatible API URL: http://127.0.0.1:5000` 같은 문구가 보이면 성공

### 서버가 잘 켜졌는지 확인

새 PowerShell 창에서:

```powershell
Invoke-RestMethod http://127.0.0.1:5000/v1/models
```

모델 목록이 나오면 정상입니다. 직접 대화도 시험해 볼 수 있습니다:

```powershell
$body = @{ messages = @(@{ role = "user"; content = "Tell me a short story about a cat." }) } | ConvertTo-Json -Depth 5
(Invoke-RestMethod http://127.0.0.1:5000/v1/chat/completions -Method Post -ContentType "application/json" -Body $body).choices[0].message.content
```

**이 창(text-generation-webui 콘솔)은 앱을 쓰는 동안 계속 켜 두어야 합니다.**

---

## 3. 이 앱 실행하기

### 처음 한 번만

```powershell
git clone https://github.com/BreadFeet/story-telling-app.git
cd story-telling-app
npm install
```

- `npm install`: `package.json`에 적힌 라이브러리(next, react, openai, ai 등)를 `node_modules` 폴더에 설치합니다.
  `node_modules`는 GitHub에 올리지 않기 때문에 새로 받을 때마다 한 번 실행해야 합니다.

그다음 프로젝트 폴더에 **`.env.local`** 파일을 만들고 아래 한 줄을 넣습니다.

```
OPENAI_API_KEY=local-dummy-key
```

- OpenAI 라이브러리는 API 키가 없으면 에러를 내기 때문에 넣는 값입니다.
- 로컬 서버는 키를 확인하지 않으므로 **아무 글자나** 넣으면 됩니다. (진짜 OpenAI 키를 넣을 필요 없음)
- `.env.local`은 `.gitignore`에 들어 있어서 GitHub에 올라가지 않습니다.

### 매번

1. text-generation-webui를 `--api`로 켜고 모델 로드 (위 2번)
2. 이 앱 실행:
   ```powershell
   cd story-telling-app
   npm run dev
   ```
3. 브라우저에서 http://localhost:3000 열기
4. 장르와 분위기 고르고 이야기 생성 버튼 클릭
5. 끝낼 때는 각 콘솔 창에서 `Ctrl + C`

### 명령어 정리

| 명령어 | 뜻 |
|---|---|
| `npm install` | 라이브러리 설치 (처음 한 번, 또는 `package.json` 바뀌었을 때) |
| `npm run dev` | 개발 모드로 실행. 코드 고치면 화면에 바로 반영 |
| `npm run build` | 배포용으로 빌드 (`.next` 폴더 생성) |
| `npm run start` | 빌드한 결과 실행 (`build` 다음에) |
| `npm run lint` | 코드 문법/스타일 검사 |

> 참고: `npx create-next-app@latest` 는 **새 프로젝트를 처음 만들 때** 쓰는 명령어입니다.
> 이 프로젝트는 이미 만들어져 있으니 다시 실행할 필요 없습니다.

---

## 4. 코드 구조

```
app/
  page.tsx            # 화면: 장르/분위기 선택 + 결과 표시 (useChat 훅 사용)
  api/chat/route.ts   # 서버: 로컬 모델 API로 요청을 보내고 결과를 스트리밍
  layout.tsx          # 공통 레이아웃
  globals.css         # Tailwind CSS
```

`app/api/chat/route.ts` 핵심 부분:

```ts
const openai = new OpenAI({
  baseURL: "http://127.0.0.1:5000/v1",   // ← 로컬 text-generation-webui 주소
});

const response = await openai.chat.completions.create({
  model: 'gpt-3.5-turbo',  // 로컬 서버는 이 값을 무시하고 "지금 로드된 모델"을 씀
  stream: true,
  messages: [ { role: "system", content: "You are a professional storyteller..." }, ...messages ],
});
```

- 진짜 OpenAI로 바꾸고 싶으면: `baseURL` 줄을 지우고, `.env.local`에 진짜 키를 넣으면 됩니다.
- 포트를 바꿨다면(`--api-port 5001` 등) `baseURL`의 숫자도 같이 바꾸세요.

---

## 5. 문제 해결

| 증상 | 원인 / 해결 |
|---|---|
| `OPENAI_API_KEY environment variable is missing` | `.env.local` 파일이 없음 → 3번 참고 |
| `fetch failed`, `ECONNREFUSED 127.0.0.1:5000` | text-generation-webui가 꺼져 있거나 `--api` 없이 켜짐 |
| 요청은 가는데 응답이 없음/에러 | 웹 화면 Model 탭에서 모델을 Load 안 함 |
| `npm` 을 찾을 수 없음 | Node.js 미설치 → 1번 참고 |
| `Module not found` | `npm install` 안 함 |
| 3000번 포트 사용 중 | 다른 창에서 이미 실행 중이거나 `npm run dev -- -p 3001` 로 다른 포트 사용 |
| 응답이 매우 느림 | GPU 없이 CPU로 돌리는 중이거나 모델이 큼 → 더 작은 `Q4` gguf 모델 사용 |
