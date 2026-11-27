# 기술 · 데이터베이스 · 보안 · 개인정보 · 관리자 설계

상위 기준: [master-plan.md](master-plan.md). **설계 문서일 뿐, 프로젝트 생성·패키지 설치·DB 생성은 하지 않는다.**

## 1. 기술 스택 비교와 선정안

| 영역 | 후보 | 선정안 | 근거 |
|---|---|---|---|
| 클라이언트 | React+TS PWA / React Native / Flutter | **React + TypeScript PWA (Vite)** → Phase 2에 Capacitor로 앱 패키징 | 개발자 기존 숙련도, 웹 공유 링크(맞까봄 카드) 필요, 스토어 비용 0 |
| 백엔드·DB | Firebase / Supabase / 자체 서버 | **Supabase (Postgres + Auth + Edge Functions + Storage)** | 제품·버전·원장 등 관계형 데이터, SQL 집계, Row Level Security, 무료 티어 |
| 바코드 | 브라우저 BarcodeDetector / ZXing(@zxing/browser) / ML Kit | **BarcodeDetector 우선 + ZXing 폴백**, 앱 패키징 후 ML Kit | iOS Safari BarcodeDetector 미지원 가능성 → 폴백 필수 |
| OCR | Tesseract.js / ML Kit Text Recognition v2(한국어) / 클라우드 OCR / 생성형 AI | 웹: Tesseract.js 시험 → 미달 시 **Capacitor 네이티브 시제품**에서 ML Kit 우선 검토 / 제보 보완용 서버 AI 추출(한도) | ML Kit는 Android/iOS SDK라 PWA에서 직접 사용 불가 |
| 공공 데이터 | 실시간 API 프록시 / 주기적 적재 | **주기적 적재(일·주 단위) + 미스 시 API 조회** | 호출 한도·응답 속도·장애 대응 |
| 관리자 | 별도 앱 / Supabase Studio + 간단한 관리자 페이지 | MVP는 **Studio + 최소 검수 페이지** | 1인 개발 비용 |
| 호스팅 | Vercel / Cloudflare Pages / Netlify | 상업 이용이 허용되는 플랜으로 선정 | **Vercel Hobby는 비상업 개인용** — 광고·제휴 수익이 있으면 Pro 등 상업 플랜 비용 재산정. 다른 서비스도 약관 확인 |
| AI 이미지 추출 | 서버 Edge Function → 외부 AI API | 제보 보완용, 규칙 파서 실패 시만 | 사용자별 일 한도, 재시도 1회, 호출 비용 로그, 원본 크기 제한 |

최종 선정은 Phase 0 기술 검증(바코드 인식률, OCR 정확도, 무료 티어 한도) 후 확정.

## 2. 데이터베이스 설계 (논리 모델)

### 2-1. 영역 분리

```
[식품 정보]  products ─< product_versions ─< nutrition_facts
                                         ├─< ingredients ─ additives(사전)
                                         ├─< allergens
                                         └─< field_sources (필드별 출처·갱신일·검수상태)
             product_identifiers (GTIN 등) >─ products
             data_sources (출처 사전·라이선스)
[구매]       sellers ─< seller_listings (product_version, url, 제휴여부)
             price_observations >─ seller_listings  (Phase 3)
             affiliate_links >─ seller_listings
[사용자]     users ─ user_interests, user_profile(선택 연령대), member_tier(활동 등급, 원장에서 계산)
             user_records (도감·관심·비교기록; MVP는 로컬)
[커뮤니티]   reviews ─< review_tags, review_reactions, review_reports
[제보·검수]  submissions(상태, 비회원 제한 토큰 해시) ─< submission_images(해시, EXIF 제거 여부)
             extraction_runs (OCR/AI 추출 결과, 모델·비용·누락 필드 — 공개 DB와 분리)
             moderation_actions (대상 유형·ID, 처리, 사유, 처리자, 시각)
             change_log (식품 데이터 변경 이력, before/after)
[수익]       partners ─< contracts ─< campaigns(광고·쿠폰)
             click_events (서버 기록, 익명 세션) ─ conversion_reports(제휴사 보고, 집계)
             settlements
[포인트]     point_ledger (append-only: 접수대기/승인/확정/회수/교환/환원/소멸, idempotency_key)
             reward_rules (등급·활동별 단가 버전) · reward_budget (확보 예산·일/월 발행 상한·예약액)
             reward_reservations (접수 시 예약: 사용자·대상·단가 버전·금액·상태)
             redemption_outbox (발송 요청·공급자 멱등 키·상태 조회 이력)
             reward_items ─< redemptions (발송 상태, 실패 복구)
[관리]       admin_users, admin_roles, audit_log
```

