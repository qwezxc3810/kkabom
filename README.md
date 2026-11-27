# 까봄 (가제) — 식품 바코드 성분 스캐너

> 바코드 한 번 찍으면, 이 과자가 몇 점인지 바로 보여주는 앱.
> 프랑스 Yuka(사용자 5천만+)의 한국형 버전.

## 한 줄 컨셉
마트·편의점에서 식품 바코드를 찍으면 **나트륨·당류·포화지방·첨가물**을 한국 기준(1일 영양성분 기준치)으로 계산해 **A~E 등급**과 이유를 보여준다.

## 왜 한국에서?
- 해외 번역 앱은 국내 제품 DB가 빈약하다.
- 식약처 공공 API로 국내 제품 DB를 **0원**으로 시작할 수 있다.
- 한국 소비자 관심사(나트륨, 당류, 아이 간식, 회수 식품)에 맞춘 차별화가 가능하다.

## 문서
| 문서 | 내용 |
|---|---|
| [docs/storyboard.md](docs/storyboard.md) | 화면별 스토리보드 (MVP) |
| [docs/user-flow.md](docs/user-flow.md) | 사용자 흐름도 |
| [docs/scoring.md](docs/scoring.md) | 점수(등급) 산정 기준 |
| [docs/data-sources.md](docs/data-sources.md) | 데이터 소스와 확인할 것 |
| [docs/roadmap.md](docs/roadmap.md) | MVP → 확장 로드맵, 수익 모델 |
| [AGENTS.md](AGENTS.md) | AI(ChatGPT, Claude) 협업용 프로젝트 컨텍스트 |

## 원칙
1. **객관적 수치 우선** — "나쁜 제품" 단정 대신 "나트륨 1일 기준치의 40%"처럼 표시. 점수 기준은 공개.
2. **판매 기능 없음** — 공구·판매 기능은 넣지 않는다 (본업과 분리).
3. **0원 시작** — 무료 API, 무료 호스팅, 온디바이스 OCR.

## 기술 스택 (예정)
- 프론트: React + TypeScript (PWA로 시작 → 반응 보고 앱 패키징)
- 바코드: 브라우저 카메라 + ZXing 계열 라이브러리
- OCR(DB 미등록 제품): 온디바이스 OCR 우선 검토
- 백엔드/DB: 무료 티어 (Supabase 또는 Firebase 중 택1)
