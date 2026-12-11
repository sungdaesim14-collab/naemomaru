# 감사용 내보내기 패키지 (Audit Export)

ChatGPT 또는 제3자가 **독립적으로 검증**할 수 있도록 최근 발행분과 운영 데이터를
모아둔 곳입니다. 생성일: 2026-12-10.

## 1. 발행된 레포트 원본 (웹 버전)

메일과 동일한 내용이 매 회차 아티팩트로 발행됩니다. 아래 링크는 **읽기 전용 공개
페이지**이므로 그대로 전달하면 됩니다.

| 발행일 | 헤드라인 | 링크 |
|---|---|---|
| 12/10 | SK이노, 인천석화 지분 50% 비톨 매각 협상 | https://claude.ai/artifact/XRcVBSuNdxsNDXX5cd5yoV |
| 12/09 | 오만만 위협등급 '상당' 상향…푸자이라 정박선 40척↓ | https://claude.ai/artifact/KPTUkEhY69SWeAzqcCjzqc |
| 12/08 | 여수 석화 재편 12/10 이사회…이르면 12/18 MOU | https://claude.ai/artifact/KAiNurJRSMU1CKqwnPL6VD |
| 12/07 | 중국 Satellite, 롄윈강 프로필렌 200만t 증설 | *(수동 작성분 — 아티팩트 없음)* |
| 12/06 | UAE 푸자이라 외해 탱커 연쇄 피격 | https://claude.ai/artifact/S93pHEvRY5zhNuzjJEvPWA |
| 12/05 | 울산아로마틱스 PX 100만t 재가동 | https://claude.ai/artifact/Ptmr4cEGRtyvD7mb71C9MV |
| 12/04 | 파나마 네오파나막스 흘수 49ft | https://claude.ai/artifact/BP3cnmS4ATgoEJiRz1FsGG |

12/07은 루틴이 크레딧 소진으로 정지해 수동 작성한 회차입니다(아티팩트 미발행).
메일 원문은 발신함에 있습니다.

## 2. 지표 시계열

`briefs/indicators.csv` — 37열(V2.2.2 스키마). 매 회차 1행.
**2026-12-10 결손 복구 완료** — 11/04~12/06 33일치를 발신함 원본 메일의 `#DATA`
줄에서 복원(10/15~12/10 57행, 결번 없음). 메일에 없던 값(커버 기간, 대한해협,
조회 시각, 10/15~11/03 발송 시각)은 **공란**으로 두었습니다. 열 설명은 `briefs/README.md`.

## 3. 편집 규칙 변경 이력

`briefs/CHANGELOG.md` — 9/16부터의 모든 규칙 변경을 **계기 / 바꾼 것 / 이유**로 기록.
실패 사례(VLCC 스윙 오류, 할당량이 부른 묵은 기사, 휴장일 시세 날조 등)가 날짜와
함께 들어 있습니다. 감사 시 이 파일을 먼저 읽으면 같은 지적의 반복을 피할 수 있습니다.

## 4. `#DATA` 줄 — 기계 판독용 정본

매 회차 메일의 **플레인 텍스트 본문 맨 끝**에 아래 형식 한 줄이 들어갑니다.
HTML 본문에는 없으므로 수신자에게는 보이지 않습니다.

V1 (~12/10):
```
#DATA YYYY-MM-DD|hormuz_tanker_7d=|hormuz_total_7d=|hormuz_asof=|panama_acp=|
panama_pw_7d=|panama_asof=|chem1=|chem2=|sing_vlsfo=|busan_vlsfo=|bunker_asof=|
dubai=|dubai_asof=|krw=|krw_asof=
```
V2.2 (12/11~) — `pv`, ACP 고시일, 대한해협, 출처, 실행·조회 시각, 사건 추가:
```
#DATA YYYY-MM-DD|pv=2.2|hormuz_tanker_7d=|hormuz_total_7d=|hormuz_asof=|
panama_acp=|panama_acp_asof=|panama_pw_7d=|panama_asof=|korea_tanker_7d=|
korea_total_7d=|korea_asof=|chem1=|chem2=|sing_vlsfo=|busan_vlsfo=|bunker_asof=|
dubai=|dubai_asof=|krw=|krw_asof=|src=|run_start_kst=|retrieved_kst=|incident=
```
V2.2.2 (12/12~) — `korea_asof` 뒤에 `krport_ulsan_7d|krport_daesan_7d|krport_gwangyang_7d|krport_yeosu_7d|krport_asof` 추가, `pv=2.2.2`.

발송 시각은 `#DATA`에 넣지 않습니다(Gmail 발신 기록이 정본). 수신은 발신 측에서
확인할 수 없으므로 기본값 `미확인`.

레포 접근이 실패해도 이 줄에서 시계열을 복원할 수 있습니다(10/22~11/03 13일치,
11/04~12/06 33일치를 이 방식으로 전량 복구했습니다).

## 5. 전달 방법

- **아티팩트 링크** — 위 표를 그대로 복사해 전달
- **CSV / CHANGELOG** — 이 레포 `claude/daily-chemical-tanker-briefing-kfuv60` 브랜치
  (비공개 레포이므로, 외부 전달 시에는 파일 내용을 붙여넣거나 별도 공유 필요)
- 감사 결과는 사용자가 채팅으로 전달 → `CHANGELOG.md`에 반영