### 2-2. 핵심 규칙

- 객관 정보 테이블(`products` 계열)과 의견 테이블(`reviews` 계열)은 스키마 단위로 분리. 정렬·비교 쿼리는 `affiliate_links`·`campaigns`를 조인하지 않는다.
- `point_ledger`는 **추가 전용**. 잔액은 원장 합계로 계산하거나 서버 트리거로 갱신. 클라이언트 쓰기 권한 없음.
- 적립·회수·교환은 **원자적 트랜잭션 + 멱등 키**(예: `review:{user}:{product}`, `submission:{id}`). 교환 시 포인트 차감과 발송 요청을 한 트랜잭션 흐름으로 묶고, 발송 실패 시 환원 원장 기록.
- 발행 전 `reward_budget` 잔여 한도 확인. 확정된 적립은 취소하지 않는다.
- `extraction_runs`·개인 OCR 기록은 공개 식품 테이블에 직접 쓰지 않는다. 운영자 승인 함수만 공개 테이블로 반영.
- 판매처 매칭: `seller_listings`에 단품/묶음 수량/구성/매칭 신뢰도 저장. GTIN ≠ 판매 SKU.
- `click_events`·`conversion_reports`·`settlements`는 서버(Edge Function, service role)만 쓰기.
- 모든 식품 데이터 변경은 `change_log`에 기록.
- 상세 컬럼 정의는 Phase 0 이후 `docs/schema.md`로 분리 작성(현재 미작성).

## 3. 보안 설계

| 위험 | 대응 |
|---|---|
| API 키 노출 | 공공 API·제휴 키는 서버 환경변수. 클라이언트 번들에 비밀키 금지. Supabase anon key는 RLS 전제 |
| DB 무단 접근 | 전 테이블 RLS 기본 거부, 필요한 정책만 허용 |
| 계정 탈취 | 소셜 로그인/OTP, 세션 만료, 이상 로그인 알림 |
| 관리자 권한 악용 | 역할 분리(데이터 검수/커뮤니티/제휴·정산), 2단계 인증, `audit_log` |
| 허위 리뷰·제보 | [community.md](community.md) §5, 제보는 원본 사진 검수, 이미지 해시·도용 검사 |
| 비회원 제보 악용 | 상태 조회는 제보별 제한 토큰(해시 저장, 만료), IP·기기 업로드 레이트 리밋, 보상은 회원만 |
| AI 호출 비용 남용 | 사용자·IP 일 한도, 재시도 1회, 이미지 크기 제한, 일 전체 호출 상한 도달 시 자동 차단 |
| AI 프롬프트 인젝션 | 사진·OCR 텍스트는 신뢰하지 않는 입력, 고정 JSON 스키마 검증, AI에 도구·링크 실행 권한 없음, 공개 반영은 운영자 승인 함수만 ([data.md](data.md) §8) |
| 상품권 중복 발송 | outbox + 공급자 멱등 키, 결과 불명 시 상태 조회·정산 대조 후 처리 |
| 보상 예산 초과 | 접수 시 일·월 글로벌 발행 상한을 트랜잭션으로 예약 |
| 포인트 중복·변조 | 원장 추가 전용, 멱등 키(제보 ID당 1회), 서버 계산 |
| 제휴 링크 변조 | 링크는 서버에서 생성·서명, 클라이언트는 링크 ID만 전달 |
| 클릭·전환 조작, 광고 사기 | 서버 측 클릭 기록, 세션·IP 속도 제한, 봇 필터, 이상 패턴 제외 |
| SSRF·악성 URL | 서버에서 임의 URL fetch 하지 않음(파싱만). 필요 시 허용 도메인 목록·사설 IP 차단·리디렉션 미추적 |
| 비정상 리디렉션 | 외부 이동은 허용 판매처 도메인만 |
| 악성 파일·대용량 이미지 | 클라이언트 리사이즈, MIME·크기 검사, EXIF(위치) 제거, 별도 버킷 |
| 과도한 요청·비용 폭증 | 사용자·IP 레이트 리밋, 쿼리·이미지·API 단위 한도와 차단 로직. **예산 알림은 하드캡이 아니므로** 앱 내부 사용량 카운터로 직접 차단 |
| 개인정보 유출 | 최소 수집, 암호화 전송, 로그에 개인정보 미기록 |

