# 전화영어 성장 리포트 (웹)

피클이 전화영어 회차를 마칠 때마다 갱신하는 성장 리포트 웹 페이지입니다.
`전화영어 성장 리포트` 미니앱과 같은 화면·같은 회차 데이터를 쓰며, 새 회차는 `data.json`에 추가되어 웹에 반영됩니다.

## 주소

- 메인: https://callenglish.github.io/Call-english/
- 학습자 화면으로 바로 열기: `?who=seohyeon` (또는 `uibin`, `iseo`, `doa`, `junho`)
- 단독 공유: `?who=seohyeon&lock=1` — 그 학습자 화면만 보이고, 학습자 선택 드롭다운과 `👥 전체` 버튼이 숨어집니다. (개인 화면의 XP 랭킹 pill `🏆 현재 N위 · N위와 N XP 차`과 베스트 한 마디 말풍선은 그대로 보이며, 랭킹 pill을 누르면 1~5위 전체 순위표가 펼쳐집니다. 읽기 전용이라 다른 학습자 화면으로 이동하지 않습니다.)

## 💸 학원비 본전 검증기

- 위치: 기본 화면 **📊 영어 균형 리포트(5각형 차트) 바로 아래** 접이식 카드 (`#academyToggle`, 기본 접힘, `sessionStorage('phoneEnglish.ui.academyOpen')`).
- 헤더 배지: 등록 전 `미등록` · 모두 대기 `N개 대기` · 검증 결과가 있으면 `소화율 XX% (소화 개수/전체)` — 소화는 `pass`(통과)와 `mid`(보통)을 합친 수입니다.
- 미니앱(`localStorage` `academy_watch_<learner>`)과 웹 비잠금 모드: 학원 교재의 단어·내용을 쉼표(`,`)로 여러 개 입력해 `[등록]`, 항목별 `×`로 삭제.
- 어머님 단독 링크(`?who=<learner>&lock=1`): 입력창·삭제 버튼 없이 `data.json`의 결과만 읽기 전용으로 보여 주며, 항목이 없으면 안내 문구를 보여 줍니다.
- 데이터 모양 (`academy_watch_<learner>` 값과 `data.json`의 `academyWatch[learner]` 또는 `learners[learner].academyWatch` 공통):

```json
{
  "items": [
    { "id": "w1", "keyword": "elephant", "status": "pass", "note": "힌트 없이 'I like elephant!' 문장으로 바로 말함" },
    { "id": "w2", "keyword": "giraffe", "status": "mid", "note": "첫 글자 힌트로 기억" },
    { "id": "w3", "keyword": "swimming", "status": "fail", "note": "복습 필요" }
  ],
  "review": "AI 검증 리뷰 본문",
  "updatedAt": "2026-12-29"
}
```

- `status`: `pending`(⏳ 대기 중) · `pass`(✅ 통과) · `mid`(🟡 보통) · `fail`(🔴 미흡).
- 미니앱에서는 `mini-app state get 5509382d-b5eb-4d10-a809-639fdee01824 academy_watch_<learner>`로 읽고 같은 키에 `mini-app state set`으로 결과를 갱신합니다.

## 🔊 배운 표현 바로 듣기

- 대상: 회차 리포트의 **배운 표현(learned)** 칩에만 듣기 버튼이 붙습니다. 실제 발화(spoken) · 베스트 한 마디(bestQuote) · 친구 한마디(shoutout)에는 버튼이 없습니다.
- **영문 알파벳 `[A-Za-z]`가 있는 표현에만** 듣기 버튼이 붙고, 순수 한글 표현(`기린` 등)에는 붙지 않습니다.
- 누르면 `window.speechSynthesis`로 `en-US` 원어민 음성 · `rate 0.88` 재생. 한글과 섞인 문장(`I like 유부초밥.`)은 영문 위주로 정제(`I like.`)해 읽습니다. 이전 발화는 `speechSynthesis.cancel()`로 멈추고 새로 재생하며, 재생 중인 버튼에는 `is-speaking` 강조가 표시되고 `onend`/`onerror`에서 해제됩니다.
- `&lock=1` 어머님 링크에서도 동일하게 동작합니다. `speechSynthesis`가 없는 구형 웹뷰에서는 오류 없이 "이 기기에서는 음성 재생을 지원하지 않아요" 토스트를 보여 줍니다.

## 👀 전체 새 6종 구경하기

