# 까봄 (KKABOM)

> 먹기 전에, 한번 까봄. · 먹기 전에 까봄, 먹어보고 같이봄.

바코드·사진·검색으로 포장 식품의 영양성분·원재료·첨가물·알레르기 표시를 같은 기준으로 확인하고, 비슷한 제품과 비교하고, 실제 소비자 경험과 구매처까지 이어주는 식품 정보 플랫폼.

**정보는 객관적으로, 경험은 자유롭게.** 까봄은 식품에 점수·등급·건강 우열·섭취 권고를 매기지 않는다.

## 상태

- 최종 기획·설계 단계 (Phase 0 이전). **애플리케이션 코드, 패키지, 서버, 제휴 가입 없음.**
- 최상위 기준 문서: [docs/master-plan.md](docs/master-plan.md)
- 버전: **마스터플랜 v1.2 확정** (GPT 서비스 방향 승인). 다음 단계: [Phase 0 실행 계획](docs/phase0-plan.md). 구현·출시는 Phase 0 결과 후 별도 승인.
- 기획 리뷰: [Issue #1](https://github.com/qwezxc3810/kkabom/issues/1) (열린 상태 유지)

## 문서

| 문서 | 내용 |
|---|---|
| [master-plan](docs/master-plan.md) | 서비스 정의, 절대 원칙, 기능 구조, 수익·단계 요약, 문서 지도 |
| [strategy](docs/strategy.md) | 시장·경쟁·차별화, 독립 사업성 검토 18문항 |
| [product-spec](docs/product-spec.md) | 기능 명세 |
| [ux](docs/ux.md) | 브랜드, 메뉴·정보구조, 사용자 흐름, 스토리보드 S-01~S-17 |
| [nutrition-standard](docs/nutrition-standard.md) | 영양정보 표시·계산·비교 기준 |
| [data](docs/data.md) | 데이터 출처·검증·OCR·링크 분석·데이터 전략 |
| [commerce](docs/commerce.md) | 구매 연결, 제휴, 직접 제휴, 가격 비교, 광고 분리 |
| [community](docs/community.md) | 같이봄 리뷰·모더레이션 |
| [rewards](docs/rewards.md) | 리뷰·정보 기여 보상, 회원 활동 등급, 혜택몰, 리워드 경제 |
| [business-model](docs/business-model.md) | 수익원, 시뮬레이션, 비용 |
| [architecture](docs/architecture.md) | 기술 스택, DB 설계, 보안, 개인정보, 관리자 |
| [legal-risk](docs/legal-risk.md) | 법적·사업적 위험 |
| [roadmap](docs/roadmap.md) | 단계·보상 게이트·MVP·KPI |
| [phase0-plan](docs/phase0-plan.md) | Phase 0 실행 순서, 나/Claude/GPT 역할 분담, 판정표 |
| [review-response](docs/review-response.md) | 리뷰 반영 이력, 미검증 사항, GPT 재리뷰 쟁점 |

## 기술 (선정안, 미확정)

React + TypeScript PWA → Capacitor 앱 패키징, Supabase(Postgres·Auth·Edge Functions), BarcodeDetector + ZXing, 온디바이스 OCR 우선. Phase 0 검증 후 확정. → [architecture](docs/architecture.md)
