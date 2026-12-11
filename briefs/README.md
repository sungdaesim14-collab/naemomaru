# Chemical Tanker Daily Brief

한국 화주 대상 **케미컬 탱커(파슬 탱커)** 용선 브로킹 데스크용 조간 브리프.
전날(KST 00:00–24:00)을 커버해 매일 아침 발행한다.

> ⚠️ **이 문서는 2026-09 초판 기준이며 일부 내용이 낡았습니다.**
> 실제로 실행되는 규칙은 Claude Routine 프롬프트(`trig_01Aj92b9QiCwQgWE8T7M7zhr`)이고,
> 무엇을 왜 바꿨는지는 [CHANGELOG.md](CHANGELOG.md)에 있습니다.
> 충돌하면 **루틴 프롬프트 > CHANGELOG > 이 문서** 순으로 따릅니다.
> (현재 낡은 부분: 한눈에 항목 수, "브로커 해석" 라벨, 체크포인트 개수,
> CPP 스필오버 각주, 목차 레일, USG·MEG 발 항로 — 모두 이후 회차에서 변경됨)

## 발행 스케줄

| 항목 | 값 |
|---|---|
| 발행 | 매일 08:45 KST 착수 → 09시경 도착 |
| Routine cron | `45 23 * * *` (UTC) |
| 실행 | 매 회차 새 세션 |
| 알림 | 푸시 + 이메일 |
| 산출물 | Claude Artifact (1일 1건, 아카이브 누적) |

claude.ai Routines UI에서 시각 변경·일시정지·프롬프트 수정 가능.
KST → UTC 환산 필요(KST = UTC+9, 자정을 넘기면 요일 필드도 이동).

## 편집 원칙 (넷 다 필수)

### 1. 케미컬 탱커가 주인공, CPP는 아니다
MR·LR·핸디막스는 **CPP 마켓**이다. Scorpio·Torm·Hafnia 등 CPP 선사의 TCE·기간용선
수치를 헤드라인·지표 밴드·시황 표에 올리지 않는다. CPP는 **스윙 톤수**(코티드 톤수가
CPP↔케미컬을 오가는 경로)라는 드라이버로서만, 시황 섹션 하단 "CPP 스필오버" 각주
한 문단에 넣는다.

다루는 범위:
- **선형** IMO II 스테인리스(<25k) / 25–45k / 45–55k IMO III 에폭시·마린라인 코티드
- **화물** 메탄올, MEG·글리콜, 에탄올, 가성소다, 스티렌, 아크릴로니트릴, 페놀,
  벤젠·자일렌 등 방향족, 황산, 팜유·식용유
- **항로** USG→아시아, MEG→극동, 유럽→아시아, Intra-Asia, 동남아→한국
- **지표** ODFIX, Clarksons 케미컬 탱커 스팟·TC 지수, COA 비중·리프라이싱,
  파슬 스팟 호가·선복(space)
- **선사** Stolt-Nielsen, Odfjell, MOL Chemical Tankers, Iino, Navig8 Chemicals,
  Ace Quantum, Womar, Nordic Tankers, Hansa Tankers + 국내(KSS해운, 흥아해운,
  장금상선, 태영상선)

### 2. 직접 확인된 것만 싣는다
"데이터 제한 / 확인 불가 / 추정 / 특이사항 없음" 행, 날짜·출처 불명 수치,
근거 없는 정성적 서술, 하단 "데이터 한계" 박스 — 전부 쓰지 않는다.
확인된 항목이 적으면 **브리프가 짧아지는 것이 정답**. 섹션에 확인된 내용이
없으면 섹션을 통째로 뺀다. Baltic Exchange는 네트워크 차단이며, 그 사실을
적지 말고 해당 항목만 뺀다.

### 3. 출처는 인라인
별도 "출처" 섹션 없음. 모든 수치·사실·표 셀 옆에 링크 칩을 단다.

```html
<a class="s" href="URL">매체명 9/3</a>
```
```css
a.s{font-family:var(--mono);font-size:10.5px;color:var(--muted);text-decoration:none;
  border-bottom:1px dotted var(--line-strong);white-space:nowrap;margin-left:5px;
  padding-bottom:1px;vertical-align:1px}
a.s::before{content:"↗";margin-right:2px;opacity:.55}
a.s:hover{color:var(--accent-ink);border-bottom-color:var(--accent)}
```
며칠 지난 데이터는 칩에 그 날짜를 그대로 적는다(예: "The National 7/17").

### 4. 짧게
스크롤 2–3회, 1–2분 분량. 표 5–9행, 불릿 섹션당 3–4개, 체크포인트 5개.

## 화주 커버리지

LG화학, 롯데케미칼, 한화솔루션/한화토탈에너지스, 여천NCC, 금호석유화학, 대한유화,
SK지오센트릭, S-Oil, GS칼텍스, H&L Advanced, 효성, 코오롱, 태광
\+ 글로벌(BASF, Dow, SABIC, Shell, ExxonMobil, INEOS, Formosa, 중국 신규 NCC).
정부 주도 재편, NCC 통폐합, 가동률·T/A, 증설·폐쇄, 자산 매각, 신규 수출 물량.

## 고정 구조

