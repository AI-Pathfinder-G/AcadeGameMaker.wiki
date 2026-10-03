# 위키 게시 상태

## 2026-10-03 R3 두 문서 병합과 실행 전 실패

[변경 요청 9번](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/9)은 [R3 복구 계약](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/d2f49e4a1ed5843ae803d23c328d39f00e51d01f/docs/specs/work-contracts/2026-10-03-q0-r3-expired-generation-recovery.md)과 [R3 공개권위](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/d2f49e4a1ed5843ae803d23c328d39f00e51d01f/docs/approvals/2026-10-03-q0-execution-public-authority-r3.json)만 병합했다. 병합 개정은 `d2f49e4a1ed5843ae803d23c328d39f00e51d01f`다. 게임 코드와 원시 실행 증거는 게시하지 않았다.

R3는 계획을 한 번 소비한 뒤 첫 실행 전 입력 검사에서 정상 정적 기대행 파일을 잘못 거부해 종료했다. 실제 시험 실행과 결과는 0이며, 이 게시를 회귀 성공으로 간주하지 않는다. R4 복구는 로컬 준비이며 새 키나 새 실행 권한을 발급한 상태가 아니다. 아래 R2 준비 상태는 당시 이력이다.

## 2026-10-03 Q0 문서 병합과 회귀 복구 준비

[변경 요청 7번](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/7)은 Q0 기본 실행 계약과 R1 공개권위를, [변경 요청 8번](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/8)은 R2 복구 계약과 새 공개권위를 각각 두 문서로 원격 병합했다. R2 병합 개정은 `428a7fd710123dad19775e904108440afab1046e`다. [기본 계약](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/428a7fd710123dad19775e904108440afab1046e/docs/specs/work-contracts/2026-10-02-q0-trusted-child-execution.md)과 [R2 복구 계약](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/428a7fd710123dad19775e904108440afab1046e/docs/specs/work-contracts/2026-10-03-q0-r2-schema-and-issuance-recovery.md)의 권위를 유지한다.

R1 서명 전 실패와 R2 서명 후 큐 만료는 각각 보존한다. R2는 서명·독립 검수까지 완료했지만 계획 소비·아홉 회 회귀 시험은 수행하지 않았다. 사용자의 시험 실행 승인은 기존 큐 기한 이후에 도착했다. 같은 시험 범위의 R3 복구는 로컬 준비이며 새 운영키 승인·새 실행·새 공개권위 게시를 완료한 것이 아니다. 이 위키 갱신은 탐색 보기의 상태 보고이며 게임 코드·원시 시험 자료·로컬 R3 명세를 원격에 게시하지 않는다.

아래 항목은 각 작성 당시의 게시 이력이다.

## 2026-09-29 GPT-6 후속 문서·검증 증거 병합 완료

