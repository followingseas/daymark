# daymark — AI 에이전트 지침

개발 용어 사전이다. 사람과 AI 에이전트가 같은 어휘로 대화하게 만드는 것이 목적이다.

> 이 파일이 에이전트 지침의 **정본**이다. 특정 도구에 매이지 않도록 벤더 중립 규약([AGENTS.md](https://agents.md))을 따르며, `CLAUDE.md`는 이 파일을 가리키기만 한다. 지침을 고칠 때는 여기를 고친다.

## 저장소 구조

| 경로 | 내용 | 라이선스 |
|---|---|---|
| `terms/` | 용어 항목 — 마크다운 + 예제 컴포넌트 | CC BY-SA 4.0 |
| `web/` | 뷰어 — 목록·검색·라이브 예제 | MIT |

두 디렉터리는 아직 저장소에 없다. 첫 항목이나 뷰어를 추가할 때 만든다.

## 용어 항목 작성

`terms/<category>/<name>.md` 와 `terms/<category>/<name>.example.tsx` 한 쌍이다.

```yaml
---
name: tooltip                                  # 영문 표준 명칭, 파일명과 일치
korean: 툴팁
aliases: [말풍선, 툴팁창, 도움말 풍선]            # 사람들이 실제로 부르는 말
category: ui/overlay                           # 디렉터리 경로와 일치
confused_with: [popover, helper-text, toast]   # 경계가 애매한 이웃
references:                                    # 출처는 링크로만
  - title: WAI-ARIA Authoring Practices — Tooltip
    url: https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/
---
```

- **`aliases`가 이 사전의 핵심이다.** 사람들이 실제로 쓰는 구어("말풍선")를 담아야 표준 명칭을 거꾸로 찾아낼 수 있다
- **`confused_with`가 그 다음이다.** 툴팁과 팝오버처럼 헷갈리는 것을 구분해주는 게 사전의 실질적인 값어치다
- `category`는 디렉터리 경로와 일치시킨다. **경로가 단일 진실이다**

### 정의는 직접 쓴다

다른 문서(MDN·W3C 등)의 문장을 그대로 옮기지 않는다. 각 문서에는 저마다의 라이선스가 있어, 옮겨 오면 이 저장소의 라이선스와 충돌한다. **읽고 이해한 뒤 자기 문장으로 쓰고, 출처는 `references`에 링크로 단다.**

### 예제 컴포넌트

- props 없는 기본 export 하나 — 뷰어가 일괄 렌더한다
- 의존성 없는 순수 React + Tailwind — 라이브러리를 쓰면 그 라이브러리의 용어에 물든다
- 라이트·다크 양쪽에서 정상으로 보여야 한다
- 동작이 있는 용어는 동작까지 구현한다. 툴팁이라면 실제로 hover·focus에 반응해야 한다
- 용어를 설명하는 최소한으로 만든다. 데모가 아니다

## Git 워크플로우

- GitHub Flow — `main` 단일 브랜치, 작업은 `feature/<이름>` 브랜치에서 PR로
- 커밋 메시지·PR·문서는 한글로 쓴다 (코드 식별자는 영어)
- Conventional Commits — subject 50자 이내, 마침표 없음 (`commitlint.config.mjs`)

## 저장소 관리

커밋 전 `git status`로 의도한 파일만 올라가는지 확인한다.