1. 마스트헤드 — 발행일 / 커버 기간 / 헤드라인(케미컬 이슈 한 가지, 25–30자)
2. 한눈에 — 3항목, 사실 + 브로커 함의 + 출처 칩
3. 지표 밴드 — 4–6개. 케미컬 지표 우선, 그다음 초크포인트·벙커. 기준일 필수
4. ① 케미컬 탱커 시황 — 표 + 브로커 해석 + CPP 스필오버 각주
5. ② 초크포인트 — 케미컬 항로에 닿는 경로를 먼저 서술
6. ③ 화주 동향 — 화주 / 확인된 사실 / 용선 데스크 함의 3열 + 브로커 해석
7. ④ 규제
8. 오늘의 데스크 체크포인트 — 5개
9. 짧은 푸터. 출처 섹션·데이터 한계 박스 없음

## 디자인 토큰

- 본문 `Noto Sans KR` / 제목 `Archivo` / 수치·라벨 `IBM Plex Mono`
- 액센트 틸: 라이트 `#0D6E78`, 다크 `#4FBECB`. 지면은 쿨 그레이
- 시맨틱: 상승 `#166540` / 하락 `#A5312A` / 경고 `#8E5F12`
- 라이트·다크 3단 토큰 (`:root` → `prefers-color-scheme` → `[data-theme]`)
- ≥1040px: 좌측 176px 스티키 목차 레일 + 본문 2열 그리드
- 표는 `overflow-x:auto`, 수치는 `tabular-nums`. 차트 없음 — 표 + 델타 칩

## 지표 시계열 — `indicators.csv`

매 회차 지표 밴드 6칸을 `briefs/indicators.csv`에 **1행씩 적립**한다.
목적은 두 가지다.

1. **델타칩을 추정이 아니라 실측으로** 쓴다 — 전일 행과 비교
2. **데스크 고유 시계열**을 만든다 — 유료 리포트에 없는, 우리만 가진 추세

| 열 | 내용 |
|---|---|
| `brief_date` | 발행일 (YYYY-MM-DD) |
| `cover` | 커버 기간 (11/04~12/06 복원분은 메일 #DATA에 없어 공란) |
| `hormuz_tanker_7d` / `hormuz_total_7d` / `hormuz_asof` | PortWatch 호르무즈 탱커·전체 7일평균과 데이터 기준일 |
| `panama_acp` / `panama_acp_asof` | ACP 배정 슬롯과 고시일 (V2.2부터) |
| `panama_pw_7d` / `panama_asof` | PortWatch 파나마 실제 통항 7일평균과 기준일 (※ ACP와 직접 비교 금지) |
| `korea_tanker_7d` / `korea_total_7d` / `korea_asof` | PortWatch 대한해협 탱커·전체 7일평균과 기준일 — **보조 모니터링**(V2.2.2부터 고정 게재 제외, 조건부 게재), V2.2(12/11)부터. 이전 행은 메일에 없어 공란 |
| `krport_ulsan_7d` / `krport_daesan_7d` / `krport_gwangyang_7d` / `krport_yeosu_7d` / `krport_asof` | PortWatch 항만 탱커 입항 7일평균(**전 선종**, 케미컬 전용 아님) — 지표 ③, V2.2.2(12/12)부터 |
| `chem1_label` / `chem1_value` / `chem2_label` / `chem2_value` | 케미컬 지표 — 라벨을 반드시 같이 적어 혼용 방지 |
| `sing_vlsfo` / `busan_vlsfo` / `bunker_asof` | 싱가포르·부산 VLSFO $/t과 기준일 |
| `dubai_usd_bbl` / `dubai_asof` | 오피넷 두바이유 $/Bbl과 기준일 |
| `krw_usd` / `krw_asof` | 원/달러 종가와 기준일 |
| `src` | 지표값 출처 키 (`;` 구분, V2.2부터) |
| `run_start_kst` / `retrieved_kst` | 루틴 실행 시작 시각 / 지표 조회 시각 (V2.2부터) |
| `sent_kst` | Gmail 발신 기록상 발송 시각 |
| `receipt` | 수신 여부 — 확인 수단이 없으면 `미확인`. 사용자 보고가 있을 때만 `수신`/`미수신` |
| `prompt_version` | 그 회차를 만든 프롬프트 버전 (V1 / V2.2 …) — 전후 비교용 |
| `row_origin` | 행 출처 (CSV 원본 / #DATA 복원(발신함) / 수동 작성 / 루틴 적립) |
| `incident` | 축소판 발행·소스 실패·루틴 중단 등 |
| `note` | 소스·기준 변경 등 특이사항 |

**날짜 구분**: 발행일(`brief_date`) · 데이터 기준일(`*_asof`) · 조회 시각(`retrieved_kst`) ·
발송 시각(`sent_kst`) · 수신(`receipt`)은 서로 다른 값이다. 섞지 않는다.

**빈 칸은 빈 칸으로 둔다.** 추정치나 0으로 채우지 않는다 — 공백 자체가
데이터 확보 과제를 가리키는 신호다(케미컬 고정석 2칸이 그 예).

이중화: 각 회차 메일의 **플레인 텍스트 본문 맨 끝에 `#DATA` 한 줄**이 같은 값을
기계가 읽을 수 있는 형태로 들어간다(HTML 본문에는 보이지 않음). 레포 접근이
실패해도 Gmail 발신함에서 시계열을 복원할 수 있다.

## 아카이브

발행된 브리프는 Claude Artifact 갤러리(claude.ai/code/artifacts)에 1일 1건씩
`Chemical Tanker Daily Brief M.D` 제목으로 누적된다. 이 리포지토리는 발행 사양만
관리하며 브리프 원본 HTML은 복제하지 않는다.
