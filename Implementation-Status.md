# 현재 구현 상태

## 2026-10-03 Q0 후속 실행 상태

[변경 요청 9번](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/9)은 R3 공개권위와 복구 계약 두 문서를 병합했다. 사용자 승인 범위에서 새 키 한 개·계획 서명 한 번·발급기 종료·서명 후 독립 검수와 실행 승인 전달 한 번을 수행했다. 계획 소비 기록은 한 개이며, 첫 실행 전 입력 검사에서 승인된 정적 기대행 파일의 `-rows.json` 접미사를 실행 산출물로 오인해 종료했다. 아홉 회 시험은 시작하지 않았고 결과물도 없다. 큐 자식 종료 코드는 2, 외부 소유자 도구의 종료 코드는 1로 구별한다.

실패 기록과 기존 입력 570개는 보존한다. R4에서는 정확한 파일 경로와 기준 지문에 한정한 예외 및 실제 입력의 전후 검사를 로컬에서 준비한다. 소비된 R3 계획·서명·실행 권한은 재사용하지 않으며, 준비·독립 검수가 끝난 뒤 새 세대 한 개의 실행 승인을 별도로 받는다. 현재 회귀 성공이나 전체 수용을 뜻하지 않는다.

다음 R2 기록은 R3 진행 전 상태다.

[변경 요청 7번](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/7)과 [변경 요청 8번](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/8)의 공개권위·계약 문서는 원격 병합됐다. R2에서는 실제 단명 키 한 개의 발급·계획 서명·발급기 종료와 서명 후 독립 검수를 완료했다. 실행 큐는 사용자 승인 대기 중 준비 기한이 만료됐으며, 계획 소비와 실제 회귀 시험은 모두 0이다.

사용자는 같은 로컬 아홉 회 회귀 시험, 시험 건수 합계 1,654건의 실행을 승인했다. 승인 도착 시 기존 큐가 만료되어 R3 복구를 로컬에서 준비한다. 해당 시험 승인에는 새 운영키 발급이 포함되지 않았으며, 기존 서명·큐 신원·기한을 재사용하거나 연장하지 않는다. 새 세대 실행·게임 코드 게시·전체 게임 수용을 완료한 상태로 표시하지 않는다.

아래 C3·C4 수용 기록은 당시 동결된 v19 소스의 증거다. 현재 Q0 복제본의 미실행 회귀 결과를 대신하지 않는다.

## 2026-10-01 게시된 수용 기록

정리 기준: 2026-10-01. 이 위키는 게시·탐색용 보기다. 캐논·결정 기록·승인 명세가 실제 동작과 승인 범위를 소유한다.

[C3·C4 문서 게시 근거 색인](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/verification/2026-10-01-c3-c4-publication-evidence-index.md), [최종 공동 수용](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/approvals/2026-10-01-c3-c4-v15-joint-final-integration-acceptance.md), [독립 검수](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/verification/2026-10-01-c3-c4-v15-final-independent-luna-review.md)를 [변경 요청 #5](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/5)로 병합했다. 이번 변경 요청에는 문서 35개만 포함했다. 게임 코드·자산·설정·원시 Unity 결과·QA 실행 도구는 게시하지 않았다. 원본과 게시본의 차이는 [바이트 대조표](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/verification/2026-10-01-c3-c4-final-publication-byte-map.md)에 기록했다.

| 범위 | 현재 상태 | 판정 경계 |
|---|---|---|
| C1 저장 초기화 | 당시 범위 검증·수용 | 디스크 전용. 실제 메뉴 실행은 별도 |
| C2 메모리·입력 전환 | 당시 범위 검증·수용 | 독립 객체 구성의 당시 소스 증거 |
| C2R 재시작 복구 | 당시 범위 검증·수용 | 별도 작업자 증거 |
| C3L 관찰 단위 | 기존 범위 검증·수용 | 이후 C4 소스 전체의 검증을 대신하지 않음 |
| C3 R11 상위 소유자·취소·재무장 | 선행 단계 수용 후 C4와 공동 최종 수용 | 기존 선행 결과와 현재 v19 소스의 C3 AC007/008 공동 검증을 구분 |
| C4 초기화 실행 연결 | 현재 v19 승인 계약 범위 검증·수용 | v15 순차 검증 9/9 완료. 집중 139·32·5, 선행 91·149·15, 필수 562·51·610 통과 |
| C3/C4 공동 최종 수용 | 완료 | C3 AC007/008과 C4 AC001..010을 아스트라가 명시적으로 판정. 원시 도구 결과의 `WholeAccepted=false`는 보존 |
| 최초 게임 코드 게시 | 미승인 | 현재 501개 후보의 바이트를 새 기준으로 조사 중. 과거 공백 428개와 전이 14개 보존. v2 독립 최종 검수·제한 수용·파일별 허용 목록·깨끗한 복제 검증 필요 |

[ADR-0038](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/adr/0038-forward-provenance-for-initial-code-publication.md)에 따라 현재 후보 바이트를 새 독립 출처 기준으로 삼기로 했다. [문서 변경 요청 #6](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/6)은 이 결정과 [승인된 읽기 전용 계약](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/specs/work-contracts/2026-10-01-initial-code-publication-forward-provenance.md), [v1 실패 결과](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/verification/2026-10-01-initial-code-publication-forward-provenance-result-luna-review.md), [v2 검증 인계](https://github.com/AI-Pathfinder-G/AcadeGameMaker/blob/main/docs/handoffs/2026-10-01-forward-provenance-v2-verification-checkpoint.md) 등 문서 16개만 병합했다. v2 원장의 루나 최종 독립 검수는 사용량 한도로 미완료이며 아스트라 제한 수용과 코드 게시 허용은 없다. 원시 자료와 게임 코드는 원격에 게시하지 않았다.

현재 C4 v15 아홉 실행의 시험 건수 합계는 1,654/1,654 통과했다. 서로 겹치는 선택을 합산했으므로 고유 시험 수가 아니다. C4 필수 행 188/188과 기존 C3 내부 행 377/377이 일치했고, 실패·건너뜀·판정보류와 실제 Unity·QA 도구·바깥 종료값, 입력 1,084개 경로의 전후 차이는 모두 0이었다. 루나 독립 검수의 P0/P1은 0/0이다. 이 수용은 현재 동결 소스의 계약·증거 범위이며 원격 코드 게시 허가는 별도로 남는다.

모델 배정은 아스트라 `gpt-6-astra`, 설계 솔 `gpt-6-sol`, 구현 역할 테라는 별도 `gpt-6-sol`, 독립 검수 루나 `gpt-6-luna`다. 현재 도구에 `gpt-6-terra`가 없어 그 식별자를 사용하지 않는다. 새 작업에 GPT-5.6은 호출하지 않는다. [개발 모델](Development-Model)에 현재 운영 기준을 정리했다.

이전 [문서 변경 요청 #4](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/4)와 그 이전 게시 상태는 역사로 유지한다. [문서 변경 요청 #5](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/5)의 원격 병합 개정은 `9d3e2573cf4a1b6646c4332b349a2a988f8dd827`이고, [문서 변경 요청 #6](https://github.com/AI-Pathfinder-G/AcadeGameMaker/pull/6)의 원격 병합 개정은 `e95bb5169ad2ed08106bd342915d4637a1241263`이다.