백업: **Supabase Free 플랜은 자동 백업 미포함** → 별도 암호화 백업(일 1회 덤프를 외부 스토리지에 저장)과 월 1회 복원 검증. 유료 전환 시 플랜 백업 조건 재확인. 사고 대응 절차 문서화.

### 데이터 흐름: 로컬 기록 vs 공개 공유
- 도감·관심·비교 기록(MVP)은 기기 로컬에만 저장, 서버 전송 없음.
- 맞까봄 공유 시 서버에 **공개 스냅샷**(제품 ID, 검증된 수치, 기준일)만 저장하고 짧은 URL 생성. 개인 기록·계정 정보 미포함.
- 개인 OCR(미검증) 결과를 공유하려면 명시 동의 + "미검증" 표시 + 개인정보 제외. 기본값은 공유 불가.

## 4. 개인정보 보호

- 수집 항목: 계정 식별자, 닉네임, 선택 연령대, 선택 관심사, 식품 기록(MVP 로컬), 리뷰 활동, 포인트 내역.
- 수집 금지: 생년월일, 질병·건강 상태, 소득, 자녀 이름, 정확한 위치.
- 관심사 중 "당류 확인" 등은 건강 정보로 오인될 수 있어 **식품 관심사 표현**으로 한정하고 질환명 선택지를 두지 않는다.
- 비회원: 조회·비교·도감(로컬)·제보(제한 토큰) 이용 가능. 회원: 리뷰, 포인트·등급, 기기 간 동기화.
- 소셜 로그인은 1인 1계정을 보장하지 않는다 → 보상 대상 계정의 추가 확인 수단(휴대폰 인증 등)은 비용·개인정보와 함께 검토.
- 제보 사진의 서버 AI 분석: 사진 속 개인정보 제거 안내, 외부 AI 서비스의 데이터 보관·학습 이용 여부 확인, 처리방침 고지.
- 리워드 배송·구매 인증에 필요한 추가 정보는 목적별 별도 동의, 목적 달성 후 파기.
- 기능: 개인화 해제, 관심사 변경, 기록 삭제·내보내기, 회원 탈퇴(리뷰 처리 방식 고지).
- 만 14세 미만 가입 제한 또는 법정대리인 동의 절차 필요 → [legal-risk.md](legal-risk.md)

## 5. 관리자 시스템

| 영역 | 기능 | 단계 |
|---|---|---|
| 식품 정보 | 등록·수정, 버전 관리, 중복 통합, 출처 관리, 영양·원재료 검수, 오류 신고 처리 | MVP(최소) |
| 커뮤니티 | 리뷰 신고, 숨김·삭제, 이의제기, 계정 제한, 처리 이력 | P1.5 |
| 제휴 | 업체·담당자·계약·수수료율·상품·링크·광고 기간·쿠폰·종료 | P2 |
| 수익 | 유효 클릭, 전환, 승인/대기/취소 거래, 제휴·광고 매출, 정산 예정/실제 | P2 |
| 포인트·등급·혜택몰 | 지급·회수, 등급 재계산, 단가 버전, 사용자 내역, 예산·발행 한도, 교환 가능 부채, 상품·쿠폰, 발송 outbox·상태 조회, 부정 적립 | R1 게이트 전 |

### 자동화 vs 수동

| 자동화 | 수동(운영자) |
|---|---|
| 공공 DB 적재·대조, OCR·AI 추출 단위·합계 검증, 금칙어·연락처 필터, 속도 제한, 중복 제보·이미지 해시 감지, 신고 가중치, 정산 리포트 수집 | 공식 DB와 충돌하는 제보 판단, 명예훼손·의료 주장 판단, 제휴 계약, 이의제기, 부정 적립 최종 판정 |

업무량 추정은 [strategy.md](strategy.md) Q14, [rewards.md](rewards.md) §6 참조.
