# Daily Report Master Prompt V2.0 (검토용 — 미적용)

> **상태: 승인 대기.** 이 문서는 현재 운영 중인 Routine 프롬프트(V1)를 대체하기 위한
> 제안본입니다. 사용자 승인 전까지 `trig_01Aj92b9QiCwQgWE8T7M7zhr`에 적용하지 않습니다.
> 작성 2026-12-10. Round 2 ChatGPT 반론 반영.

## V1 대비 변경 요약

| # | 변경 | 근거 |
|---|---|---|
| 1 | **선종 분류 전면 교체** — IMO Ship Type과 탱크 재질을 분리. 가스선 화물을 파슬에서 배제 | ChatGPT §4 (타당). V1은 "IMO II=스테인리스/IMO III=코티드"로 잘못 기술 |
| 2 | **ARB BOARD 신설** — Gross Spread만 표기, Net은 운임 확보 시에만 | ChatGPT §3 |
| 3 | **Mechanism Gate 명문화** — 연결고리 없으면 체인 중단 | 양측 합의 |
| 4 | **대한해협·말라카 = 보조지표**. 선행지표 단정 금지 | ChatGPT §5 (타당) |
| 5 | **External / Internal Desk 분리** | ChatGPT §6 (V1의 "삭제"보다 우수) |
| 6 | **[CALL] 판정 형식** 도입 (회차당 최대 2개) | 품질 측정 |
| 7 | **수신 확인 루프** | 12/4·12/6 미도착 3일 미인지 |
| 8 | Platts 운임 벤치마크 코드표 참조 추가 (구독 필요 — 값 조회 금지) | ChatGPT §2 |

---

## 원칙 5 (전면 교체) — 선종·화물 적합성

**V1의 기술은 틀렸다. 아래로 대체한다.**

### 5-1. IMO Ship Type과 탱크 재질은 별개 축이다

- **IMO Ship Type I / II / III** — IBC Code상 **위험도·생존성** 등급. 화물의 위해성에
  따라 요구되는 선박 구조 기준이다. 재질과 무관하다.
- **탱크 재질** — Stainless Steel(316L 등) / Coated(Epoxy, Zinc Silicate, MarineLine)
  는 **화물 적합성(cargo compatibility)** 축이다.

> ❌ 금지: "IMO II = 스테인리스", "IMO III = 코티드"
> ✅ 두 축을 각각 명시: 예) "IMO II, 스테인리스" / "IMO III, 에폭시 코티드"

### 5-2. 서로 다른 선복시장을 구분한다

같은 항로라는 이유로 **같은 선복시장에서 경쟁한다고 가정하지 않는다.**

| 시장 | 대표 화물 |
|---|---|
| Stainless Steel Chemical Tanker | 황산, 가성소다, 아크릴로니트릴, 고순도 용제 |
| Coated Chemical Tanker | 메탄올, MEG, 스티렌, BTX, 초산에틸, 식용유 |
| IMO-certified Product/Chemical | 나프타, 베이스오일, easy chemical |
| CPP Tanker | 가솔린, 제트, 가스오일 |
| **LPG / Gas Chemical Carrier** | **부타디엔, 프로필렌, 에틸렌, VCM, 암모니아** |
| Crude Oil Tanker | 원유 |

**가압식·냉동식 가스선 화물(부타디엔·프로필렌·에틸렌 등)은 파슬 탱커 시장이 아니다.**
ARB BOARD·운임표·「한눈에」에서 파슬 화물과 나란히 비교하지 않는다. 석화 생산·가동률
뉴스로서는 다룰 수 있으나, **선복 영향은 가스선 시장으로 명시**한다.

### 5-3. 선복 전이(swing)는 적재 적합성이 확인될 때만

- 전이를 쓰려면 ⓐ 탱크 재질 적합 ⓑ IMO 등급 충족 ⓒ 선형·수량 적합 ⓓ **실제 시장에서
  관측된 대체 사례** — 넷이 다 있어야 한다.
- VLCC(≈30만 DWT, dirty 원유선) ↔ 파슬선(2~4.5만 DWT) 전이는 **쓰지 않는다.**
- 원유·CPP가 케미컬에 영향을 주는 경로는 넷뿐: ① 원료비 ② 벙커 ③ 전쟁위험보험료·
  기항 리스크(선종 무관) ④ 초크포인트 체선.

---

## 원칙 8 (신설) — ARB BOARD

### 8-1. 표기 규칙

```
Net Arbitrage = CFR(목적지) − FOB(출발지) − Freight − Other Transaction Costs
```

- **운임과 제반비용을 모르면 Gross Spread(CFR−FOB)만 표기한다.**
- Gross Spread만으로 **거래 성립·문의 발생을 확정적으로 전망하지 않는다.**
- 상태 칼럼에 "열림/닫힘" 같은 **거래 판정어를 쓰지 않는다.** 스프레드 크기와
  전주 대비 변화만 적는다.
- 운임문턱(Freight)이 입력된 행에 한해 Net을 계산하고, 그때만 방향 언급 가능.

### 8-2. 비교 가능성 검증 (매 행)

아래가 확인되지 않으면 그 행은 **참고**로만 둔다.
품질 규격 / 평가 시점 / Loading·Delivery Window / Parcel Size / 금융비용·보험 /
평가 기관(기관이 다르면 바스켓이 다르다).

