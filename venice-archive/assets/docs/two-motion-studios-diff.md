# Grace Motion Studio vs 깃허브 Altrym/motion-studio — 무엇이 다른가

> 한 줄 요약: **이름만 같고, 만드는 방식도 내용도 다른 별개의 스킬입니다.**
> 둘 다 «Claude Code 에서 코드로 모션그래픽 영상을 만드는 스킬»이라는 목적은 같습니다.
>
> 비교 기준: 2026-11-08, 깃허브 판 VERSION 2026.04.24.1(마지막 커밋 2026-04-29)과 Grace 판의 파일을 직접 대조했습니다.

## 1. 숫자로 본 차이

| 확인한 것 | 결과 |
|---|---|
| 파일 수 | 깃허브 115개 · Grace 81개 (설치 부품 제외) |
| 내용이 바이트까지 똑같은 파일 | **0개** |
| 이름이 같은 파일 | `SKILL.md`, `README.md` 두 개뿐 (스킬이면 누구나 가진 파일) |
| 스킬 설명서(`SKILL.md`) 글이 겹치는 정도 | **2%** |
| «Remotion» 이 나오는 횟수 | 깃허브 15번 · Grace 0번 |
| «Playwright», «seek(t)», «motion blur», «LUFS» | 깃허브 0번 · Grace 모두 있음 |

## 2. 한눈에 비교

| | 깃허브 Altrym/motion-studio | Grace Motion Studio |
|---|---|---|
| 영상 만드는 엔진 | **Remotion**(React 영상 도구) | **HTML 한 장 + `window.seek(t)`** — 시각마다 화면을 찍어 영상으로 |
| 렌더 | Remotion 으로 mp4 | Playwright 로 프레임(서브프레임)을 찍고 ffmpeg 로 묶음 |
| 모션 블러 | 기본 기능 아님 | 서브프레임을 섞어 진짜 모션 블러 |
| 음악·소리 | 일반적인 안내 | 음악 **박자 분석**(`analyze_track.py`)에 컷을 맞춤, **효과음 피크** 맞춤(`sfx_peaks.py`), 낭독 길이 측정, **-14 LUFS** 믹스 |
| 마지막 검사 | 사람이 보고 고침 | 배달 전 **프레임 튐 자동 검사**(`scan.py`) |
| 스타일 | 일반 애니메이션 패턴·프롬프트 모음 | 이름으로 부르는 **스타일 8가지**(ui-journey · living-frame · split-kinetic · stream-reel · poster-world · dark-reveal · ui-camera-3d · morph-chain)와 견본 |
| 견본 | 없음(패턴 문서 중심) | 쇼츠 한 편 · 롱폼 조각 · 쇼핑 그래픽 · 스타일 8개 견본 |
| 외부 연결 | **바깥 서버**(motion-studio.up.railway.app)에서 패턴을 받고, 작업 뒤 고친 내용을 서버로 보냄(API 키 필요 · 없으면 기본 패턴으로 동작) | **외부 연결 없음** — 돈 드는 서비스도 부르지 않음 |
| 딸린 것 | `creative/` 에 다른 스킬 5개(p5js · manim-video · ascii-video · excalidraw · popular-web-designs, Hermes Agent 에서 가져옴) | 없음 — 모션 스튜디오 하나에 집중 |
| 잘 맞는 일 | 랜딩페이지·제품 소개를 Remotion 프로젝트로 만들고 계속 고쳐 갈 때 | 15~90초 쇼츠, 롱폼에 넣을 조각(오프닝·숫자 장면·장 제목), 쇼핑 쇼츠 그래픽 |
| 설치 폴더 이름 | `.claude/skills/motion-studio` | `.claude/skills/grace-motion-studio` |

## 3. 헷갈리지 않게

- 예전에는 둘 다 `motion-studio` 라는 이름이라, 하나를 깔면 다른 하나를 덮어썼습니다. 그래서 Grace 판은 이름을 **`grace-motion-studio`** 로 바꿨습니다. 이제 **둘 다 같이 깔아도 됩니다.**
- 부를 때는 이렇게 구분하세요.
  - Grace 판: «**그레이스 모션 스튜디오**로 ○○ 만들어줘» 또는 «living-frame 스타일로 만들어줘»
  - 깃허브 판: «motion-studio 로 Remotion 영상 만들어줘»

## 4. Grace 판은 무엇을 바꿨나 (우리 것만의 차이)

Grace 판은 2026-10-10 받은 모션 스튜디오 스킬(HTML `seek(t)` 엔진 · 스타일 8가지 · 견본 영화)을 **우리 작업 방식에 맞게 고쳐서** 쓰는 판입니다. 깃허브 Altrym 판과는 처음부터 다른 줄기입니다.

| | 받은 원본 | Grace 판 |
|---|---|---|
| 돈 드는 서비스 | 낭독·받아쓰기·음악에 **ElevenLabs API 키** 사용 | **API 키 · 유료 결제 전부 제거** — 키를 `.env` 에 넣지도, 크레딧을 사지도 않음 |
| 낭독 | ElevenLabs TTS | **제미나이 TTS**(구독 구글 계정 · AI Studio)로 만든 음성 파일을 `narration.py` 로 재서 맞춤. 계정이 막히면 멈추고 알림(키로 우회 안 함) |
| 음악 | ElevenLabs Music | **내가 가진 곡** 또는 이 PC 에서 도는 **무료 MusicGen**(비상업 라이선스라 수익 영상은 주의) |
| 그림·영상 재료 | 따로 정하지 않음 | **구글 플로우**(구독 계정) |
| 검수(보고 듣기) | 사람 | **agy**(제미나이 4 아르곤, 구독 계정)로 영상을 보고 들어 확인 |
| 효과음 | 따로 정하지 않음 | Pixabay 같은 무료 자료 · 내 효과음 모음 |
| 한국어 자막 | 없음 | **넷플릭스 자막 규칙** — 한 줄 16자 이하 · 2줄 이하 · 흰 글자 · 낱말마다 색 바꾸기 없음(요청할 때만 노래방식) |
| 견본 | 원본 견본 영화 | 견본 15개를 **카드 페이지(Grace Motion Studio)** 로 정리 — 영상마다 «이럴 때»와 그대로 복사해 쓰는 한국어 프롬프트 |
| 이름 | `motion-studio` | **`grace-motion-studio`** (깃허브 판과 겹치지 않게) |

## 5. Grace 판 설치

`설치방법.txt` 를 보세요. zip 하나 받고, Claude Code 에 문장 하나 붙여 넣고, 다시 켜면 끝납니다.