- 위치: `🎁 내가 보유한 새들` 카드 안, 보유 새 목록과 `다음 새 알 고르기` 사이의 접이식 드롭다운 (`#watchToggle` → `#watchPanel`, 기본 접힘, `sessionStorage('phoneEnglish.ui.watchOpen')`).
- 6종(`🐦 하늘새 · 🔥 불꽃새 · 💧 물결새 · ⚡ 번개새 · 🌿 숲속새 · 🌟 별빛새`)을 2열(넓은 화면 3열) 카드로 보여 줍니다. 각 카드에는 전설 왕관새 일러스트 · 이름 · 짧은 설명 · 상태 배지(`키우는 중` / `보유 중` / `미보유`)가 붙습니다.
- 읽기 전용 조회라 `&lock=1` 어머님 링크에서도 그대로 펼쳐 볼 수 있습니다.

## 📖 일반 몬스터 20종 (5속성 × 4종)

- 속성: `🔥 불` · `💧 물` · `🌿 풀` · `⚡ 전기` · `🐉 드래곤` (예전 `빛` 속성이 `드래곤`으로 바뀌었습니다. 예전 `light_01`~`light_04` ID는 `dragon_01`~`dragon_04`로 자동 변환되고, `leaf_01`~`leaf_04`는 `grass_01`~`grass_04`로 변환됩니다.)
- 각 몬스터는 `mon_<영문이름>.png`(색 그림, 512×512)와 `mon_<영문이름>_sil.png`(미획득 슬레이트 실루엣, 512×512) 두 파일을 씁니다. 미획득은 실루엣 + `???` + `미발견`, 획득하면 컬러 그림 + 이름 + ★ 등급이 표시됩니다.
  - 불: `fire_01` 리자몽 `mon_charizard` · `fire_02` 윈디 `mon_arcanine` · `fire_03` 번치코 `mon_blaziken` · `fire_04` 초염몽 `mon_infernape`
  - 물: `water_01` 거북왕 `mon_blastoise` · `water_02` 갸라도스 `mon_gyarados` · `water_03` 대짱이 `mon_swampert` · `water_04` 개굴닌자 `mon_greninja`
  - 풀: `grass_01` 이상해꽃 `mon_venusaur` · `grass_02` 나무킹 `mon_sceptile` · `grass_03` 토대부기 `mon_torterra` · `grass_04` 고릴타 `mon_rillaboom`
  - 전기: `electric_01` 라이츄 `mon_raichu` · `electric_02` 전룡 `mon_ampharos` · `electric_03` 렌트라 `mon_luxray` · `electric_04` 에레키블 `mon_electivire`
  - 드래곤: `dragon_01` 망나뇽 `mon_dragonite` · `dragon_02` 보만다 `mon_salamence` · `dragon_03` 한카리아스 `mon_garchomp` · `dragon_04` 삼삼드래 `mon_hydreigon`
- 회차 `quiz`의 `monsterId` / `rewardId` / `caughtMonsterId`에 위 ID를 넣고 통과하면(`solved`/`passed`/`correct`가 `false`가 아님) 그 회차가 도감에 등록됩니다.

## ⭐ 스페셜 몬스터 13종 (매주 토요일 스페셜 퀴즈)

- 몬스터 도감의 `⭐ 스페셜` 탭에 13종이 **세대별 전국도감 순(1세대 → 2세대 → 3세대)**으로 표시됩니다. 내부 ID(`sp_01`~`sp_13`)는 기존과 같고 표시 번호(`#S01`~`#S13`)만 세대 순으로 다시 매겼습니다. `special_<영문이름>.png`(색 그림, 512×512)와 `special_<영문이름>_sil.png`(미획득 실루엣) 두 파일을 씁니다.
  - 1세대: `#S01` 프리져 `sp_11` `special_articuno` · `#S02` 썬더 `sp_07` `special_zapdos` · `#S03` 파이어 `sp_09` `special_moltres` · `#S04` 뮤츠 `sp_08` `special_mewtwo` · `#S05` 뮤 `sp_05` `special_mew`
  - 2세대: `#S06` 라이코 `sp_04` `special_raikou` · `#S07` 앤테이 `sp_10` `special_entei` · `#S08` 스이쿤 `sp_06` `special_suicune` · `#S09` 루기아 `sp_13` `special_lugia` · `#S10` 칠색조 `sp_12` `special_hooh`
  - 3세대: `#S11` 가이오가 `sp_02` `special_kyogre` · `#S12` 그란돈 `sp_03` `special_groudon` · `#S13` 레쿠쟈 `sp_01` `special_rayquaza`
