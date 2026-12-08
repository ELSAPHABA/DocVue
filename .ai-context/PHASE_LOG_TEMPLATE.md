# Phase 작업 기록 템플릿

기존 [개발 계획](../docs/Development_Plan.md)의 AI-DLC 운영 규칙 및 [기술 계약](../docs/Technical_Contracts.md)을 따른다. 이 템플릿은 신규 제품 계약이나 Phase 승인으로 간주하지 않는다. Phase별 기록은 `.ai-context/PHASE-XX.md` 등 기존 파일과 충돌하지 않는 경로에 누적하고 CONTEXT에 최신 요약/링크를 반영한다.

## Metadata
- 일시(KST), 개발 Phase(영상 학습 Phase와 구별), 상태(NOT_STARTED / IN_PROGRESS / BLOCKED / COMPLETE), 사용자 승인 범위
- 원격 branch/HEAD, 로컬 HEAD 및 dirty 상태, 기준 CI, 실행 환경/도구 버전
- 읽은 명세·ADR·요구사항 ID(DV-...), 선행 Phase 및 완료 증거

## 범위 및 설계
- 목표, 비목표, 수용 기준, 예상 검증 명령, 의존성과 위험
- 의사결정: 날짜/ID, 대안, 선택 근거, 영향, 승인 여부, ADR/계약 변경 및 호환성
- 사용자 변경/정정은 이전 결정과 최종 상태를 명시

## 작업 진행 (누적)
| 일시 | 작업/요구사항 ID | 구현/변경 파일 | 상태 | 근거/다음 작업 |
|---|---|---|---|---|
| | | | | |

## 장애 및 해결
- 실제 장애인지 의도적 fault injection인지 구분. 환경·명령·오류·종료 코드, 재현, 분석(관찰과 가설 구분), 조치, 재검증 결과, 남은 위험
- 비밀/토큰/개인정보/원시 인증 로그·trace 공개 금지. 실패 및 미해결 이력 삭제 금지.

## 검증 및 Gate
| 수용 기준/ID | 정확한 명령/환경/commit | 결과(PASS/FAIL/SKIP/NOT_RUN) | exit code/측정값/증거 링크 |
|---|---|---|---|
| | | | |

- 단위/계약/통합/E2E/부정 테스트 및 실제 운영 환경과 emulator 구분; Playwright headless만 허용. 기존 HongDev 및 사용자 데이터 보존.
- CI run/job 링크와 정확한 SHA, 변경 파일 및 commit, 검증하지 않은 환경/제약, artifact 위치(공개 안전 범위), cleanup 범위 기록.
- 완료는 모든 해당 필수 Gate의 실제 결과 근거로만 결정; FAIL/SKIP/NOT_RUN을 PASS로 세지 않음. 과거 통과와 최신 재검증 구분. 후속 Phase로 명시적 승인 없이 자동 진입 금지.

## 종료 및 인수인계
- 현재 상태, 완료/미완료 항목, 다음 작업 순서, blocker, 변경 계약/사용자 승인 필요사항
- 로컬/원격 상태 및 CI 확인, 사용자 파일/데이터·서비스 유지 여부, CONTEXT 갱신
