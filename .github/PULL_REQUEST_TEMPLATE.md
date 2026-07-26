<!--
PR 제목 형식:  <type>(<scope>): <summary> (SCR-N)
예) feat(rag): 하이브리드 검색 도입 (SCR-204)
SCR-N 은 Plane 시퀀스 — Plane UI 에 보이는 번호.
-->

## 🎯 Why (왜 이 PR을 만들었는가)

<!-- Plane 항목과 동일한 맥락. 1~2문장으로 배경/문제 설명. -->



## 🔧 What (무엇을 바꿨는가)

<!-- 핵심 변경사항을 bullet으로. 1줄당 1변경. -->

- [ ] 변경 1
- [ ] 변경 2
- [ ] 변경 3

## 🧪 How to Test

<!-- 리뷰어가 5분 안에 직접 검증할 수 있도록 단계별로. -->

1. `make dev`
2. <검증 시나리오>
3. <기대 결과>

## 📸 Screenshots / Recording

<!-- UI 변경이 있다면 필수 (CleanShot, Loom, GIF 등). 없으면 "N/A". -->

## ⚠️ Breaking Changes

<!-- 깨지는 변경이 있다면 마이그레이션 가이드를 함께 작성. 없으면 "없음". -->

없음

## 📋 Type of Change

<!-- 해당하는 항목에 [x] -->

- [ ] `feat` — 신규 기능
- [ ] `fix` — 버그 수정
- [ ] `refactor` — 동작 동일, 구조 개선
- [ ] `perf` — 성능 개선
- [ ] `docs` — 문서
- [ ] `test` — 테스트
- [ ] `chore` — 빌드/의존성/잡무
- [ ] `ci` — CI 설정

## ✅ Checklist

- [ ] 셀프 리뷰 완료
- [ ] 변경 라인 수 400줄 이하 (초과 시 분할 권장)
- [ ] 테스트 추가 또는 수정
- [ ] 문서(README/주석) 갱신
- [ ] `.env.example` 갱신 (신규 환경변수가 추가된 경우)
- [ ] Breaking Change가 있다면 마이그레이션 가이드 포함
- [ ] CI 그린

## 🔗 Plane

<!--
부모 항목은 'Closes', 단순 참조는 'Refs'.

자동 Done 은 scraps-infra 에서만 된다 — plane-bridge 가 그 레포만 폴링하며,
브랜치명과 PR 제목에 동일한 SCR-* 가 정확히 하나 있어야 항목을 잡는다.
그 외 레포에서는 머지해도 Plane 은 아무 일도 하지 않으니, 머지 후
plane-ops issue-state 로 직접 Done 처리하고 changed 를 확인할 것.
-->

Closes SCR-N
