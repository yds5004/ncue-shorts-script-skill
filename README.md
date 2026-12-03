# NCue Shorts Script — 유튜브 쇼츠 대본 Claude 스킬

주제 한 줄을 넣으면 **사실 확인을 거친 유튜브 쇼츠 제작 패키지**를 만들어 주는 [Claude](https://claude.ai) 스킬입니다.

```
입력: 에펠탑은 여름에 15cm 커진다던데 사실일까?
출력: 판정(A/B/C) → 사실 확인표(출처 링크) → 질문 사슬 → 장면별 대본
      → 음성용 내레이션 → 제목 3안 · 썸네일 문구 → 설명문 · 고정 댓글 · 해시태그 → 자체 점검
```

> 위 예시에서 스킬은 인터넷에 퍼진 "여름에 15cm 커진다"를 공식 자료와 대조해 바로잡고, 제목을 "에펠탑 꼭대기는 왜 하루에 15cm 원을 그릴까?"로 고칩니다. 전체 출력은 [examples/01-eiffel-tower.md](examples/01-eiffel-tower.md)에서 볼 수 있습니다.

## 왜 만들었나

AI로 쇼츠를 만들 때 가장 많이 틀리는 곳은 영상이 아니라 **대본의 사실**입니다. 이 스킬은 대본을 쓰기 전에 먼저 웹 검색으로 1차 자료를 확인하고, 확정된 답이 없는 주제는 대본을 쓰지 않고 멈춥니다.

- **0단계 판정**: A 확정 / B 부분 합의 / C 미확정(대체 주제 3개 제안)
- **질문 사슬 구조**: 첫 질문의 답이 다음 질문을 낳게 만들어 끝까지 보게 합니다
- **음성용 내레이션 분리**: 괄호 · 기호 · 영문 약어 없이 TTS에 바로 넣을 수 있게
- **화면 지시**: 장면마다 같은 공간 · 같은 대상 · 이 장면의 포인트를 적어 이미지 · 영상 생성 도구에 바로 쓸 수 있게

## 설치

### Claude Code

```bash
git clone https://github.com/yds5004/ncue-shorts-script-skill.git
mkdir -p ~/.claude/skills
cp -r ncue-shorts-script-skill ~/.claude/skills/ncue-shorts-script
```

새 세션에서 "이 주제로 쇼츠 대본 써 줘: …"처럼 요청하면 스킬이 사용됩니다.

### Claude 앱 (claude.ai · 데스크톱)

1. 이 저장소를 내려받아 폴더를 zip으로 압축합니다. (`SKILL.md`가 zip 안 폴더의 맨 위에 있어야 합니다)
2. Claude 앱의 스킬 설정에서 zip을 업로드합니다. 메뉴 위치는 앱 버전에 따라 다를 수 있으니 Claude 도움말을 참고하세요.
3. 대화에서 "쇼츠 대본", "썸네일 문구", "해시태그"를 요청하면 사용됩니다.

> 사실 확인 단계에서 웹 검색을 쓰므로, 웹 검색이 켜진 환경에서 가장 잘 동작합니다.

## 사용 예

```
주제: 왜 비행기는 하늘에서 서로 부딪치지 않을까?
분야: 기계·모빌리티
길이: 60초
```

## 구성

```
SKILL.md                     스킬 본체 (작업 순서와 원칙)
references/script-rules.md   대본 구조 · 문장 · 화면 지시 규칙
references/thumbnail-copy.md 썸네일 문구 · 제목 규칙
references/hashtag-rules.md  해시태그 규칙
references/output-template.md 출력 형식과 자체 점검표
examples/                    완성 출력 예시
```

## 대본 다음 단계까지 자동으로

이 스킬은 **대본과 문구**까지만 만듭니다. 음성 생성, 이미지 · 영상 생성, 자막과 조립까지 한 번에 하고 싶다면
**[NCue 쇼츠 제작 서비스 → ncue.net/studio](https://ncue.net/studio)** 를 이용해 보세요. 주제 → 대본 → 음성 → 이미지 → 영상 → 내보내기를 단계마다 확인하며 만듭니다.

제작 과정과 AI 활용 기록은 블로그 **[ncue.net](https://ncue.net)** 에 정리하고 있습니다.

## 주의

- 생성된 대본의 사실은 출력된 출처로 한 번 더 확인한 뒤 사용하세요.
- 실존 인물 얼굴 · 실명 · 브랜드 로고는 화면 지시에 넣지 않도록 설계되어 있습니다.
- AI로 만든 장면을 올릴 때는 플랫폼의 AI 생성 콘텐츠 표시 정책을 따르세요.

## 라이선스

MIT License — 자유롭게 쓰고 고치고 공유할 수 있습니다.

---

**English summary**: A Claude skill that turns one topic into a fact-checked Korean YouTube Shorts package — verdict, source table, question chain, scene-by-scene script, TTS-ready narration, titles, thumbnail copy, description and hashtags. For full automation (voice, image, video, assembly), see [ncue.net/studio](https://ncue.net/studio).