사용자가 문서 91개와 결과·선택·지문 데이터 46개, 총 137개를 정확히 승인했다. [변경 요청 #3](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/3)을 원본 개정 a201f94d63a5769ece032c9e442128ca3352cde8로 원격 main에 병합했다. 실제 병합 개정은 4d864484f75939dcf9c93c055d296613cf1ba1dd이다. 게임 코드·설정·실행 도구·원시 로그는 포함하지 않았다. 아래 게시 대기·인증 차단은 당시 이력이다.

최종 R11 실행 모드 집중 15/15와 독립 검수 및 제한 증거 수용을 게시했다. 편집 모드 240개·내부 377행/91사례·필수 562/51/610 검증과 전체 C3/C4 수용 및 최초 게임 코드 게시 승인 공백은 남아 있다. [현재 구현 상태](Implementation-Status)를 함께 확인한다.
# 이전 게시 이력

## 2026-09-29 문서 변경 요청 원격 병합 완료

사용자 지시로 [문서 정리 변경 요청 #1](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/1)을 원격 main에 병합했다. 실제 병합 개정은 `9b07ec59c6ffc201e7f218857c553ae56610af6a`이다. 아래 초안 생성·인증 차단 상태는 당시 이력이다. 문서 병합은 로컬 게임 코드 전체의 통합이나 C3 전체 수용을 뜻하지 않는다.

## 2026-09-29 변경 요청 생성 완료

사용자가 공식 기기 인증을 직접 승인한 뒤 [문서 정리 변경 요청 #1](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/1)을 초안으로 생성했다. 대상은 main이며 문서 브랜치와 위키 게시 상태를 검토할 수 있다. 변경 요청을 이 채팅에 첨부했고 병합은 수행하지 않았다. 아래 인증 갱신 대기·변경 요청 부재는 이전 시점의 기록이다.

## 2026-09-29 후속 관찰 구현 검증 반영

문서 브랜치와 위키에 사용자 승인 조회 함수의 정확한 후속 지문 승인, C3L 집중 11개와 동일 소스 필수 회귀 고유 613개, 최종 독립 검수·관찰 단위 수용 및 ADR-0036 단계적 수용 순서를 반영한다. R4 시간 초과 이력과 R6 현재 재실행을 구분한다. C3 전체 검증이나 Review C4 구현 완료로 표시하지 않는다. 변경 요청은 여전히 생성하지 못했으며 인증 갱신을 기다린다. 아래 개정 값은 이전 게시 이력이다.

중간 보완 문서 개정 `9c4014e1d448f398de9603fd59754fbad26434a9`와 위키 개정 `06cb91542b4699a8ec7e4654306169122326d20e`는 원격 게시를 완료했다. 최종 수용 상태는 별도 후속 개정으로 게시한다.

## 2026-09-28 게시 준비

이번 정리본은 `codex/documentation-checkpoint-20260928` 문서 브랜치를 원본으로 사용한다. 문서 개정 `4d3fd80079392368f9726e232467f7dd20b36f2a`는 원격 게시됐으며 변경 요청 생성은 인증 갱신 대기 상태다. 아직 병합 전이므로 계약 링크는 해당 브랜치로 연결한다. 아래 2026-08-24 게시 완료·개정 기록은 당시 이력이다.

위키 본문 게시 개정은 `8ea7ee9332779992ae3bf6b5f02d89cd260c7f61`이며 2026-09-28에 원격 게시 성공과 실제 최신 구현 상태 페이지를 확인했다. 독자 페이지 14개와 탐색 파일 1개를 게시했고 위키 내부 연결의 누락은 0개다. 본 기록과 권위 문서 링크 정정은 그 뒤 별도 게시 개정으로 남긴다. 위키 게시 자체는 게임 구현·시험 수용 증거가 아니다.

## Repository publication

- Repository: [AI-Pathfinder-G/AcadeGameMaker](https://github.com/AI-Pathfinder-G/AcadeGameMaker)
- Visibility: Public
- Default branch: `main`
- Initial documentation revision: `5b8d090`
- Latest narrative documentation revision: `7fb211f`
- Wiki package: `wiki/`
- Entry page: `Home.md`
- Navigation: `_Sidebar.md`
- Repository package status: Published
- Checked: 2026-08-24 (Asia/Seoul)

## Native GitHub Wiki status

- Wiki: [AcadeGameMaker Wiki](https://github.com/AI-Pathfinder-G/AcadeGameMaker/wiki)
- Status: Published
- Initial full-package revision: `ca9953376a47d6aa3690d8675004440f96573e63`
- Character-first narrative package revision: `1a0c76b48dde2e2c94b4a88b81cd6ae03a178d6e`
- Published pages: 13 reader pages and `_Sidebar.md`
- Verified: Git push success, 13 reader-page file count, local Markdown links, Wiki-style page targets, and authoritative source links
- Checked: 2026-08-24 (Asia/Seoul)

Wiki는 권위 문서가 아니라 발행·탐색 계층이다. 충돌 시 `CONTEXT.md`, `docs/canon/`, 현재 ADR, Approved 스펙 순으로 원본을 따른다.

## Republish procedure

1. 권위 문서 변경을 먼저 `main`에 반영한다.
2. 대응하는 `wiki/` 요약과 원본 링크를 갱신한다.
3. `wiki/` 전체를 Wiki 전용 Git 저장소에 게시한다.
4. Home, Sidebar, 모든 권위 문서 링크를 검수한다.
5. 게시 revision과 검수일을 이 페이지에 기록한다.