- 미획득 상태는 슬레이트색 실루엣 + `???` + `토요일 스페셜 퀴즈로 획득` 안내로 보이고, 회차 `quiz`에 `monsterId` / `rewardId` / `caughtMonsterId` 중 하나로 `sp_01`~`sp_13`을 넣고 통과하면(`solved`/`passed`/`correct`가 `false`가 아님) 그 회차의 완료와 함께 컬러 그림과 이름이 열립니다. 예: `"quiz": { "question": "…", "answer": "…", "passed": true, "monsterId": "sp_11" }` (프리져)
- 스페셜은 일반 20종과 따로 셉니다(`일반 N/20 · 스페셜 N/13`). 일반 20종 도감 랭킹·XP 계산은 그대로입니다.
- 도감 상단 배지: `⭐ 매주 토요일 스페셜 퀴즈로 1마리씩 획득!`

## 배포 구조

- GitHub Pages 소스: `gh-pages` 브랜치 `/ (root)` (GitHub Pages 자동 활성화 경로).
- `main` 브랜치와 `gh-pages` 브랜치는 항상 같은 내용으로 함께 푸시합니다.
  - `git push origin HEAD:refs/heads/main HEAD:refs/heads/gh-pages`

## 구성

- `index.html` — 화면 (미니앱 `mini-apps/phone-english-tracker/index.html`을 웹용으로 빌드한 파일)
- `data.json` — 내장 회차 위에 합칠 새 회차 목록 (`extraSessions`)
- `.nojekyll` — GitHub Pages(Jekyll) 처리 생략

페이지는 열릴 때 `./data.json?t=<시각>`을 읽어 내장 회차에 합칩니다. 읽지 못하면 내장 회차만으로 보여 줍니다.

## data.json 형식

```json
{
  "version": 1,
  "updatedAt": "2026-12-28T10:35:00+09:00",
  "extraSessions": {
    "seohyeon": [
      {
        "id": "2026-12-28",
        "date": "2026-12-28",
        "time": "10:00",
        "durationSec": 300,
        "status": "done",
        "stage": "3주 차 · 되묻기",
        "stageStep": 1,
        "learned": ["I want ~", "And you?"],
        "spoken": ["I want pizza.", "And you?"],
        "feedback": "…",
        "nextGoal": "…",
        "grade": "D",
        "gradeNote": "…"
      }
    ],
    "uibin": [],
    "iseo": [],
    "doa": [],
    "junho": []
  }
}
```

- `extraSessions`의 키는 `seohyeon`, `uibin`, `iseo`, `doa`, `junho` 중 하나이며 값은 회차 객체의 배열입니다.
- 회차 필드는 미니앱의 `extra_session_<학습자>_<id>` 값과 같은 형식입니다
  (`date`, `time`, `durationSec`, `status`(`done`/`missed`), `stage`, `stageStep`, `learned`, `spoken`, `spokenNote`, `feedback`, `nextGoal`, `summary`, `shareText`, `reviewKo`, `grade`, `gradeNote`, `bestQuote`, `radar`).
- `bestQuote`(선택)는 히어로 카드 말풍선의 '베스트 한 마디'로 표시됩니다. 없으면 그 회차 `spoken`에서 가장 긴 영어 문장을 보여 줍니다.
- `radar`(선택)는 실력 등급 카드 바로 아래 **📊 영어 균형 리포트(5각형 레이더)** 의 5축 점수입니다 (1.0~5.0): `{ "comprehension", "sentence", "vocab", "spontaneity", "interaction" }` (이해력·문장력·어휘력·자발성·문법). 최신 완료 회차의 `radar`가 차트에 바로 반영되며, `radar`가 없는 회차뿐이면 현재 등급에 맞춘 기본 프로필로 채워집니다.
- 실력 등급은 19단계(`F-` ~ `A+` · `S`)이며, 누적 XP 랭킹은 전체 플레이어 화면과 개인 화면 랭킹 pill에 자동 계산됩니다.
- 내장 회차와 같은 날·같은 시각(`date` + `time`)인 항목, 같은 `id`의 항목은 중복으로 보지 않고 건너뜁니다.
- 전화번호·성명 같은 민감 정보는 넣지 않습니다.

## 갱신 방법

- 새 회차 추가: `python3 github-pages/tools/add_session.py <learner> <YYYY-MM-DD> --json '<회차 JSON>'`
  (data.json 갱신 → 커밋 → main·gh-pages 푸시까지 한 번에)
- 화면(`index.html`) 변경: `python3 github-pages/tools/build_web.py` 로 미니앱 원본에서 다시 빌드 → 커밋 → 위 두 브랜치에 함께 푸시.
