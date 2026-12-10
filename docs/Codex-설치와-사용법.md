# Codex 설치와 사용법

Claude Code 클라우드 세션에서 Codex를 쓰는 방법.

## 새 세션을 열었을 때

1. Codex는 Default 환경의 설정 스크립트(`npm install -g @openai/codex`)로 자동 설치된다.
2. `/codex:setup`을 실행해 상태를 확인한다.
3. 로그인이 필요하다고 나오면 Claude에게 "로그인 시작해줘"라고 말한다.
4. Claude가 주는 링크(https://auth.openai.com/codex/device)를 열고 코드를 입력해 승인한다.

로그인은 세션의 임시 컨테이너에만 남으므로 새 세션마다 다시 해야 한다. 같은 세션 안에서는 한 번이면 된다.

## 연결 테스트

```
/codex:rescue 이 세션이 잘 연결됐는지 확인하는 테스트야. "pong"이라고만 답해줘.
```

`pong`이라고 답하면 정상이다.

## 명령어

| 명령어 | 용도 |
|---|---|
| `/codex:rescue <요청>` | Codex에게 질문하거나 검토를 맡긴다 |
| `/codex:setup` | 설치·로그인 상태 확인 |
| `/codex:setup --enable-review-gate` | 작업을 끝내기 전에 Codex 검토를 자동으로 거치게 한다 |
| `/codex:status` | 백그라운드 작업 진행 상황 확인 |
| `/codex:result` | 끝난 작업 결과 보기 |
| `/codex:cancel` | 작업 취소 |

## `/codex:rescue` 옵션

| 옵션 | 용도 |
|---|---|
| `--background` | 백그라운드에서 실행. 오래 걸리는 작업에 쓴다 |
| `--resume` | 이전 Codex 대화를 이어서 한다 |
| `--fresh` | 새 Codex 대화로 시작한다 |

## 네트워크 설정

Default 환경에서 Codex용으로 허용한 주소: `auth.openai.com`, `api.openai.com`, `chatgpt.com`