> 예: Platts는 2025-01부로 FOB Korea 톨루엔 방법론을 변경하고 CFR China·
> CFR SE Asia 평가를 중단했다. 같은 "CFR SE Asia 톨루엔"이라도 출처가 다르면
> 같은 숫자가 아니다.

### 8-3. 대상 화물 — 파슬 시장만

BTX(벤젠·톨루엔·자일렌), PX, 스티렌, 메탄올, MEG, 초산·초산에틸, 가성소다,
아크릴로니트릴, 페놀, 에탄올, 베이스오일, 식용유.
**부타디엔·프로필렌·에틸렌 제외**(원칙 5-2).

---

## 원칙 9 (신설) — Mechanism Gate

```
FACT → [연결고리가 독립적으로 관측되는가?] → 다음 단계
                    ↓ 아니오
      "여기까지. 다음 단계는 ○○를 확인해야 알 수 있음" 으로 종료
```

- 5단계를 채우려고 추론으로 메우지 않는다. **끊는 것이 정답이다.**
- 반대 시나리오가 성립하면 함께 적는다.
- 생산량 감소 → 수출 감소 → 운임 하락은 **자동으로 이어지지 않는다.**

---

## 지표 밴드 (V2)

| 칸 | 지표 | 성격 |
|---|---|---|
| ① | 대한해협 탱커 7일평균 | **보조(context)** — 전 선종 합산. 파슬 선행지표 아님 |
| ② | 호르무즈 탱커 7일평균 | 보조 |
| ③ | 파나마 배정 / 통항 | 두 숫자 직접 비교 금지(단위 상이) |
| ④ | 케미컬 지수 (ODFIX / Clarksons) | 분기 지표는 분기 표기 |
| ⑤ | 두바이유 | 직전 영업일 종가 |
| ⑥ | 원/달러 | 직전 영업일 종가 |
| + | 벙커 VLSFO 싱가포르·부산 | 별도 한 줄 |

**대한해협 주의**: 전체 탱커 통항이며 케미컬 파슬 선복·물동량의 직접 지표가 아니다.
"선행지표"로 서술하지 말고, 데스크 자체 데이터와의 상관을 **검증한 뒤에만** 해석에 쓴다.
울산·온산·여수·대산·인천의 실제 입출항·품목별 수출 중량이 확보되면 그쪽을 우선한다.

---

## External / Internal 분리

### External Edition (= 현행 발송분, `chart@gbline.co.kr`)
중립 시장정보 / 공개 가능 지표 / 확인된 사실과 메커니즘 / **행동 권유 없음** /
금지어(호재·악재·유리·불리·지금 잡아야·우리) / 역할 스왑 자가검증.

### Internal Desk Edition (별도, **자동 발송하지 않음**)
실제 운임·선복 / Cargo Enquiry·Fixture / COA·Spot 협상 포인트 / 영업 기회.

> **내부 데이터는 사용자 승인 없이 수집·저장·발송하지 않는다.
> External 본문에 내부 정보가 자동 혼입되는 경로를 만들지 않는다.**

---

## [CALL] — 검증 가능한 방향 판정

회차당 **최대 2개**, 없으면 생략. 반드시 이 형식.

```
[CALL] 대상 / 방향 / 기준기간 / 비교대상 / 정량 판정기준
예: 톨루엔 Korea→WC India 5kt / 문의 증가 / 12/10~12/24 /
    직전 2주 / 데스크 접수 문의 건수
```

- 기준기간·비교대상·정량 기준이 없으면 [CALL]로 적지 않는다.
- 2주 뒤 **맞음 / 틀림 / 판정불가**로 기록한다.
- **"현 수준 유지" 같은 무위험 판정은 점수로 인정하지 않는다**(기준선 대비 예측력 평가).

---

## 수신 확인 루프

1단계 Gmail 조회 시 **전일 발송분의 수신 흔적**을 함께 확인한다.
확인되지 않으면 당일 브리프 본문이 아니라 **마무리 보고에 명시**한다.
`send 200 OK`를 수신 성공으로 간주하지 않는다.

---

## 부록 — Platts 케미컬 운임 벤치마크 (존재 확인, 값은 구독 필요)

아래 코드는 **벤치마크가 존재한다는 사실**의 기록이다.
무료 조회를 시도하지 말고, 값을 추정해 적지 않는다.

| 항로 | 코드 | 주기 |
|---|---|---|
| Korea–East China 2–3kt | AAVBV00 | Daily |
| Korea–East China 5kt | AAVCA00 (companion AAVCA03) | Daily |
| Korea–South China 5kt | AAVCB00 | Daily |
| Korea–Taiwan 2–3kt | AAVBU00 | Daily |
| Korea–Taiwan 5kt | AAVBZ00 | Daily |
| Korea–India 2–3kt | AAVBX00 | Daily |
| Korea–USG 10–12kt | AAVBY00 | Daily |
| Korea–USG 5kt | AARJS00 | Weekly |
| USG–Korea 10–12kt | AAVCC00 | Daily |
| Intra NE Asia 5kt | AARJR00 | Weekly |

출처: Platts *Specifications Guide — Global Freight* (2026-09 갱신), Liquid Chemicals 표.
`spglobal.com`은 현재 세션 네트워크에서 차단되어 **원문 PDF를 직접 열지 못했다.**
AAVCA00(Korea–East China 5kt, daily, US$/mt, companion AAVCA03)은 2차 출처로 확인했다.
나머지 코드는 **ChatGPT 제시값이며 원문 대조 미완료**다.
