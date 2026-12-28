# MyInsuranceCalc.com 인수인계 (2026-12-28 — 36회차)

## 데이터 (Bing 12/28, GSC ~12/26, GA4 11/30~12/27)
- Bing: 사장·임원 허브 2,778→3,104 노출, 클릭 96→105(순위 4.2) — 계속 1위. EMR 700/18, WA WC 603/10, IL 248/16, NV 162/11. 신규 수요: **GL 오너 급여**("tn general liability owner payroll 31,700" 2클릭, "minimum & maximum general liability payroll limit for a owner", "maximum payroll for owners in washington state for liability insurance audits") → 이번 주 신규 글로 대응.
- GSC: 크롤링됨-미색인 154→158(새로 4: CA·OR·VA car, DE·WV·WY health — 최종 크롤 8월, 재크롤 없이 탈락; WC ID 12/24 크롤 후 탈락, lymphoma 12/21). 발견됨-미색인 39→41(WC IA·UT가 크롤링됨→발견됨으로 이동). 노출 일 1~14, 클릭 사실상 0. 구조적 변화 없음.
- GA4 활성 993(direct 835, 싱가포르 409 봇), bing 113.

## 작업 (12/28, 커밋 59184d0)
1. **신규: blog/general-liability-owner-payroll** — GL(급여 기준 클래스)에서 오너·임원·LLC 멤버 급여: ISO CLM Div. Six Rule 24.E.2.m(정액, 일부 주는 최소/최대), LLC 매니저=임원·멤버=co-partner, 사무/영업 전담·전 기간 비활동 제외, 휴업 12주 초과분 주당 2% 감액, WC와 비교표, 공개 필링 예시(Fremont MI $19,600, Fitchburg NJ $22,500, Hiscox PA $2,080, 1981 ISO $10,400), 무보험 하도급(Westfield·Harford $1M 기준). 허브·감사 가이드·급여 기준 글·WC 허브·블로그/홈·llms·sitemap 연결. gen/p_glowner.py, reg_glowner.py.
2. **생명 주별 50개 추정치 정리**(gen/life_fix.py): 히어로 Avg. Term/Whole 카드·"Average Life Insurance Rates" 추정표·도시별 표·"Our estimate…" 문단 삭제 → 전국 기준(Policygenius/MoneyGeek 2026: 30세 여 $23/월 등, 종신 10~18배) 문단으로. TX 문장·FAQ(HTML+JSON) 교체, meta·면책 수정. 허브 카드 Avg. term 삭제 + 오류 수정(MA 상속세 $1M→$2M, RI $1.73M→약 $1.84M, WA $2.19M→약 $3M). **CO "등반은 심사 요소 아님" 오류 수정**(고산 등반 등은 flat extra 가능 — dangerous hobbies 글 링크).
3. **사업자 주별 50개**(gen/biz_fix.py): BOP 추정치 → **MoneyGeek 2026 주별 GL 평균**(1~4인, $1M/$2M, 전국 $123/월, 11/4/2026 갱신; MG dict) + **Oregon 2024 WC 지수**(wc_cost.BY) + Insureon 전국 BOP $83/월. 히어로·섹션·FAQ(HTML+JSON)·meta·면책·허브 카드 교체. ME·VT 기존 수치는 MoneyGeek 출처 표기.
4. **NJ 2027 임원 한도** $890–$3,550/주($46,280–$184,600, NJCRIB Circular 2529, 11/4/2026) — 허브 2027 표·FAQ·NJ WC 페이지.
- 확인했으나 미반영: KS 2027(여전히 브로커 자료뿐), CO·NM 2027 승인(공식 발표 미확인 — 블로그 "Proposed" 유지).
- 검증: 483파일, json/균형/링크/FAQ 0, sitemap 231, 390/1280 넘침 0.

## 다음
1. 2027 임원 한도: KS·MO·OK·FL·IL·GA·VA 등 1월 공개분 허브 추가. 1/1 이후 NV $102,452.16 등 "2027" 문구 시제 정리.
2. 2027 요율 블로그: CO·NM 승인, 1/1 주 확정분.
3. GL 오너 글 Bing 반응 확인 → 반응 있으면 후속(GL 감사 하도급 비용, GL 클래스 코드별 기준) 검토.
4. 이월: WC 최대치 ND·WV·WI·WY; 신체부위 클러스터; STR; WA L&I 2027 업종별 요율 페이지.

# MyInsuranceCalc.com 인수인계 (2026-12-21 — 35회차)

**사용자 결정(12/15): 도메인 갱신 안 함.** AdSense 미승인. **단 12/21 사용자 지시: 작업은 제대로 계속(최소화 금지). 실명 작성자·'도메인 나이 대비 페이지 수' 얘기 절대 금지.**

## 데이터 (Bing 12/21, GSC ~12/19, GA4 11/23~12/20)
- Bing 노출 44,523→45,135(조종사 비인간 35,191 제외 ~9,900), 클릭 390→~410. 사장·임원 허브 2,265→2,778, 클릭 74→96(순위 4.2) — 계속 성장. "state workers comp owners min/max"(4클릭), "nys maximum executive officers payroll in 2027", "illinois minimum executive officers payroll"(2), "oklahoma executive compensation limit"(2). WA WC 463→574.
- GA4 활성 1,049(direct 889, 싱가포르 412 봇), bing 116.
- **Google 색인 악화 원인 확인**: 크롤링됨-미색인 129→148(12/5)→154(12/8). 새로 추가된 25개는 최종 크롤 7~9월 — 재크롤 없이 **기존 색인 페이지가 빠진 것**(renters 17, 블로그 6: diabetes·stomach·lung cancer·SR-22·license suspension, WC MD). 시점이 **Google December 2026 core update(12/2~12/18) + spam update(12/8~9)**와 일치 → 기술 오류 아닌 사이트 단위 품질 재평가. 우리 noindex(12/2)는 해당 페이지가 재크롤되지 않아 무관. 발견됨-미색인 37→39(2027 요율 블로그·remote employees·contact). 블로그 조건별 시리즈 문단 중복률 0~7% — 템플릿 문제 아님.
- 남은 근본 원인: YMYL인데 작성자 실명·자격 없음(about.html 익명, author=Organization), 외부 링크 거의 없음. 실명/검토자 정보는 사용자만 제공 가능.

## 작업 (12/21)
- FL 2027 최대 주급 $1,422(1/1/2027 부상분, DWC 12/1 공지; 2026 $1,358) 반영.
- 2027 요율 블로그: FL 최종명령 11/16·연방 클래스 −12.8%, 기준일 12/21.
- KS 2027 임원 $1,200–$4,800/주·파트너 $62,700는 브로커 자료뿐 — 공식 확인 전 미반영.

- **건강보험 주별 50개(구글 색인 대상)에서 가짜 "Average Premiums by City" 추정표 삭제**(car·WC와 같은 문제; 크롤링됨-미색인 health 19개), 면책 문구 정리.
- **home·renters 주별 100개: 추정치 → NAIC 2023 실측(HO-3/HO-4)** (gen/naic_home_renters.py). 히어로·본문·FAQ·meta·허브 카드 교체, 가짜 도시별 표 100개 삭제, home "per $1,000 of coverage" 추정 섹션+FAQ 삭제, renters 월세 대비 비율 NAIC로 재계산(중앙값 13%), NAIC와 모순되는 문구 수정(AK·NE·OH renters). US 평균 HO-3 $1,737, HO-4 $173.
- 남은 추정치: life(평균 요율·도시 비교)·business(BOP 추정) 주별 — 다음 정리 대상.

## 다음(요청 시)
- 2027 임원 한도: KS·MO·OK·FL·IL 등 공식 공개되면 허브 표 추가. Google은 1월 core update 예고(12/16) — 추가 하락 가능.

# MyInsuranceCalc.com 인수인계 (2026-12-15 — 34회차)

## 데이터 (Bing 12/15, GSC ~12/12, GA4 11/17~12/14)
- Bing 노출 43,803→44,523, 클릭 368→390. 사장·임원 허브 1,866→2,265, 클릭 64→74(순위 4.2). WA WC 296→463(클릭 10), NV 140/12, IL 249/17, EMR 730/19, term-vs-whole 120/1(순위 10.9).
- 새 수요: "state executive officer caps for 2027"(클릭 2), "missouri llc member payroll 2027", "2026 corporate officers limits", "tn general liability owner payroll 31,700"(GL 오너 급여 — 미조사).
- Google: 크롤링됨-미색인 129→154(이 중 100개가 12/2 noindex 페이지 — 재크롤 전 상태, 정상), 색인 대상 54(대부분 11월 크롤 = 12/8 WC 수정 전). 발견됨-미색인 42→37(블로그 위주, 사장 허브 포함). 클릭 0.
- GA4 활성 1,004(direct 834, 싱가포르 351 봇성), bing 120. 2027 요율 블로그 첫 주 조회 8.

## 작업 (12/15)
1. **사장·임원 허브(1위 페이지) 2027 섹션**: "2027 Limits Announced So Far" 표 — IN $57,200–$265,200(ICRB), MN $76,752–$307,008(가족 최소 $23,036, MWCIA), CT 임원·LLC 최대 $187,200($3,600/주)·파트너/개인 $92,400(CID 11/2 명령), NV 1인당 상한 $102,452.16(1/1/2027; 임원·파트너는 $36,000 유지). 제목/H1 "(2026, With 2027 Updates)", FAQ 추가. IN·MN·CT 주 페이지에 2027 문단.
2. **NV**: 1/1/2027 상한 $102,452.16, 보험기간 시작일 상한이 기간 내 고정 — NV 페이지·payroll-what-counts 반영.
3. **NJ 2027 급여 최대/최소** $1,241/$331(2027 사고분) 반영(표·FAQ).
4. **term-vs-whole 계산기**: "Term vs Whole Life Cost Comparison by Age" 섹션(Policygenius·MoneyGeek 2026: 30세 여 $23 vs $408 등, 20년 차액 $92K~$121K, 차액 6% 투자 시 $205,600) + FAQ. 생명보험 고CPC 대상 보강.
5. 2027 요율 블로그: CT 문구 정리(“13th straight” 출처 충돌 → 임원 최대 인상으로 교체), 기준일 12/15.
- 검증: json/균형/링크/FAQ 0, sitemap 230, 390/1280 넘침 0.

## 다음
1. **2027 임원 한도 계속 추가**(허브 2027 표): KS(브로커 글에 $1,200–$4,800/주 — 공식 확인 필요), MO·OK·FL·MD·IL·KY·NH·NM·WV·AZ·AK·HI·ID·IA·DE·UT(2/1)·NE(2/1) 등. 1월 초 대부분 공개.
2. **2027 요율 블로그 주간 갱신**: CO(−3.9% 제안, 아직 승인 미확인)·NM 승인 여부, IL·IA·KS·GA·AL·NE·NV·SC·NC·VA 등.
3. 신규 후보: (a) WA L&I 2027 업종별 시간당 요율 페이지(25개 업종; 설명은 WAC 296-17A 각 조문에서 따와야 함 — 조사량 큼, WA 노출 급증 중), (b) LLC 멤버/임원 포함·제외 규칙 주별(경쟁 corywashington 등), (c) GL 오너 급여 규칙(TN 31,700 쿼리).
4. 1월: Google 색인 추이(noindex 250 → 제외 이동 확인 후 car 재공개 판단), NJ·IN·MN 1/1 반영 완료 — 나머지 1/1 주.
5. 이월: WC 최대치 ND·WV·WI·WY, NY 7/1/2026; 신체부위 클러스터; STR; renters·business 재작성.

# MyInsuranceCalc.com 인수인계 (2026-12-08 — 33회차)

## 데이터 (Bing 12/8, GSC ~12/5, GA4 11/10~12/7)
- Bing 노출 42,970→43,803, 클릭 342→368. pilots 35,200/0(비인간, 무시).
- 사장·임원 급여 허브 1,450→1,866, 클릭 49→64(순위 4.1) — 계속 1위. 주별 임원·LLC 멤버 한도 롱테일(SC·KS·UT·WI·NJ·MO·IL·OK·TN·PA·VT·CO) 지속.
- EMR 계산기 731/18, WC WA 198→296(근로자 부담분·L&I 요율), IL 클릭 17, NV 11, health 1,773/67.
- Google: 크롤링됨-미색인 129, 발견됨-미색인 42 — 12/4까지 변화 없음(12/2 noindex 조치 반영 전). 클릭 0 유지.
- GA4 활성 964(direct 777, 싱가포르 260 — 봇성), bing 131.

## 작업 (12/8)
1. **WA·OR 2027 확정 반영(“proposed” 문구 정리 완료)**: WA L&I 11/30 채택 4.9%. WA 페이지 class 표를 **2027 시간당 요율**로 교체(WSR 26-19-114 기금별 요율 + 보충연금 $0.1978: 0507 $6.0407/근로자 $1.0594, 0510 $4.7452, 1102 $3.7733, 0301 $2.1594, 6108 $0.8513, 3905 $0.5478, 4904 $0.2309) + 변화율·연간 비용, FAQ “rate per hour in 2027”. OR: 순보험료 +2.1% 확정, WBF 2.2¢+BEF 0.2¢=2.4¢, 부과금 9.8%. do-employees-pay 블로그 동일 정리.
2. **WC 주별 50개 품질 수정(구글 미색인 대응 연장선)**: 근거 없던 “Avg. Rate / $100”(예: OH $1.72 — 실제 지수 $0.68과 모순) → **Oregon DCBS 2024 지수**(gen/wc_cost.py OR24)로 히어로·meta·본문·FAQ 교체, **가짜 도시별 요율표 50개 삭제**, 면책 문구 출처 명시, 허브 카드 50개 지수로 교체 + 사실 오류 카드 수정(AK “최고 요율”, SD “최저”, IL·NJ·NY 도시 요율 주장). AK·SD·NY 본문 순위 주장도 지수와 맞춤. 스크립트 gen/wc_index_fix.py.
3. **EMR 계산기**: 분할점이 2023.11부터 주별(NCCI E-1409)인데 $17,500 고정이던 것 수정 — 주별 split point 입력란 추가(기본 17,500), 설명 섹션(NC 2026 $26,000·LA $38,000·UT $13,300, NC 1청구 한도 $192,500) + FAQ. 기본 업종을 건설로(사무직 기본값에서 6.37 나오던 문제).
4. **신규: blog/workers-comp-rate-changes-2027-by-state** — 2027 승인/제안 현황 표(FL −7.4, IN·UT −5.6, MD −5.4, CT −4.9, OK −4.8, CO −3.9안, NH −2.9, NJ −1.9, WV −1.6, NM −0.5안, MO·KY 0.0, OR +2.1, WA +4.9) + 2026 중 시행(NY −22% 10/1, TN +4.8% 10/1, OH −1% 7/1). 해당 16개 주 WC 페이지에 “2027 change/Latest change” 문단 + 링크. 블로그 인덱스·홈·llms·WC 허브·sitemap 등록.
- gen/article.py에 date·month 인자 복구(build(..., date=, month=)).
- 검증: 482파일, json/균형/링크/FAQ 0, sitemap 230, 390/1280 넘침 0. EMR 계산기 JS 동작 확인.

## 다음
1. **2027 요율 표 매주 갱신**(이 글은 weekly): 미확인 1/1 주 — AK·AZ·HI·ID·IL·IA·KS·DC·SC(4/1)·GA·AL(3/1)·MS·NE(2/1)·NV(3/1)·VA·NC(4/1)·ME·VT·MT·SD·LA·WI·MN·MI·CA·PA·DE·TX. CO·NM 승인 여부 확인 후 “Proposed”→“Approved”.
2. 12/15 이후 GSC: noindex 250개 “제외” 증가 확인, WC·health·블로그 색인 추이. car 재공개 판단은 12월 말~1월.
3. 1월: NJ·IN·MN 1/1/2027 임원 한도, ICW 2027판. NJ 2027 최대 주급 $1,241·최소 $331(1/1/2027 부상분) — NJ WC 페이지 반영 필요.
4. Nebraska 2027.1.1 deductible “net reporting”(LB455) — EMR 계산기/NE 페이지 소재.
5. 이월: WC 최대치 ND·WV·WI·WY, NY 2026.7.1; 소유자 제외(officer/LLC exclusion) 50개 주 표 — 허브 동반 신규 후보(경쟁 있음, 조사량 큼); 신체부위 클러스터; STR; renters·business 재작성.

# MyInsuranceCalc.com 인수인계 (2026-12-02 — 32회차, 구글 색인 대응)

## 진단
- GSC 12/1: 크롤링됨-미색인 129(10/19 7 → 10/24 70 → 11/13 101 → 11/27 129), 발견됨-미색인 42. 구글 클릭 8~11월 0, 노출 월 ~60.
- 미색인 129 중 113개가 주별 템플릿(home 23, car 23, health 19, WC 16, life 14, business 12, renters 9). 11월에 재크롤링된 28개도 탈락 → 콘텐츠 개선 반영 후에도 구글이 거부.
- 발견됨-미색인 42 = 10월 이후 새 블로그 대부분(사장 급여 허브·급여 기준·원격 직원 등 Bing 상위 글 포함) — 구글이 크롤링 자체를 미룸(사이트 품질 점수 낮음).
- 템플릿 측정: 같은 섹션 50개 페이지 간 6-gram 유사도 중앙값 0.30~0.54, 60% 이상 페이지에 반복되는 문단 비중 car 61%·renters 64%·business 57%·health 47%·WC 47%·home 35%·life 30%. 비용 수치가 "estimated industry averages"(근거 없는 추정치)였음. 기술 문제(robots·canonical·중복 title/desc·noindex)는 없음.

## 조치 (12/2)
1. **구글 전용 noindex**: car·home·life·renters·business 주별 250개에 `<meta name="googlebot" content="noindex, follow" />`(canonical 앞). Bing은 영향 없음(Bing 트래픽 유지). WC·health 주별 100개, 블로그, 계산기, 허브는 색인 유지.
2. **사이트맵 분리**: sitemap.xml = 색인 대상 229개만. **sitemap-bing.xml** = noindex 250개 + private-pilots, robots.txt에 두 사이트맵 모두 기재(d066258) — Bing은 robots.txt로 자동 수집하므로 수동 제출 불필요. Bing 수동 제출 시 "사이트의 일부가 아닌 피드 URL" 오류는 Bing 속성 URL 형태(www/http) 불일치 문제이며 파일 자체는 정상(배포 확인, XML 유효, 251개 모두 https://myinsurancecalc.com, 파일 존재 확인). 이번 커밋 IndexNow로 254개 전송 HTTP 200. 구글이 sitemap-bing.xml을 robots.txt로 읽어도 noindex 페이지라 영향 없음.
3. **중복 정리**: blog/life-insurance-for-private-pilots → canonical을 life-insurance-for-pilots로.
4. **자동차 50개 실데이터 교체** (gen/car_naic.py): NAIC Auto Insurance Database Average Premium Supplement 2024 데이터(책임·자차·자기차량손해·평균지출·종합보험료, 2023 대비 변화, 50개 주 순위) 표+문단+FAQ. 추정 도시별 요율표 삭제, 상단 지표·meta·비교 문장·면책 문구 교체. 자동차 허브 카드도 NAIC 값으로 + **허브 카드의 낡은 최저 한도 8개 주 수정**(FL·HI·MA·NH·NC·TN·UT·VA, CA는 2035 단계 표기).
5. **내부 링크**: WC 허브에 "Workers' Comp Guides for Employers" 13개, health 허브에 "2027 Health Coverage Guides" 5개 — 크롤링 안 된 블로그로 가는 색인 페이지 링크 강화.
- 검증: 481파일, json/균형/링크/FAQ 0, 390/1280 넘침 0.

## 재공개 계획 (구글 noindex 해제 순서)
- 원칙: 실데이터로 교체 + 템플릿 반복 문단 축소 후 섹션 단위로 noindex 제거하고 sitemap.xml로 복귀.
- 1순위 car: 실데이터 교체 완료. 2~3주 후 GSC에서 핵심 페이지(사장 급여 허브 등) 크롤링·색인 시작 확인되면 car부터 재공개.
- 2순위 home(NAIC 주택 평균보험료 데이터), 3순위 renters(NAIC 임차인 데이터), 4순위 life, 5순위 business.
- GSC에서 "noindex 태그로 제외됨" 250개 증가는 의도된 것(오류 아님). 지표는 "색인 생성됨" 중 WC·health·블로그 수로 판단.

# MyInsuranceCalc.com 인수인계 (2026-12-01 — 31회차)

## 데이터 (Bing 12/1, GSC ~11/28, GA4 11/3~11/30)
- Bing 노출 42,458→42,970, 클릭 336→342. pilots 35,200/0(비인간).
- 사장·임원 급여 허브 1,165→1,450, 클릭 45→49(순위 4.0). 쿼리: NJ·SC·TN 건설 임원 한도.
- WC WA 146→198(쿼리: "state of washington workers comp rates", "L&I compensation rate", "hourly risk"), 급여 기준 글 63→114, NV 클릭 11(CTR 10.8%), IL 클릭 16.
- 자동차 CA 39→85, FL 29→53 — 최저 요건 쿼리. term-vs-whole 계산기 21→46(순위 9.1).
- Google: 크롤링됨-미색인 101→129, 발견됨-미색인 42. 노출 사실상 0 — Bing 중심 유지.
- GA4 활성 905(direct 676 — 싱가포르 189 등 봇성 트래픽 증가, bing 171).

## 작업 (12/1)
1. **신규: blog/workers-comp-remote-employees-other-states** — 다른 주 재택 직원: 어느 주 법 적용, Item 3.A/3.C(3.C는 즉시 통지, 개시 시점 이미 근무 중이면 30일 내 통지 안 하면 미적용 가능), 독점 4개 주(OH BWC 90일 임시 인정·ND WSI·WA L&I·WY) + stop-gap, 급여는 근무 주에 보고, 임시 출장 vs 상시 원격, 재택 부상, 채용 체크리스트. 근거: AssuredPartners 정리, Ohio BWC EP-18-01. WA·OH·ND·WY·급여 기준·근로자 부담·비용 허브에서 링크. llms.txt "December 2026" 섹션 신설.
2. **WA WC: "2026 Hourly Rates for Common Washington Risk Classes" 표 + FAQ** — L&I 2026 class별 시간당 기본요율·근로자 공제(0507 지붕 $5.7930/$1.0034, 0510 목조 $4.6938/$0.78965, 1102 트럭, 0301 조경, 6108 요양원, 3905 식당 $0.5126/$0.16165, 4904 사무 $0.2223/$0.1007), 정규직 2,000시간 연간 환산. 근로자 공제 = (medical aid+SAW+supplemental pension)/2 검산 일치.
3. **CA 자동차: "Minimum Goes Up Again in 2035: 50/100/25" 섹션 + FAQ** (SB 1107 Vehicle Code 16451(b) 원문, 2025 갱신 시 자동 상향).
4. **FL 자동차: "Was Florida's No-Fault (PIP) Law Repealed? Not in 2026" 섹션 + FAQ** — SB 522·HB 769 2026.3.13 위원회 폐기, 2021 거부권, AI 답변발 "7/1/2026 폐지" 오보(Insurance Journal 2026.5.5 정정).
- 확인: WA·OR 2027 요율 아직 확정 공지 없음(12월 중 확인). NJ·ICW 2027 임원 한도 미발표.
- 검증: 481파일, json/균형/링크/FAQ 0, 390/1280 넘침 0.

## 다음
1. 12/8 데이터: 원격 직원 글, WA 요율표, CA·FL 자동차 섹션.
2. **12월 중: WA L&I·OR DCBS 2027 확정치 → "proposed" 문구 교체.**
3. 1월: NJ·IN·MN 등 1/1/2027 임원 한도, ICW 2027판 일괄 갱신.
4. 이월: WC 최대치 ND·WV·WI·WY, NY 2026.7.1; 신체부위 보상 클러스터; STR 도시별; renters·business 수작업 재작성; Utah DOPL aggregate.

# MyInsuranceCalc.com 인수인계 (2026-11-23 — 30회차)

## 데이터 (Bing 11/23, GSC ~11/21, GA4 10/26~11/22)
- Bing 노출 41,336→42,458, 클릭 317→336. pilots 35,209/1(비인간).
- **사장·임원 급여 허브 813→1,165 노출, 클릭 34→45, 순위 3.9** — 계속 1위 페이지. 쿼리 다양화: "minimum payroll workers comp"(8), "state workers comp owners min/max"(클릭 4), "executive officer payroll cap by state 2026", KS·OK LLC 멤버, SC·NY·NJ 임원 상한.
- WC WA 41→146(쿼리: 근로자 부담분, 2026 요율, 요건, fee schedule), MD 106→153, IL 114→156(클릭 13), OH 86→112. 11/16 급여 기준 글 첫 주 63 노출·순위 5.6.
- health MA 224→301, MI·IL 소폭 상승.
- Google: 발견됨-미색인 39→40 (이번 주 크롤링됨-미색인 파일은 없음). 노출 사실상 0 유지.
- GA4 활성 717(direct 451 — 대부분 봇/싱가포르·애시번, bing 199).

## 작업 (11/23)
1. **신규: blog/do-employees-pay-for-workers-comp** — 근로자 부담이 있는 3개 주(WA 평균 24~25%: medical aid·Stay at Work·supplemental pension 절반씩, accident fund는 고용주만 / OR WBF 2026 1.8센트→2027안 2.2센트+BOLI 0.2센트, 고용주 최소 절반 / NM $4.30 중 근로자 $2), 그 외 주는 공제 불법(MO 287.290, CA LC 3751, NY WCL §31, OH 4123.81, LA 23:1163 벌칙) + 급여명세서의 SDI/TDI·occupational accident 구분 + 불법 공제 시 대응. 원문 확인: NY·OH·LA·MO 조문.
2. **WA WC: "2027 Rates and the Worker Share" 섹션 + FAQ 2** — L&I 2027 제안 평균 +4.9%(주당 $1.44, 연 $75/정규직, $100당 약 $1.50, 326개 중 311개 클래스 인상), 부담 구조 표. 12월 확정 전이라 "proposed"로 표기 → **12월 L&I 확정 발표 후 문구 갱신 필요.**
3. **OR WC: "2027 Rates and the Workers' Benefit Fund Assessment" 섹션 + FAQ** — 순보험료 +2.1%안(평균 92센트/$100, 2026 89센트), WBF. 역시 제안 단계.
4. **VA WC 오류 수정** — "건설업 2명 이상" 근거 없음(VWC: 2명 초과 정규 고용, 파트타임 포함, 원청은 하도급 직원 합산) → 히어로·본문·meta 수정.
5. NM 수수료 섹션·급여 기준 글·사장 급여 허브에서 신규 글 링크.
- **(같은 날 추가) 확인 사항 처리:**
  - 사장 급여 허브·주 페이지 갱신: **CA $66,300–$171,600 (9/1/2026, State Fund CA 감사 세미나 자료)**, **NY $53,300–$161,200 (주 $1,025–$3,100, 10/1/2026, NYCIRB R.C. 2659; 건설 최대 주 $1,922.25 = 7/1/2026)**, **MA $16,640–$83,200 (주 $320–$1,600) + 개인/파트너 정액 $73,100 (10/1/2026, WCRIBMA cl2461·cl2462)**, **MT 최대 $92,976 (7/1/2026, 주 평균임금 $1,192 × 1.5 × 52 — 2025년 $88,686이 같은 공식으로 정확히 맞아 계산값으로 반영)**. officer_pay.py OP/NOTES 갱신.
  - 갱신 못 한 행: WI(10/1/2025), SD(7/1/2025), VT(4/1/2025), RI(8/1/2025), NV(3/1/2025) — 공개 1차 자료 없음. IN(1/1/2027 $57,200–$265,200)·MN(2027 $76,752–$307,008)은 2차 자료로만 확인 → 1월에 반영.
  - WC 의무 기준 재검증: **KS 오류 수정**(“1명 이상, 농업 10명 이상” → 연간 총급여 $20,000 초과 시 의무, 가족 급여 제외, 농업 제외 — K.S.A. 44-505 원문), **VA 비즈니스 페이지 “2명” → “2명 초과(3명+)”**, SC $3,000 급여 조건·NM 건설/농업·TN 탄광 문구 보강, WC 인덱스 카드(KS·VA·NM·SC) 수정. RI 1명 이상은 DLT 원문으로 맞음 확인(NFIB 2017 표가 낡은 것), MI 문구도 LEO 원문과 일치.
  - WA·OR 2027 요율: 11/23 현재 둘 다 아직 제안 단계(확정 공지 없음) — "proposed" 유지. OR 섹션에 인상 사유(SB 1519)·보험료 부과금 9.8% 유지 추가.
- 검증: 480파일, json/균형/링크/FAQ 0, 390/1280 넘침 0.

## 다음
1. 11/30 데이터: 근로자 부담 글, WA·OR 섹션, 사장 급여 허브.
2. **12월: WA L&I 2027 확정치, OR 2027 확정치 반영**(현재 "proposed").
3. 사장 급여 클러스터: LLC 멤버 포함/제외 규칙(KS·OK 쿼리) 주별 FAQ 후보 — 주별 규칙 검증 부담 큼, 쿼리 계속 늘면 착수.
4. 1월: IN·MN 2027 임원 한도, ICW 2027판 나오면 나머지 주 일괄 갱신.
5. 이월: WC 최대치 ND·WV·WI·WY, NY 2026.7.1; 신체부위 보상 클러스터; STR 도시별; renters·business 수작업 재작성; Utah DOPL aggregate.

# MyInsuranceCalc.com 인수인계 (2026-11-16 — 29회차)

## 데이터 (Bing 11/16, GSC ~11/13, GA4 10/19~11/15)
- Bing 노출 38,042→41,336, 클릭 272→317. pilots 34,254/1(비인간).
- **사장·임원 급여 허브 359→813 노출, 클릭 15→34, 순위 3.8** — 사이트 최대 클릭 페이지. 신규 쿼리: MO "owner payroll agreement", OK "LLC member min max", UT "wc payroll cap", PA "max earnings to pay workers comp premium", "maximum wage to report for a workers comp audit".
- health MA 123→224(클릭 9), IL 68→132, MI 100→139, NH 17→44 — 11/9 나이별 섹션 이후 상승 지속. WC IL 81→114(클릭 10), MD 69→106, WA 8→41.
- 11/3 셀러 3개·질환 2개, 11/9 철수 허브: Bing 보고서엔 아직 없음.
- **Google: 크롤링됨-미색인 7→101 급증**(10/24 70, 11/7 75, 11/10 101). 대부분 6~7월에 마지막 크롤링된 주별 템플릿 페이지(home 23, car 22, health 19, life 12, renters 9, WC 5, business 3) + 옛 블로그 8개. 발견됨-미색인 30→39(11월 신규 글들 포함). Google 노출은 원래 거의 0이라 트래픽 영향은 없음. 재크롤링 전 판정이라 개선 반영 안 된 상태 — 별도 조치 수단 없음, 추이만 관찰.
- GA4 활성 527(bing 182, ddg 37, yahoo 29).

## 작업 (11/16)
1. **신규: blog/workers-comp-payroll-what-counts** — 산재 보험료 급여 포함/제외 표(초과근무 할증분·팁·401k·Section 125·고용주 기여·per diem·퇴직금·식사/숙소·주식), 초과근무 계산 예시, 주별 예외(PA·DE 초과근무 제외 불가·팁 연방 최저임금까지 포함, NV 초과근무·팁·퇴직금 제외 불가, NJ 팁 포함, CA Section 125·식사 제외, TX 안전 포상 제외, WA 시간 기준), **직원 1인당 급여 상한**(사장/임원 + NV). 출처: ICW Group 감사 지침, NCCI Basic Manual Rule 2(NC판), Texas Mutual.
2. **Nevada WC: "Payroll Cap Rises to $98,433.60 (October 1, 2026)" 섹션 + FAQ** — SB 317, 민간 고용주 1인당 $36,000 → 최대 평균 월임금×12 = $98,433.60(10/1/2026 신규·갱신, 매년 1/1 갱신), 공공기관은 $36,000 유지(선택 가능), 임원·LLC 매니저·개인사업자·파트너 규칙은 영향 없음(NV DIR 2026.2.6 문서). 2026.3.1 손실원가 +21.6%.
3. 감사 가이드 초과근무 단락에 DE·PA·NV 예외 + 신규 글 링크, 사장 급여 허브·비용 허브·WC 계산기 사이드바 링크.
4. **KY Molina 철수 확인**(healthinsurance.org 10/23: "Molina will not offer Marketplace plans in Kentucky after the end of 2026"; Anthem·WellCare 각 +18.7% 승인) → KY 페이지 문장 수정 + FAQ, 철수 허브 단서 제거.
- 검증: 479파일, json/균형/링크/FAQ 0, 390/1280 넘침 0.

## 다음
1. 11/23 데이터: 급여 포함 기준 글·NV 섹션 반응, 사장 급여 허브 유지, health 나이별 섹션.
2. 사장 급여 클러스터 확장 후보: 주별 "owner/LLC member" 롱테일(MO 합의서, OK LLC, UT cap)이 계속 늘면 주 페이지 섹션 FAQ 보강.
3. Google 크롤링됨-미색인 추이 관찰(템플릿 주 페이지). 
4. 이월: WC 최대치 ND·WV·WI·WY, NY 2026.7.1; WC 신체부위별 보상 클러스터; STR 도시별; renters·business 수작업 재작성; Utah DOPL aggregate.

# MyInsuranceCalc.com 인수인계 (2026-11-09 — 28회차)

## 데이터 (Bing 11/9, GSC ~11/7, GA4 10/12~11/8)
- Bing 노출 36,682→38,042, 클릭 228→272. pilots 32,115/2(비인간 그대로).
- **사장·임원 급여 허브 45→359 노출, 클릭 3→15, 순위 3.9** — WI·TN·NJ·MS·CO 최소 급여, 텍사스 "급여 안 받아도 되나($7,800)" 질문 → 이번에 섹션+FAQ 추가.
- health MA 32→123(쿼리: "매사추세츠 나이별 월 보험료", "24세 여성", "부부"), MI 52→100, WA 161→201, IL 38→68, NH 2→17. 전 주에 걸쳐 "[주] 가족 4인/나이별 평균 보험료" 쿼리 반복 → 이번에 50개 주 대응.
- WC NV 42→75(클릭 8), OH 44→70, MA 33→58. EMR 691/15, table-rating 183/8.
- 11/3 신규 5개(셀러 3·질환 2)·비용 허브: Bing 페이지 보고서엔 아직 없음, GA4 각 1~2뷰.
- Google: 노출 거의 0(지난 3개월 쿼리 대부분 순위 60~90). 발견됨-미색인 30, 크롤링됨-미색인 7 — 변화 없음. 유입은 Bing·DDG·Yahoo가 전부.

## 작업 (11/9)
1. **health 50개 주: "2027 Health Insurance Costs in [State] by Age (Before Subsidies)" 섹션 + FAQ** — KFF 2027 평균 benchmark(40세, 11/6 OR·CA 정정 반영) + 2026 대비 변화·순위 + 연방 기본 연령곡선으로 21/26/30/35/40/45/50/55/60/64세, 부부, 4인 가족(40세 2명+15세 미만 2명). 예외: NY·VT(연령 무관, 1인/부부만), MA(2:1 자체 곡선, 40세·부부만), AL·MN·MS·OR·UT(자체 곡선 → '근사치' 주석). 담배 할증 주별 문구. 생성기: /home/claude/gen/health27.py (있으면 skip).
2. **health 50개 주 기존 템플릿 수치 교체** — 상단 지표 박스·"Average Health Insurance Costs" 표·meta description의 옛 추정치(예: NY $518, VT $562)를 KFF 2027 값으로, 도시별 표는 같은 비율로 재조정. TX FAQ·보조금 예시 주석 정리(2026 예시는 그대로, 2027 값 별도 표기).
3. **states/health-insurance/ 인덱스**: 카드 문구를 2027 40세 값으로, 51개 주 표(40세·변화율·4인 가족) 추가. 알래스카 "최고"→2위, 버몬트 최고, 뉴멕시코 '저가 시장' 문구 삭제.
4. **신규: blog/health-insurance-company-leaving-marketplace-2027** — 2027 철수 보험사 주별 표(Cigna 11개 주, Molina, Medica, CareSource, PacificSource, Providence, BSW, Ambetter, UHC GA, Cox MO, ConnectiCare, Mending, UCare), 아무것도 안 하면(HealthCare.gov 다른 보험사로 자동 배정 / 콜로라도는 Cigna 자동배정 안 함 / 직접가입은 1/1 무보험), 마감(12/15·1/15·전후 60일 SEP), 대체 플랜 고르는 법. 철수 정보 없던 NC·TX·AR·UT·SC 주 페이지에 보강 + FAQ, FL Molina '불확실'→철수로 수정, 29개 해당 주 페이지에서 허브 링크. **KY Molina는 출처 간 충돌(주 페이지엔 2027 요율 신청 보험사로 나옴) → 허브에 '보도 기준, 통지서 확인' 단서.**
5. 사장·임원 급여 허브: "Officers Who Draw Little or No Salary" 섹션 + FAQ(최소 급여 미만/무급이면 최소액으로 과금, TX $7,800·TN $67,600, TX는 산재 자체가 선택).
- WC 최대치 ND·WV·WI·WY: 이번에도 기관 원문 확인 실패(WI는 2025.1.1 기준 $1,326만 확인 — 2026 값 미확인이라 미기재).
- 검증: 478파일, json/균형/링크/FAQ 0, 390/1280 넘침 0.

## 다음
1. 11/16 데이터: health 주별 '나이별' 섹션 반응(오픈등록 1/15까지 핵심 시즌), 철수 허브, 사장 급여 허브 순위 유지.
2. KY Molina 2027 참여 여부 확인 → 허브·KY 페이지 정리.
3. 후보: WC 신체부위별 보상 주수(body part schedule) 클러스터 — "body part values in workers comp in delaware 2026" 등 근로자 쪽 쿼리, 로펌 경쟁(중간). STR 도시별 요건, Amazon 카테고리별 롱테일.
4. 이월: WC 최대치 ND·WV·WI·WY, NY 2026.7.1; renters·business 수작업 재작성; Utah DOPL aggregate.

# MyInsuranceCalc.com 인수인계 (2026-11-03 — 27회차, 신규 키워드 회차)

## 키워드 조사 (구글 자동완성 차단 → WebSearch SERP 구성으로 경쟁 판정)
| 후보 | SERP | 판정 |
|---|---|---|
| amazon seller insurance requirements 2026 / enhanced safety categories | 셀러 블로그·벤더(Assureful) — 11/2 시행 신규 | 낮음~중간 → **작성** |
| walmart marketplace insurance requirements | 월마트 공식·벤더 | 낮음 → **작성** |
| TikTok Shop/Etsy/Target Plus/Faire seller insurance | 벤더 | 낮음 → **비교 허브 작성** |
| life insurance after stroke/TIA | 영국 사이트·MoneyGeek | 중간 → **작성** |
| life insurance with epilepsy | Policygenius·MoneyGeek | 중간~강함 → 발작 없는 기간 롱테일로 **작성** |
| life insurance with AFib | — | 기존 heart-disease 글에 섹션 있음 → 중복, 제외 |
| life insurance for visa holders | Guardian·Policygenius·SelectQuote | 중간~강함 → 보류 |
| remote employee in another state WC | 로펌·IRMI·주정부 FAQ | 중간 → 다음 후보 |
| nanny/household WC | GTM·HomeWork Solutions | 중간~강함 → 보류 |
| short-term rental permit insurance requirement [city] | 시 조례 PDF만 | 낮음, 도시별 검증 작업량 큼 → **다음 신규 클러스터 후보** |
| IRMAA 2027 | 전망 사이트 포화 | 제외 |

## 작업 (11/3) — 신규 5개
1. **신규 클러스터: 이커머스 셀러 보험**
   - blog/amazon-seller-insurance-requirements-2026 — 11/2 시행(9/3 공지): 11개 enhanced safety 카테고리 리스팅 1개라도 있으면 매출 무관 $1M/$1M. 그 외 $10K/월 → 30일 규정 유지. 증권 요건(CGL/umbrella/excess, occurrence, 공제 ≤$10K, AI "Amazon.com Services LLC and its affiliates and assignees", 명의 일치), 중국 본토 셀러 AIA 강제, 45일 유예(셀러 서비스 업체 보도, 공지엔 없음), 비용 범위·단가당 보험료 표, 체크리스트.
   - blog/walmart-marketplace-insurance-requirements — $100K GMV/12개월 또는 요청 시, $1M/$2M, COI 문구 2가지(Walmart Inc. 702 SW 8th Street 주소 / AI), Amazon 비교, 거절 사유. 출처: Walmart Marketplace Learn.
   - blog/marketplace-seller-insurance-requirements (허브) — Amazon·Walmart·Target Plus($5M, Zentail 가이드 인용)·TikTok Shop(전원 의무 아님)·Faire·Etsy·eBay·Shopify 비교, COI 문구 표, 모든 채널 한 증권 구성(1M/2M, blanket AI, CG 20 15 vendors).
2. **생명보험 질환 클러스터 확장**
   - blog/life-insurance-after-stroke-tia — 유형별 대기(TIA 3~6개월, 허혈성 6~12개월, 출혈성 ~2년), 경과 시간별 결과, 심사 요소, 테이블 비용(25%/table), 기존 증권 전환권, 대안.
   - blog/life-insurance-with-epilepsy — 발작 유형·무발작 기간별 등급(2년 Standard, 5년 Preferred), SUDEP 7~17%(Gen Re), 약물 수, 장애보험은 5년 무발작 기준.
3. 배선: blog/index 카드 5, llms.txt "### New Guides (November 2026)" 신설, sitemap 5, 사이드바 링크(additional-insured·COI·contracts·business 계산기 / heart·BP·depression·sleep apnea·table-rating), 홈 가이드 갱신.
4. **article.py에 date/month 인자 추가**(기본값 10/14 그대로). 이전에 10/14로 찍혀 있던 schedule-rating(10/20)·owner-officer(10/26)·cost-per-employee(11/2) 날짜 바로잡음. 앞으로 신규 글은 `build(..., date='YYYY-MM-DD', month='Month YYYY')`.
- 검증: 477파일, json/균형/링크/FAQ 0, 390/1280 넘침 0.

## 다음
1. 11/9 데이터: 셀러 3개·질환 2개 첫 반응, 비용 허브·TX 주택.
2. 셀러 클러스터 확장 후보: 카테고리별(보충제·어린이·리튬배터리) Amazon 요건 롱테일, product recall insurance, TikTok Shop 의무화 공지 나오면 갱신.
3. STR 도시별 보험 요건 클러스터(도시 조례 직접 확인 필요).
4. 이월: WC 최대치 ND·WV·WI·WY, NY 2026.7.1; renters·business 수작업 재작성; Utah DOPL aggregate.

# MyInsuranceCalc.com 인수인계 (2026-11-02 — 26회차)

## 데이터 (Bing 11/2, GSC ~10/31, GA4 10/5~11/1)
- Bing 노출 34,825→36,682, 클릭 206→228. pilots는 여전히 비인간(31,655/2).
- **10/26 신규 사장·임원 급여 글: 첫 주 노출 45·클릭 3·순위 4.3** — "executive officer workers comp payroll limits", "owner minimum salary for workers comp in illinois", "work payroll for llc owner in kansas"로 클릭. WC IL 24→81(클릭 5), OH 15→44, TN 75→98, NV 27→42. EMR 계산기 555→639(클릭 15). H-1B/E-2 글 첫 클릭("health insurance for e2 visa holder 2027").
- 새 신호: **직원 1인당 산재 비용** — "il work comp ins cost per employee", "wi work comp ins cost per employee"(둘 다 클릭), "how much does workmans comp cost an employer in arizona", "how do employers calculate workers comp for employees in oregon", "what percentage of pay is w/c in nm" → 이번에 대응.
- 오픈등록: health TX 214·FL 185·WA 161·MI 52·NJ 6→24·MA 32. home TX 139→200(쿼리: 텍사스 평균, 2027 전망, 카운티).
- Google: 발견됨-미색인 30, 크롤링됨-미색인 7 — 변화 없음(강등 지속). GA4 활성 417(bing 125, ddg 45, yahoo 24, chatgpt 2 첫 유입).

## 작업 (11/2)
1. **신규: blog/workers-comp-cost-per-employee-by-state** — 오리건 DCBS 2024 보험료율 순위(2024.1.1 요율, 중앙값 $1.09/$100) 51개 표 + $50,000 직원 연·월 비용, 계산식 예시(EMR·schedule 적용), 내 숫자가 다른 이유, 주 그룹별 대략 범위. 다음 오리건 연구(2026년판)가 나오면 표 갱신.
2. **WC 50개 주 페이지에 "What Workers' Comp Costs per Employee in [State]" 섹션 + FAQ** — 오리건 지수, 순위, 중앙값 대비 %, $35k/$50k/$75k 직원 연·월 비용. 페이지 상단 템플릿 '평균 요율'과 숫자가 다른 점은 본문에 설명(업종 구성이 달라서). 생성기: /home/claude/gen/wc_cost.py (`python3 wc_cost.py states`, 있으면 skip).
3. **WC 최대치 추가: NC $1,446(2026, 최소 $30), OR $1,943.41(2026.7.1 = SAWW $1,461.21×133%), RI $1,622(2025.10.1), SD $1,152(최소 $576, 2026.7.1), VT $1,914(최소 $638, 2026.7.1).** 남은 미기재: ND, WV, WI, WY (기관 표가 텍스트로 안 열림).
4. **Texas 주택: "What Texas Homeowners Actually Pay: TDI Data, 2021–2025" 섹션 + FAQ 2** — 평균 보험료 $3,489(2025)·보장액 $432,800, 연도별 인상률, 2026.10.8 TDI 발표(7/1 이후 신고 평균 −4.3%, 약 70만 계약; ASI −6%, Farm Bureau −5.2%), 상위 10개 그룹 점유율, TWIA 14개 해안 카운티.
5. 홈 '새 가이드' 목록 갱신.

## 주의 (컨테이너 교체 후)
- 저장소 위치: /home/claude/myinsurancecalc- (/home/claude/site 심볼릭 링크). **얕은 클론이라 `git log` 날짜로 sitemap lastmod 전체 재생성 금지** — 이번 커밋에서 바뀐 파일만 갱신.
- **gen/home_build_OLD_do_not_run.py는 첨부로 복원된 옛 버전(현재 홈 디자인 이전)** — 실행하면 홈이 되돌아감. 홈 가이드 목록만 바꿀 땐 gen/home_guides.py 사용.

## 다음
1. 11/9 데이터: 비용 허브·주별 비용 섹션 유입, TX 주택 섹션 반응.
2. WC 최대치 ND·WV·WI·WY, NY 2026.7.1 값.
3. 이월: renters·business 수작업 재작성, Utah DOPL aggregate.

# 메인 리뉴얼 (2026-10-27)
- index.html을 주 타일맵 중심으로 교체: 보장 종류 7개(health 기본·car·home·renters·life·WC·business) 선택 → 50개 주 타일이 /states/{type}/{state}.html로 링크. 선택에 따라 실제 규칙으로 노란 표시(health=자체 거래소 21개 주, car=no-fault 12개, home=허리케인 % 공제 19개, life=상속·유산세 16개, WC=독점기금 4개; renters·business는 표시 없음). 선택은 localStorage 기억(try/catch). 아래: 계산기 32개를 카테고리별 "보장 내역표" 형태로(남색 머리줄 + 줄무늬 행, 데스크톱 2열·모바일 1열; 사용자 확정 2026-10-27 — 다른 프로젝트의 색 패널+카드형과 겹치지 않게 유지), 최신 가이드 6개(blog/index 순서 자동), 등록 배지.
- 폰트: 홈만 Public Sans(Google Fonts). 생성기: /home/claude/gen/home_build.py (배지는 커밋 c407f48의 옛 index에서 추출).
- 푸터(nav.js, 사이트 전체): 도구 목록 제거 → Calculators/State guides/Guides/About/Privacy policy/Contact + 면책 문구 + ©. 밝은 배경.
- **노란 표시 주 목록을 바꾸면 home_build.py의 COV 리스트도 같이 고칠 것.**

# MyInsuranceCalc.com 인수인계 (2026-10-26 — 25회차)

## 데이터 (Bing 10/26, GSC ~10/24, GA4 9/28~10/25)
- Bing 노출 28,469→34,825, 클릭 181→206. 증가분 대부분 pilots(비인간, 클릭 2 고정). how-to-lower-car-insurance 777/1 그대로(보고서 수치 고정 — 비인간/정체로 판단, 조치 없음).
- 실질 성장: emr-calculator 445→555(클릭 14), health WA 66→141·FL 111→166·MI 5→37·TX 144→168(오픈등록 11/1 직전), home TX 82→139, WC CO 3→47(쿼리 "colorado workers compensation requirements" 37회, 순위 8.8, 클릭 0), WC MD 20→47(클릭 6), TN 49→75.
- **반복 신호: 사장/임원 급여 기준 쿼리** — 지난주 TN·CO·MS, 이번 주 NE("salary caps for employer contributions")·UT("annual premium cap") → 이번에 대응.
- 10/14 신규 9개 + 10/20 schedule rating: Bing 페이지 보고서엔 아직 없음(GA4엔 각 1뷰). Google은 신규 9개 전부 '발견됨-미색인'으로 들어감(19→29), 크롤링됨-미색인 3→7(NY·PA 주택, NH·GA 생명, 간호사·전립선·난소암 블로그 — 오래된 크롤링). 강등 상태 지속.
- GA4 활성 362(bing 105, ddg 36, yahoo 25).

## 작업 (10/26)
1. **신규: blog/workers-comp-owner-officer-payroll-limits** — 46개 주+DC 임원 최소·최대 급여, 개인사업자·파트너 정액/상한, 적용일 표 + 예시. 출처: ICW Group 2026 청구 표, LUBA(2026.5.5; AR·TX 2026.7.1 값). 독점기금 4개 주(OH·ND·WA·WY) 제외. 경쟁: 전용 표는 workercompexemption.help 정도.
2. **WC 46개 주 페이지에 "Owner and Officer Payroll Limits in [State]" 섹션 + FAQ** (예시 계산, FL·TN 건설업, CO·MO 정액, TX·NV 특이사항). 생성기: /home/claude/gen/officer_pay.py (`python3 officer_pay.py states`, 이미 있으면 skip).
3. **Colorado WC: "Who Must Carry Workers' Comp in Colorado (and Who Is Exempt)" 섹션 + FAQ 2** — 1인 이상 의무, 10% 이상 임원·LLC 멤버 거부 가능, 면제 범주(가사·$2,000 미만 임시·부동산 커미션 등), 독립계약자 기준, 벌금 C.R.S. 8-43-409(초회 일 $250 이하, 이후 일 $250~$500).
4. Utah WC 최대 $1,376(2026.7.1, Labor Commission) + 최소 $45(+부양가족 $20) 채움. → **최대치 미기재 남은 주: NC, ND, OR, RI, SD, VT, WV, WI, WY** (WebFetch가 검색결과 URL만 허용하도록 바뀌어 기관 PDF 직접 열기 실패 — 다음에 검색 결과 링크로 재시도).
5. 감사 가이드에 사장 급여 섹션 추가, WC 계산기·ghost/schedule rating/EMR/freelancer 글에서 신규 허브 링크.
- 검증: 471파일, ld+json 0, 태그 균형 0, 깨진 링크 0, FAQ 1:1 0, sitemap 470, 390/1280 넘침 0.

## 다음
1. 11/2 데이터: 신규 11개 Bing 반응, CO WC CTR, 사장 급여 쿼리 유입 여부.
2. WC 최대치 9개 주 채우기, NY 2026.7.1 최대치 확인.
3. 오픈등록(11/1~) 기간 health 주별 페이지 노출 추적 — WA·MI 급상승. 필요 시 WA·MI에 2027 가입 일정/플랜 변화 보강.
4. 이월: renters·business 수작업 재작성, Utah DOPL aggregate.

# MyInsuranceCalc.com 인수인계 (2026-10-20 — 24회차)

## 데이터 (Bing 10/20, GSC ~10/17, GA4 9/22~10/19)
- Bing 페이지 합계 노출 17,585→28,469, 클릭 160→181. 증가분 대부분은 pilots(14,403→24,749, 클릭 2 그대로 = 비인간 노출, 조치 없음).
- 실질 성장: emr-calculator 301→445(클릭 12), health TX 92→144·FL 62→111·WA 26→66(오픈등록 시즌), home TX 26→82, table-rating 93→121, WC MN 18→40·ME 56→71(클릭 6).
- **키워드 신호: 근로자 쪽 질문이 WC 주별 페이지로 대거 유입** — "how much does nj workers comp pay", "in indiana why did my workman comp pay drop in half", "maximum work comp pay in mn", "va what percentage does workers comp pay", "what do they base your work comp check on in il", "minimum compensation rate in south carolina", "maximum worker's comp rate maryland 2026" 등 12개 주 이상.
- how-to-lower-car-insurance: 노출 777·순위 7.1·클릭 1 → pilots와 같은 비인간 패턴 의심, 조치 보류(다음 주 재확인).
- 10/14 신규 9개: Bing 보고서엔 아직 없음(GA4엔 이민자 허브·ISN 각 1뷰). 다음 주 판정.
- Google: 크롤링됨-미색인 3, 발견됨-미색인 19 그대로. 평균 순위 50~90 → 여전히 강등. GA4 활성 314(bing 94, ddg 27, yahoo 16, copilot 10).

## 작업 (10/20)
1. **WC 48개 주에 "How Much Workers' Comp Pays in [State] (2026)" 섹션 + FAQ** (NJ·IN은 10/12 수작업 섹션 유지). 표: 급여율, 최대(발효일), 최소(TX·TN·VA·WA), 대기기간, 소급 지급 기준. 기존 템플릿 문단과 "Maximum Weekly Benefit" 섹션·FAQ는 제거·대체.
   - 최대치 출처: SSA POMS DI 52150.045(2026.10.06 갱신, AL~NY) / TX TDI(FY2027 $1,314·최소 $197) / TN BWC($1,488.30·$202.95) / VA WCC($1,507.01·$376.75) / WA L&I(월 $9,981·최소 월 $1,247.63) / OK 2026 요율표($1,128.66) / OH·PA·SC는 기존 주 발표값.
   - **최대치 미기재(기관명만): NC, ND, OR, RI, SD, UT, VT, WV, WI, WY** — 1차 자료로 2026 값을 못 찾음. 다음에 기관 자료 확인되면 추가.
   - 소급 기준 미기재(확신 없음): HI, MT, NV(문장으로 대체), ND, OK, RI, VT, WY.
   - **템플릿 오류 정정**: CA "70%"→66⅔%, WY "세후 80%"→월소득 66⅔%, WV "70%"→66⅔%.
   - 갱신: CT $1,776(10/1/26), IL $2,045.63(7/15/26), LA $903(9/1/26), MN $1,594.08(10/1/26), MA $2,007.20(10/1/26) — business 페이지 4곳(CT·IL·LA·MN) 수치도 갱신.
   - 섹션 생성기: /home/claude/gen/wc_pay.py (main 가드 있음, 재실행 시 이미 있는 주는 skip).
2. **신규: blog/workers-comp-schedule-rating** — "xmod/schedule modification" 쿼리 대응. SERP가 규제기관 PDF뿐(경쟁 약). NCRB·PCRB 플랜 표(±25%, 카테고리별 한도, NC $2,500 최소), 계산 순서(manual×EMR×schedule→할인·expense constant), 예시. EMR 계산기·WC 계산기·EMR/ISN/ghost 글 연결.
3. **prostate 글에 "Is Gleason 6 Considered Cancer by Insurance Companies?" 섹션 + FAQ 2** (Bing 쿼리 9회·순위 3.4 대응). CI 부분지급 예: Sun Life 캐나다 T1a/T1b 15%·$50,000 한도.
4. health 50개 주 페이지 "ACA Subsidies" 섹션에 2027 이민자 보조금 변경 안내 + 이민자 허브 링크(신규 클러스터로 내부링크 공급).
5. **CSS: 2열(라벨/값) 표는 모바일에서 가로 스크롤 없이 화면에 맞게** (`.table-scroll table:not(:has(tr > :nth-child(3))) {min-width:0}`) — 사이트 전체 2열 표 적용.
- 검증: 470파일, ld+json 0, 태그 균형 0, 깨진 링크 0, FAQ 1:1 0, sitemap 469, WC 전 주+블로그 전체 390/1280 넘침 0.

## 다음
1. 10/27 데이터: 신규 10개(10/14 9개 + schedule rating) Bing 반응, WC 근로자 섹션 CTR 변화.
2. WC 최대치 미기재 10개 주 1차 자료 확인 후 채우기. NY는 POMS가 2025.7.1 값이라 2026.7.1 값 확인 필요.
3. 후보(쿼리 확인됨): "workers comp minimum/maximum payroll for owners/officers by state"(TN·CO·MS 쿼리) — NCCI 주별 임원 최소·최대 급여 표가 필요(자료 확보가 관건). "body part values / scheduled loss by state"는 로펌·ProPublica가 강해서 보류.
4. 이월: renters·business 수작업 재작성, Utah DOPL aggregate.

# MyInsuranceCalc.com 인수인계 (2026-10-14 — 23회차, 신규 키워드 발굴·클러스터 확장)

**요청**: GSC/보유 데이터 밖(구글 자동완성·레딧/포럼·네이버/워킹유에스·SERP)에서 문서는 적고 관심 있는 키워드 발굴 → 경쟁 강도 체크 → 롱테일·클러스터 단위 신규.

## 발굴 방법 (다음에도 그대로)
- 구글 자동완성: WebFetch `https://suggestqueries.google.com/complete/search?client=firefox&q=...` 작동함(시드: "can i get life insurance if i", "does homeowners insurance cover", "workers comp for", "insurance for mobile", "certificate of insurance for", "how old can a roof be for insurance", "health insurance for h1b", "medicare advantage plan discontinued" 등).
- reddit.com WebFetch는 차단, `site:reddit.com` 검색도 레딧 결과가 거의 안 나옴 → 자동완성의 "~ reddit" 접미사로 관심도 판단. 네이버 자동완성(ac.search.naver.com)은 권한 요청 필요 → WebSearch 한국어 쿼리(workingus 등)로 대체.
- 경쟁 판정: 상위 10개가 정부 PDF·옹호단체·업계지·업체 영업페이지·포럼뿐이면 '약', NerdWallet/Policygenius/SelectQuote/MoneyGeek급 전용 글이 다수면 '강'.

## 신규 9페이지 (모두 sitemap·blog/index·llms.txt·관련 페이지 링크 연결)
| 클러스터 | 페이지 | 타깃 키워드 | 경쟁 |
|---|---|---|---|
| **신규: 이민자·비자 건강보험** | blog/aca-subsidies-for-immigrants-2027 (허브) | aca subsidies immigrants 2027, green card / refugee / TPS subsidy | 약 (KFF·주 거래소 PDF뿐) |
| 〃 | blog/health-insurance-h1b-e2-visa-holders-2027 | health insurance for h1b visa holders (+reddit), can e2 visa holders get health insurance | 약 |
| 〃 | blog/health-coverage-refugees-asylees-tps-2027 | refugee/asylee medicaid oct 2026, TPS medicare 2027 | 약 |
| **신규: Medicare** | blog/medicare-advantage-plan-discontinued-2027 | my medicare advantage plan is being discontinued, guaranteed issue after advantage plan discontinued | 약~중 (뉴스 위주) |
| 확장: 계약자 B2B | blog/isnetworld-avetta-insurance-requirements | isnetworld insurance requirements, is isnetworld worth it, avetta | 약 |
| 확장: COI | blog/certificate-of-insurance-for-movers | certificate of insurance for moving company | 약 (이사업체 영업페이지뿐) |
| 확장: 주택 | blog/how-old-can-a-roof-be-for-insurance | how old can a roof be for insurance (+florida), will insurance cover a 20 year old roof | 약~중 |
| 〃 | blog/unknown-roof-age-insurance | unknown roof age insurance, how to prove roof age | 약 |
| 신규: 전기자전거 | blog/new-jersey-e-bike-insurance-requirement | e-bike insurance nj | 중 |

- 핵심 사실(1차 자료 확인): H.R.1 §71301 — 2027.1.1부터 PTC/CSR은 LPR·쿠바/아이티 입국자·COFA만. §71302 — 2026부터 100% FPL 미만 체류자격 Medicaid 불가자 PTC 없음. §71109 — 2026.10.1 Medicaid/CHIP 연방재원 동일 3그룹 한정(CHIPRA 214·응급 Medicaid 유지). §71201 — Medicare 2027 초 종료(CMA 팩트시트: 2027.2.1, 1월 혼재; CMS 규칙 2026.7.16 제안 단계). 2027 OE: HealthCare.gov 11/1~1/15(12/15까지 1/1 개시). HSA 한도 2027 $4,500/$9,000. Part D 2027 OOP 상한 $2,400·공제 최대 $700. Medigap GI 플랜 A,B,D,G,K,L(+C,F 2020 이전 자격). FL 627.7011(5)(b)(c) 15년·잔여수명 5년. NJ e-bike: 2026.7.19 준수, 저속 페달보조는 등록만·20mph+는 15/30/5+PIP(Insurance Journal).
- **보류(이번에 안 한 것)**: catastrophic plan over 30(2027 자격이 7월 법원 stay로 유동적 — 확정 후 작성), Medigap birthday rule 주별(SelectQuote·US News·MedicareFAQ 장악), 외국 면허 자동차보험(MoneyGeek·Insurify 장악), 주별 Medicaid 근로요건(정부·뉴스 장악, CPC 낮음), GLP-1 생명보험 단독 페이지(기존 obesity 글과 잠식 → 대신 obesity 글 GLP-1 섹션 정정·보강: 절반 인정 규칙, Standard 상한 경향, Rx DB, 중단 시 2/3 재증가).

## 기타 정비
- tools 18개 + life-after-dui: FAQ 스키마 질문문구를 화면 h3와 일치시키고, 스키마에만 있던 Q 8개는 화면에 추가(FAQ 1:1 위반 0).
- states/health-insurance/index: 2027 OE·이민자 변경 안내 문단 + 카드 문구 정정(CA Medi-Cal 동결, FL 450만+, CO Colorado Option).
- 검증: 469파일, ld+json 0, div/table/ul/ol 0, 깨진 링크 0, FAQ 1:1 0, sitemap 468(중복 0), 390/1280 넘침 0. 기사 생성기: /home/claude/gen/article.py(import 안전한 순수 함수) + p_*.py.

## 다음
1. 10/19 Bing 데이터로 신규 9개 노출 확인. 이민자 클러스터가 붙으면 확장 후보: "health insurance for green card holders 5 year bar", "H-4 EAD health insurance", "OPT health insurance gap", 주별 lawfully present 주정부 프로그램(CA/NY/IL/WA/MA).
2. Medicare 클러스터 확장 후보(경쟁 덜한 롱테일): Medigap trial right, Part D 2027 $2,400 cap 계산기형, IRMAA 2027.
3. B2B: Avetta 단독·Highwire/Veriforce, "COI for events/vendors/farmers market"(자동완성 확인됨).
4. 지난 회차 이월: renters·business 수작업 재작성(중복 50%대), Utah DOPL aggregate 재확인.

# MyInsuranceCalc.com 인수인계 (2026-10-12 — 22회차)

## 데이터 (Bing 10/12, GSC, GA4)
- Bing이 주 채널. `life insurance private pilot` 노출 13,787·클릭 0(pilots 페이지 14,403/2) → 비인간 노출로 판단, 추가 조치 없음.
- **EMR 클러스터 성장**: tools/emr-calculator 301/11, workers-comp/new-jersey 215/5, indiana 46/3. 쿼리에 `list the experience modifications rate (emr) for your firm for the last three years` (사전심사 양식 문구), `how much does an accident effect … emr` 등장 → 신규 글로 대응.
- business 주별 페이지가 처음으로 1~10 노출·클릭 발생(NY/FL/KS/NJ/IN/DE/CT/NV 등) — 10/6 보강 효과 초기 신호.
- Google: 크롤링됨-색인안됨 3, 발견됨-색인안됨 19. 여전히 알고리즘 강등 상태(GSC 3일 지연). GA4 활성 사용자 275.

## 작업 (10/12)
1. **신규: blog/emr-on-prequalification-forms.html** — "How to Report Your EMR on a Prequalification Form (Last 3 Years, No EMR, New Owners)". 기존 emr-calculator/ghost-policy/contracts 글과 중복 확인 후 '양식 작성' 의도로 분리(롱테일). 3년 기준 표(요율 발효일), EMR 레터·워크시트, EMR 없음→1.00+에이전트 레터, 다주(독립 요율국·독점기금) 복수 mod, ERM-14 소유권 변경 90일, 0.80/1.00/1.20/1.57 의미 표, TRIR/DART 공식, FAQ 5. 연결: blog/index 카드, emr-calculator 본문, insurance-requirements-in-contracts(본문+사이드바), hiring-subcontractors(사이드바), sitemap.
2. **WC 근로자 관점 섹션**: new-jersey(70% 임금, 최대 $1,199/최소 $320, 7일 대기·7일 초과 시 소급, 400주), indiana(TTD→TPD 전환 시 수령액 감소, MMI→PPI degree, 500/300주, 첫 7일 21일 규칙, 2026.7.1 최대 $878). 각 FAQ.
3. **business 6개 수작업 섹션**(FAQ 앞, FAQ 1개씩): alabama(5인+, 임원·LLC 멤버 포함), utah(1인+, 30/65/25+PIP $3k, DOPL 2026 봄 $1M per occurrence — **aggregate 수치 불확실, 페이지엔 DOPL 확인 권고로 표기**), nevada(주기금 없음 1999 민영화, NSCB WC 증빙), connecticut(벌금 $500/인 또는 $5,000 중 작은 값→일 $100 최대 $50k, 건설 일 $300 작업중지, 중죄, 최대 $1,716), south-carolina(4인+ & $3,000 급여 기준, statutory employer), kansas(급여 $20,000 초과, 가입 확인 검색, PIP).
4. 문법 정정: "What a A/E/I/O/U…" → "an" 12건, "a Alabama/Idaho/Indiana/Oregon…" → "an" 14건(business·WC).
- 검증: 460파일, ld+json 0, div/table 0, 깨진 링크 0, FAQ 1:1, sitemap 459, 390/1280 넘침 0. sitemap lastmod git 기준 재생성.

## 다음 우선순위
1. **renters·business 수작업 재작성**(최근접 중복 54%/50% — 가장 높음). business는 노출이 붙기 시작한 주(NY/FL/KS/NJ/IN/CT/NV/DE/TN/NC) 먼저.
2. EMR 신규 글 + 9/29~10/6 심화 페이지 Bing 반응 판정(10/19 데이터).
3. Utah DOPL 보험 한도(aggregate) 재확인.
4. 11/1 ACA 오픈등록 시즌: health 주별 페이지 노출 변화 추적.

## 하지 말 것
- 생성 모듈 import 금지(재실행되어 섹션 중복 삽입).
- IndexNow 재논의·제휴 제안 반복·대시보드/시각화 금지. 공격적 확장 전략 유지.
- 토큰 없이도 세션 GitHub 프록시로 push 가능(add_repo push 후 remote를 plain URL로).

# MyInsuranceCalc.com 인수인계 (2026-10-06 3차 — AdSense 대비 전체 states 보강 완료)

**요청**: 템플릿 states 페이지 전부 보강(신규 페이지 없음) + 사이트맵 최신화.

## 결과
- **states 350페이지 전부 손댐.** 카테고리별 검증된 다중 주 데이터로 주별 섹션 + FAQ 추가:
  - health 37: healthinsurance.org 주별 가이드(2026.5~10 갱신) — 2026 인상률, 2027 철수/진입, 가입자·보조금·순보험료, 주 프로그램, 2027 OE. Medicaid 확대 여부는 추출 오류가 있어 내 지식으로 교차검증함(AL은 미확대).
  - life 47: ACS 2024 중위가구소득 → 10배 법칙 필요보장, 주 상속/유산세(2026), 보증기금 한도표(NOLHGA 계열 표), 부부공동재산 8개 주.
  - car 50: 최소한도·무과실/PIP·UM 의무·무보험률 비교.
  - home 50: $1,000당 보험료 순위, 최후 보험자(FAIR/Beach/Citizens 34개 주 명칭), 허리케인 공제 19개 주+DC 계산 예시, CA 지진(CEA).
  - renters 50: ACS 2024 중위 임대료 대비 보험료, 위험 유형별 핵심 보장(홍수 NFIP·도난 sublimit 등).
  - WC 35: 요율기관(NCCI/독립 요율국/독점기금), 주 기금·상호사, 의무가입 기준, 2026 최대 주급(SSA POMS 차트).
  - business 44: 법정 필수 보험 표(WC·자동차 최소·주 유급휴가/장애 프로그램 11개 주) + WC 시장 메모.
- **사실 오류 정정(중요)**: 자동차 최소한도 9개 주(CA 30/60/15, FL PIP+PD, HI 40/80/20, MA 25/50/30, NJ 35/70/25, NC 50/100/50, UT 30/65/25, VA 50/100/25, TN 25/50/25) / 주택 FAIR plan 없는데 '있음'으로 쓴 AZ·ME·NH / 세입자 신용점수 '금지'로 잘못 쓴 HI·OR·UT / 생명 유산세 기준 MA($2M)·WA(약 $3M)·CT($15M)·RI / WC 주기금 오류 AZ('Pinnacle'→CopperPoint 민영화)·NV(1999 민영화)·WV.
- **카테고리 공통 상투문장 제거**: 한 카테고리 60% 이상 페이지에 똑같이 있는 문장 삭제(ACA 보조금 규칙 문장은 보존), 비게 된 소제목 188개 삭제.
- **최근접 페이지 본문 중복(중앙값)**: car 52→39%, home 48→38%, renters 67→54%, life 52→36%, health 55→29%, WC 49→32%, business 67→50%.
- FAQPage 스키마 텍스트의 HTML 엔티티(&rsquo; 등) 정리(23파일).
- 사이트맵 lastmod 재생성(351개 URL이 2026-10-06).

## 남은 리스크 / 다음
- 생성 섹션도 주 이름·숫자만 다른 문장 구조라 renters·business는 여전히 중복 50%대. 다음 단계는 수작업 재작성(9~10월에 손으로 쓴 페이지들은 20~30%대).
- 9/29~10/6 심화 페이지의 Bing 반응(pilots, new-mexico, health 등)은 10/12 데이터로 판정.
- 생성 스크립트(/home/claude/*_gen.py)는 세션 샌드박스에만 있음. **주의: 생성 모듈을 import하면 재실행되어 섹션이 중복 삽입된다(이번에 home에서 한 번 발생, git checkout으로 복구).**

# MyInsuranceCalc.com 인수인계 (2026-10-06 2차 — 보강 계속 + 사이트맵 최신화)

## 작업
1. **health 6개 추가 심화**: tennessee(61.8→44.7%), ohio(63.5→48.0%), florida(56.7→42.9%), georgia(60.2→39.1%), california(51.9→38.6%), michigan(59.3→47.9%) — 2027 보험사 철수/진입, 2027 제안 인상률 표, 2026 순보험료, 주별 제도(Georgia Access·Pathways, CA 주 보조금, TN 커버리지 갭).
2. **사실 오류 정정(거래소 이름/상태)**: georgia(Georgia Access 2025~), **maine(CoverME.gov — 기존 'Federal' 오류)**, **virginia(주 거래소 2023~ — 기존 'Federal' 오류, 2027 OE 11/1~12/31)**, hawaii(Hawaii Health Connector는 2015년 폐쇄 → HealthCare.gov), **oregon(ExploreHealthOR.gov 2026.11.1 개시)**, california(Medi-Cal 미등록 이민자 신규가입 동결, 주 보조금 400~600% FPL → 2026 ≤165%·2027 ≤200%), florida(가입자 300만+ → 454만).
3. **WC 2개**: idaho(32.5%: 면제 목록, $2/인/일 또는 $25/일, 10% 급여 가산, 보험료 2% premium tax — Bing `idaho workers compensation fees` 직답, 2026 −2.5%·9년 연속), washington(28.9%: **시간당 요율·근로자 25% 부담**, 2026 +4.9%, stop-gap, 타주 작업). **WA 템플릿의 '(Payroll/100)×요율' 공식은 오류라 시간 기준으로 정정.**
4. **사이트맵 최신화**: 458개 URL 전부에 `<lastmod>` 추가(각 파일의 git 마지막 커밋일). 누락·유령 URL 0 확인. 이후 페이지를 수정하면 lastmod도 갱신할 것 — 아래 스크립트 방식: `git log -1 --format=%cs -- <path>`로 재생성.
- 검증: 459파일, ld+json 0, div/table 0, 깨진 링크 0, FAQ 1:1, 390/1280 넘침 0.
- **누적 심화: WC 15 + business 6 + health 13 + life 3 = 37페이지.** 거래소 정보 정정은 health 50개 중 11개 주.

## 남은 것 / 메모
- health 심화 페이지 중복이 39~48%로 높다 — 템플릿 문단(평균비용 도입문, 도시표 설명, CSR 문단, 팁 목록)이 50개 주에 동일. 다음 단계는 **템플릿 문단 자체를 주별 문장으로 교체**.
- wyoming WC: 공식 자료에서 검증된 사실이 부족해 이번엔 보류(독점기금이라는 점만 확인).
- 나머지 health 주(노출 적음)와 car/home/renters 카테고리는 아직 전부 템플릿.

# MyInsuranceCalc.com 인수인계 (2026-10-06 추가 — AdSense 대비 보강, 21회차 보충)

**배경**: 사용자 요청 — AdSense 심사 중, 할 수 있는 보강은 미리 해 두기. Bing 노출이 붙은 health/life 주별 페이지 위주(11/1 오픈등록 시즌 대비).

## 작업 (10/6) — 8페이지 + 오래된 사실 정정
| 페이지 | 중복 | 핵심 |
|---|---|---|
| health/new-york | 51.0→30.5% | **Essential Plan 2026.7.1 변경**(200~250% FPL 제외, BHP 복귀, DACA >138% 제외), **NY 연령 요율 금지**(나이 무관 동일 보험료), Medicaid 2026.7 연속보장 종료·2027.1 근로요건 80시간·6개월 재심사 |
| health/massachusetts | 52.3→33.2% | **2027 오픈등록 2026.10.23 시작, 12/23까지 가입·납부 시 1/1 개시**(기존 'Nov 1–Jan 23' 정정), ConnectorCare($0~$235, 500% 파일럿은 연방 400% 절벽 때문에 사실상 미적용), 주 개인의무가입 벌금(1099-HC/Schedule HC) |
| health/washington | 56.5→36.1% | Cascade Care/Select/Savings 구분표(Savings ≤250% FPL, 약 $55/인/월), **premium alignment → Gold가 Silver보다 쌀 수 있음**, 2026 +21%·12개사. 2027 마감일은 법원 판결로 유동적이라 '11/1 시작, 마감은 Healthplanfinder 확인'으로 표기 |
| health/illinois | 58.1→40.7% | **2025.11.1부터 HealthCare.gov 이탈 → Get Covered Illinois 독자 플랫폼**(기존 '연방 플랫폼' 문구 3곳 정정), **Cigna·Molina 2026말 철수**, 2027 제안 +14.1%, 2026 순보험료 평균 $142 |
| health/nevada | 58.9→44.3% | **Battle Born State Plans(공공옵션) 2026 출시**(기존 '입법만 됨/시행되면' 문구 3곳 정정), 재보험, 2026 +22.3%, 2027 9개사 |
| health/indiana | 62.7→40.5% | **CareSource·Cigna 철수, AmeriHealth Caritas 진입**, 2027 제안 +19.3%, **2026 과세연도부터 초과 APTC 상환 한도 폐지**, HIP·연방 근로요건(2026.12.31)·6개월 재심사(2027.1.1) |
| life/texas | 53.6→29.1% | 부부공동재산과 수익자 지정(fraud on the community, 이혼 시 전 배우자 지정 무효), Ins. Code 1108 채권자 보호, 보증기금 $300k/$100k, term vs whole 비용 비교 |
| life/pennsylvania | 52.2→34.3% | 상속세율표, **생명보험 전액 비과세** → $500k 기준 자녀 $22,500 / 기타 $75,000 차이, 3개월 내 납부 5% 할인, 퇴직계좌 59½ 규칙 |

- health 페이지 중복이 30~44%로 WC/business(20%대)보다 높다 — 템플릿 본문(평균보험료·도시표·CHIP 문단)이 그대로 남아 있어서. 다음에 health를 더 할 때는 템플릿 문단 자체를 주별 내용으로 교체하는 게 효율적.
- 검증: 459파일, ld+json 0, div/table 0, 깨진 링크 0, sitemap 458, FAQ 1:1, 390/1280 넘침 0.
- **누적 심화: WC 13 + business 6 + health 7 + life 3 = 29페이지.**

## 다음
- 10/12 정기: pilots 클릭, new-mexico/hawaii, FL·GA·TX·KY business 판정.
- health 나머지 Bing 노출 페이지: tennessee(12), ohio(11), florida, georgia, california, michigan. 11/1 전에 할수록 좋다.
- **ACA 관련 수치는 반드시 2026 규칙**(9.96%, 400% 절벽, 상환 한도 폐지) **+ 2027 주별 오픈등록 날짜는 각 거래소에서 확인**(WA처럼 출처끼리 다른 경우 있음).

# MyInsuranceCalc.com 인수인계 (2026-10-05 업데이트, 21회차 — 주간 정기작업)

## 🔗 화면 확인 필요 (10/5)
- [ ] https://myinsurancecalc.com/blog/life-insurance-for-pilots.html — 상단에 '사설 조종사 요약' 박스 신규 + 제목/설명 교체.
- [ ] https://myinsurancecalc.com/states/health-insurance/texas.html — FAQ 섹션이 이 페이지에 처음 생김 + 4열 보조금 표.
- (NY life / MA WC는 기존 표 구조와 동일, 390px 넘침 0)

## 📊 데이터 (10/5)
- **최대 발견 — Bing `life insurance private pilot` 1,190노출 + 변형 2개 275 = 1,465노출 / 0클릭, 순위 ~4.** Bing이 이 검색에 `blog/life-insurance-for-pilots.html`(허브, 1,501노출 2클릭)을 띄우는데, 설명문이 "FAR 121 airline underwriting, ATP…"로 시작해 사설 조종사 검색자와 어긋나 있었다. 전용 페이지 `life-insurance-for-private-pilots`는 Bing에 안 보이고 Google 미색인(1970-01-01). 순위 4에서 정상 CTR(5%+)이면 월 70클릭 이상 — 사이트 최대 단일 기회이자 생명보험(고단가) 트래픽.
- 심화 페이지 Bing: NJ 203/5, **emr-calculator 188/9**(86→188), TX 92/4, ND 61/2, ME 56/5, IN 29/3, MD 20/4, table-rating 79/5.
- new-mexico 96/0, hawaii 19/0 — **9/29 심화 후 6일. Bing 리포트가 기간 누적이라 아직 판정 불가(montana·arizona·tennessee 수치가 지난주와 동일 = 갱신 지연분 섞임).** 10/12에 재판정.
- health/life 주별 페이지가 Bing에서 올라오기 시작: health-texas 75/3, life-new-york 72/1(`life insurance policies in new york` 47노출).
- GA4(9/7~10/4): 활성 235, bing 79세션 / yahoo 22 / copilot 20 / ddg 15 / google organic 1.
- Google: 변화 없음(3개월 클릭 0, 미색인 19 평탄). Coverage zip 2개는 동일 내용.

## ✅ 작업 (10/5)
1. **🚨 사이트 전체 사실 오류 정정 — ACA 보조금.** health 주별 50페이지 전부에 "For 2026, the enhanced subsidies … have been extended"라고 써 있었다. **실제로는 2025년 말 만료**(하원 3년 연장안 2026.1.8 통과, 상원 계류). 50페이지 문장 교체: 만료, 400% FPL 절벽 부활, 2026 기준 소득의 최대 9.96%, 2027도 같은 규칙. `tools/health-insurance-self-employed.html`도 본문 정정 + **계산 로직 수정**(8.5% 상한 → IRS Rev. Proc. 2025-25 구간표 2.10~9.96%, FPL을 2025 지침 $15,650/+$5,500으로). 11월 1일 오픈 등록 직전이라 시의성·신뢰도 둘 다 걸린 문제였다.
2. **pilots 허브 CTR 수정**: title → "Life Insurance for Private Pilots & All Pilots: Rates & Flat Extras", description → "Private pilot? You can almost always get life insurance — usually with a flat extra or an aviation exclusion…", H1 → "Private, Commercial & Airline". 상단에 사설 조종사 요약 박스(승인 여부·시간/IFR·대략 비용·항공 제외특약 경고) + 전용 페이지 링크. **다음 주 판정 기준: 이 3개 검색어 클릭 발생 여부.** 0이면 Bing이 snippet을 아직 안 갱신했거나 title 문제 — 2주 보고 판단.
3. **health-insurance/texas** 55.5%→29.1%: 2026 순보험료 예시표(소득·나이별, IRS 구간표로 계산), 400% 절벽($62,600/$128,600)과 MAGI 낮추는 방법, 텍사스 커버리지 갭, **2027 오픈등록 2026.11.1~2027.1.15(12/15까지 가입해야 1/1 개시, CMS 확인)**. FAQ 5 신규.
4. **life-insurance/new-york** 45.5%→20.8%: 뉴욕 전용 자회사 상품(예: Banner→William Penn of NY), Reg 187 최선이익, Reg 194 수수료 공개, **Reg 60 교체 60일**(기존 헤더 '30일'은 오류라 정정), 보증기금 $50만, **주 상속세 2026 $7.35M·절벽 $7,717,500**(기존 $6.58M은 구버전이라 정정) + ILIT 표. FAQ 5 신규.
5. **workers-comp/massachusetts** 51.1%→23.5%: WCRIBMA(NCCI 아님), 위원장 −14.6% vs 요율국 −7.6%, **2026.7.13 SJC 환송 판결**, 경험요율($11,000/2년 또는 연 $5,500) vs Merit Rating($500 이상) — Bing `ma work comp mod`·`multiplier` 직답, Form 153(25% 임원), 작업중지 $100/일·이의 시 $250/일, Form 101. FAQ 4→10.
- 도구: `deepen.py`에 FAQ 섹션 없는 페이지용 생성 분기 추가(health/life 주별 페이지는 FAQ가 없다).
- 검증: 459파일, ld+json 0, div/table 0, 깨진 링크 0, sitemap 458, FAQ 1:1(TX5/NY5/MA10), 390/1280 넘침 0, 계산기 3케이스 수치 확인($287·$97·400% 초과 $0).
- **누적 심화: WC 13 + business 6 + health 1 + life 1 = 21페이지.**

## 🎯 다음 (10/5)
- **P0. pilots 3개 검색어 클릭 확인.** 
- **P1. 심화 판정**: new-mexico/hawaii(9/29), FL·GA·TX·KY business(10/1) — 10/12 데이터로.
- **P2. health 주별 페이지 — 11/1 오픈등록 시즌 대비.** Bing에서 노출 붙는 순: new-york(19), indiana(16), illinois(14), washington·massachusetts·tennessee(12), ohio·nevada(11). 차별화 축: 주 거래소 vs HealthCare.gov, Medicaid 확장 여부, 주 자체 보조금(NJ·NM·CA·MA·WA·CO·MD 등), 개인 의무가입 주(MA·NJ·CA·RI·DC) 벌금. **ACA 수치는 반드시 2026 규칙(9.96%, 400% 절벽)으로.**
- **P3. life 주별**: `life insurance "pennsylvania"`, `life insurance "maryland"`, `minnesota life insurance plan` 등 쿼리 존재. pennsylvania(16노출), texas(16/2).
- **P4. WC/business 계속**: idaho(`fees` ×2, `employer rate` 1클릭), wyoming(`rate` ×2), washington(`rates`), business kansas/connecticut/north-carolina.
- AdSense 결과 대기(10/1 보강 반영됨).

**❌ 하지 말 것**: how-to-lower-car-insurance CTR 재시도 / states noindex·대량삭제 / 신규 대량 발행 / Google 지표로 판정 / 클래스코드 격자·신체부위 보상액(Bing `body part values … delaware` 쿼리 있어도 금지 유지) / GL 계산기 / Ezoic / IndexNow 재론 / 제휴 재론.

# MyInsuranceCalc.com 인수인계 (2026-10-01 추가 — AdSense 승인 대비 작업, 20회차 보충)

**배경**: 사용자가 AdSense 신청 중. 승인 준비 상태 점검 + 보강 요청.

## 점검 결과 (이미 충족 — 다시 확인할 필요 없음)
- ads.txt 라이브 정상: `google.com, pub-5592663499707350, DIRECT, f08c47fec0942fa0`
- AdSense 스크립트 458/458 페이지 `<head>`에 있음, pub ID 단일. robots.txt 전체 허용.
- privacy.html: AdSense·제3자 쿠키·Ads Settings·aboutads·partner-sites 링크 모두 있음. About/Contact/Privacy는 nav.js 푸터로 전 페이지 연결.
- **남은 승인 리스크 = 콘텐츠(템플릿 중복)**. noindex/삭제는 금지 목록이므로 심화로만 해결.
- EEA/UK 동의 메시지(CMP)는 코드가 아니라 AdSense 콘솔 '개인정보 보호 및 메시지'에서 켜야 함 — 승인 후 사용자에게 안내.

## 작업 (10/1)
1. **contact.html** 28→약 330단어: 문의 범위, 비면허 고지, 정정 처리 절차, 유료 게재 없음.
2. **about.html**: 'State-by-State Guides'(1차 출처 기반 재작성 방침, NCCI/NYCIRB/CRIB 등) + 'How Figures Are Kept Current' 섹션 추가.
3. **states/index.html** 145단어 허브 → 주별 규정 차이 설명 섹션 + 심화 페이지 내부링크 8개.
4. **빈 광고 자리 제거**: `.adslot:empty {min-height:0;margin:0}` — 광고 유닛 없는 placeholder(약 930개)가 페이지마다 90px+ 빈칸을 만들고 있었다. 주석만 있으면 :empty로 접힘, 나중에 `<ins>` 넣으면 자동으로 다시 펼쳐짐. index.html의 줄바꿈 들어간 placeholder 2개는 한 줄로 정규화.
5. **business-insurance 심화 4건** (카테고리 내 본문 중복):
   - florida 65.9%→24.9%: 업종별 3단 임계값(건설 1/비건설 4/농업 6·12, 임원·LLC 멤버 포함), 건설 면제(10% 지분·최대 3명·$50·2년) vs 비건설, stop-work·$1,000/일·2배 보험료, OIR −6.9%(2026.1.1, 9년 연속), 면허 GL 하한(61G4-15.003: GC $300k/$50k, 전문업 $100k/$25k), 허리케인 % 공제·Citizens·홍수 제외, PIP.
   - georgia 69.1%→29.7%: 3인 임계값, **Panel of Physicians(6명·정형외과 1·산업클리닉 최대 2, 무효 시 근로자 자유선택)**, 7일 대기·21일 소급, NCCI 제안 −8.8%(2026.3.1 — 조지아는 3월 갱신), 면허 GL(Residential Basic $300k, 나머지 $500k), 없는 의무(TDI·no-fault).
   - texas 62.0%→27.7%: 가입/비가입 비교표, **§406.096 공공건설 계약은 WC 필수**, occupational injury plan ≠ WC, TWIA(1차 해안 14개 카운티+해리스 일부)·우박 % 공제, 자동차 30/60/25. TX WC 페이지와 중복 피하고 링크.
   - kentucky 56.8%→26.2%: 요건 요약표(Google `kentucky minimum general liability` 145노출 대응), 1인부터·파트타임/가족 예외 없음, Form 4 임원 거부, **$100~1,000/직원/일**, **2026 부과금 5.53%**, **오하이오 BWC로는 KY 불충분**, 주 GC 면허 없음·전기/HVAC $500k·시 단위 면허, 자동차 25/50/25+PIP $10k.
- 검증: 459파일, ld+json 0, div/table 0, 깨진 링크 0, sitemap 458, FAQ 스키마↔가시 1:1(FL10/GA10/TX9/KY12), 390/1280px 가로 넘침 0.
- **누적 심화: workers-comp 12 + business-insurance 6 = 18페이지.**

## 다음
- AdSense 결과 대기. 거절 시 사유 확인 → '가치 낮은 콘텐츠'면 심화 계속(우선 business-insurance 나머지: kansas, connecticut, north-carolina, ohio, alabama, maine).
- 승인 시: 콘솔에서 EEA/UK CMP 메시지 켜기, Auto ads 사용(현재 placeholder엔 `<ins>` 없음 — 수동 유닛 넣으면 :empty 해제되어 자동으로 자리 잡힘).

# MyInsuranceCalc.com 인수인계 (2026-09-29 업데이트, 20회차 — 주간 정기작업)

## 🔗 화면 확인 필요 (9/29)
- [ ] https://myinsurancecalc.com/states/workers-comp/hawaii.html — **4열 비교표**(WC/TDI/PHC) 신규 + 2열 표. 모바일에서 표 내부 가로 스크롤 정상인지.
- [ ] https://myinsurancecalc.com/states/business-insurance/new-york.html — **business-insurance 카테고리 첫 심화**. 4열 표(WC/DBL/PFL) + 벌칙표.
- new-mexico(표 1개) / new-jersey business(표 1개)는 기존 표와 같은 구조. 로컬 390px 렌더 확인에서 페이지 가로 넘침 0 — 확인 불필요.

## 📊 데이터 (9/29)
- **Bing 심화 페이지 전부 클릭 발생**: NJ 171노출/5클릭, TX 75/3, ND 50/2, ME 49/5, MT 42/2, AZ 41/4, TN 35/2, IN 23/3, **MD 17/4(CTR 23.5%)**. emr-calculator 27→86노출 5클릭, table-rating-calculator 50/4.
- **미심화 WC 노출 1위 new-mexico 93노출 0클릭** (9/15 53 → 9/22 → 93). 이번에 심화 → 다음 주 클릭 발생 여부로 'CTR 문제 vs 콘텐츠 문제' 판정.
- `how-to-lower-car-insurance` 743노출 **1클릭**(첫 클릭). 재시도 금지는 유지 — 우연 1건.
- **Business-insurance Bing**: 페이지당 노출 1~7이지만 **순위 1~5, CTR 25~300%**. 쿼리 패턴이 `cost range / cost factors / average rate / requirements / laws`로 명확. → 노출을 늘릴 내용이 없던 것이지 순위 문제가 아니다.
- **GA4(9/1~9/28)**: 활성 241(↑), bing 71 / yahoo 22 / copilot 21 / ddg 14 / google organic 1.
- **Google**: 3개월 클릭 0, 일 노출 0~4. 미색인 19건 8/29부터 평탄, 전부 `1970-01-01`(신규 12 + states 6 + tool 1). **알고리즘 강등 확정 기조 유지.** 참고만: `maine business insurance` 게재순위 25.5가 사이트 전체 최고 — business-insurance/maine은 Google 쪽 유일한 근접 후보.

## ✅ 이번 세션(9/29) 작업 — WC 2 + business 2 (9/22 권장 비율대로)
| 페이지 | 본문 단어(main) | 카테고리 내 본문 중복 |
|---|---|---|
| workers-comp/**new-mexico** | 1,010 → ~3,970 | 54.5% → **13.6%** |
| workers-comp/**hawaii** | ~1,030 → ~2,560 | 51.9% → **19.8%** |
| business-insurance/**new-york** | ~970 → ~2,620 | 66.6% → **22.8%** |
| business-insurance/**new-jersey** | ~960 → ~2,125 | 69.0% → **28.4%** |

1. **new-mexico** — 3인 임계값(건설은 1인, 농업은 2016 판결로 포함, 유급 가족 포함) / **WCA 분기 부담금 $4.80/인(고용주 $2.55·근로자 $2.25), RPD-41108로 세무국에 별도 신고 — 보험료와 별개** / 고용주가 첫 60일 의사 선택 / 8일차 지급·72시간 보고 / **PPD 공식 = (수정점수×RPC)+장해율 → 12%가 30%로** / **원임금 이상 복직 시 장해율만 적용(12% vs 30%) — Bing `nm workers comp salary continuation plan` 직답** / §52-1-10 안전장치 ±10% 양방향 / **연 보험료 $15,000 이상 시 연례 안전점검 의무(최대 $5,000)** / 무보험 일 $1,000·영업금지·징벌적 손해·UEF 15~50% 가산 / NCCI loss cost+LCM(−10.7% 2023, −11.7% 2025) / New Mexico Mutual(1991 입법 설립, 1/3 점유, 주기금 아님) / 클래스 요율표 / 갱신 시 물어볼 것(`things to ask for` 직답). FAQ 4→16.
2. **hawaii** — **"Hawaii workers comp division" = DLIR의 DCD가 WC·TDI·PHC 세 가지를 모두 관장**(Bing 쿼리 직답). 4열 비교표(2026: WC 최대 $1,240/주, TDI $871/주·근로자 0.5% 최대 $7.50/주, PHC 주20시간×4주·근로자 1.5% 상한). 면제 대상(가사 $225/분기 미만 등) / **보상 추정(presumption) — 고용주가 반증 책임** / 근로자가 의사 선택(NM과 반대) / WC-1 7영업일 / 무보험 **max($500, 직원당 일 $100)** / HEMIC(1996, 25%+, 주기금 아님). FAQ 4→13.
3. **business-insurance/new-york** (카테고리 첫 심화) — **WC+DBL+PFL 3종 의무표**(2026 PFL 0.432%·연 최대 $411.91·주 최대 $1,228.53, DBL $170/주·$0.60/주) / **NYCIRB(NCCI 아님) loss cost −13.2%(2025.10.1) → −21.9%(2026.10.1, DFS 승인) — 이틀 뒤 발효라 시의성 최고** / NYSIF 최후보장·최대 / **Labor Law §240(Scaffold Law) — Chubb: BI 청구 빈도 전국 대비 12배, $25만+ 30배 / 하도급 보험의 Labor Law 제외 조항은 COI에 안 보인다** → 신규 블로그 2개(certificate-of-insurance-explained, hiring-subcontractors-insurance-verification)로 내부링크 / 비용 요인 목록(`cost factors` 직답) / 벌칙표(10일당 $2,000, 5인 이하 경범·초과 E급 중범·재범 D급) / CE-200은 정부 인허가 전용·건별. FAQ 4→11.
4. **business-insurance/new-jersey** — WC+TDI+FLI 비교표(2026 근로자 TDI 0.19%·FLI 0.23%, 고용주 TDI 0.10~0.75%, 최대 $1,119) / **CRIB 관리요율이라 쇼핑 효과가 제한적** — 기존 템플릿 문구 "shop annually ... rates vary significantly"가 NJ WC 페이지 내용과 모순이라 **정정** / **주택개량업자(HIC)는 CGL $50만/사고 법정 의무, $500 초과 계약마다 COI+대리점 전화번호 첨부, 등록비 $110, 매년 3/31 전 갱신** / NY와 달리 Scaffold Law 없음 → NJ 건설업 GL이 싼 이유, NY 작업 시 고지 필요(NY business로 상호링크) / NJ WC 페이지로 링크. FAQ 4→9.

**검증**: 459파일 / ld+json 파싱 실패 0 / div·table 밸런스 0 / 깨진 내부링크 0(tools/workers-comp.html의 JS 템플릿 `${stateSlug}`는 기존 오탐) / sitemap 458 유효 / 수정 4페이지 FAQ 스키마↔가시 h3 **텍스트·순서 1:1 일치** / 390px·1280px 페이지 가로 넘침 0.
**도구**: `/home/claude/deepen.py`(세션 샌드박스, 레포 아님) — `deepen(path, 앵커h2텍스트, html, faqs)`, `table(headers, rows)`(table-scroll 래퍼 포함). 앵커 h2 텍스트만 바꾸면 business-insurance에도 그대로 쓴다(`How to Lower Your Business Insurance Costs in {State}`). FAQ h3 스타일은 페이지에서 자동 감지. 다음 세션에서 재작성 필요(컨테이너 초기화).

---

## 🎯 다음 작업 우선순위 (9/29)

**P1. 판정: new-mexico.** 다음 주 Bing에서 클릭이 나오면 '미심화=콘텐츠 문제' 확정 → 노출 있는 미심화 페이지는 전부 같은 처방. 여전히 0클릭이면 title/description(CTR) 쪽 문제로 보고 NM만 스니펫 조정.

**P2. business-insurance 심화 계속 — 이번 주 NY/NJ 결과 보고 확대.** 다음 후보(Bing 클릭+쿼리 존재): **florida**(3/2, `florida small business insurance cost calculator`, Google 미색인 목록에도 있음), **georgia**(1/3, `requirements`·`cost calculator`), **texas**(5/0 — WC 페이지의 opt-out 내용과 연결), kansas(4/1), kentucky(4/0, `kentucky small business insurance requirements workers compensation general liability` 4노출), connecticut(2/1). Google 쪽 참고: maine(순위 25.5).
- 차별화 축: 각 주의 **법정 의무 보험 스택**(예: 주별 TDI 유무, 면허·등록에 딸린 GL 의무, 무과실 자동차) + 주 고유 법(NY Labor Law 같은 것) + 요율 결정 구조(관리요율 vs loss cost).

**P3. workers-comp 심화 계속**: massachusetts(9/0, `mass workers comp rates`·`ma work comp mod`·`multiplier` — MA는 독자 요율국 WCRIBMA), idaho(11/1, `fees`·`employer rate`), nevada(10/0, `cheatsheet`·`funding`), mississippi(7/1, `minimum payroll`), wisconsin(7/0, 독자 요율국 WCRB), wyoming(7/0 — 독점기금, ND 템플릿).

**P4. 수익화** — 제휴 제외 확정. AdSense는 states 상위 카테고리 본문 중복 20%대 도달 후(현재 심화 14개 주 평균 약 20%, 미심화 50~69%).

**❌ 하지 말 것**: how-to-lower-car-insurance CTR 재시도(1클릭은 우연) / states noindex·대량삭제 / 신규 대량 발행 / Google 지표로 판정 / 클래스코드 격자·신체부위 보상액 / GL 계산기 / Ezoic / IndexNow 재론 / 제휴 재론.

# MyInsuranceCalc.com 인수인계 (2026-09-22 업데이트, 19회차 — 주간 정기작업)

## 🔗 화면 확인 필요 (9/22)
- [ ] https://myinsurancecalc.com/states/workers-comp/tennessee.html — 요율표 신규(3행). h3 다수.
- 나머지 2건(maryland / indiana)은 표 없이 문단·목록만 추가. 확인 불필요.

## ✅ 심화 전략 3주 연속 검증 — 심화한 페이지는 전부 오른다

| 페이지 | 보강 | 9/15 → 9/22 (Bing) |
|---|---|---|
| new-jersey | 8/31 | 116 → **157노출**, 5클릭, 순위 5.42 |
| maine | 9/15 | 35 → **49노출**, 4 → **5클릭** |
| arizona | 9/15 | 15 → **32노출** (1주 만에 2배), 3클릭, 순위 4.09 |
| texas | 9/8 | 5 → **21노출**, 2 → **3클릭** |
| north-dakota | 9/8 | 15 → **28노출**, 2클릭 |
| montana | 8/31 | 15 → **32노출**, 1클릭 |

**6개 전부 성장, 예외 없음.** 신규 12페이지는 5주째 Google 미크롤(`1970-01-01`), 미색인 19건 8/29부터 평탄. **심화 우선 기조 유지.**

## 📊 채널 현황
- **Google**: 주간 노출 19 → **4**. 3개월 클릭 12. 스팸 업데이트 피격 5주째, 반등 없음.
- **Bing**: 노출 1,677 → **2,004**, 클릭 92 → **110** (5주 연속 성장, 8/24 대비 +189%).
  - 카테고리 클릭: **workers-comp 35** / business-insurance 19 / tools 15 / health 10 / home 9 / blog 8.
  - **B2B(workers-comp+business) = 54클릭 / 110의 49%.**
- **GA4 세션**: bing 62 + yahoo 22 + ddg 13 = **97** / copilot 16 / google organic 미미.

## ✅ 이번 세션(9/22) 작업 — workers-comp 심화 3건 (주 3건으로 상향)
미심화 workers-comp 중 Bing 클릭 상위 3개, 각 주 Bing 쿼리에 직답하는 내용으로 작성.
1. **tennessee** (1,013→1,679단어) — **임계값이 둘**: 일반 5인 이상 vs 건설업 1인부터(§50-6-901). 파트타임·계절·가족 카운트, 면제한 임원도 카운트. 건설 면제 레지스트리는 소유자만 면제(직원 1명이어도 가입). 요율표(평균 ~$0.98 / 사무 ~$0.15 / 건설 $7.50~14) — `clerical worker rate tennessee` 쿼리 직답.
2. **maryland** (983→1,581단어) — Chesapeake Employers(구 IWIF)의 이중역할 + **자체 분류코드가 NCCI와 다를 수 있음**. 위반당 $25,000 + 2회차 $25,000, 법인 임원 개인책임. 보고 10일/지급·이의 30일, 미준수 시 20~40% 가산.
3. **indiana** (995→1,586단어) — **NCCI가 아니라 독자 요율국(ICRB)**. 독립계약자 면제증은 국세청 WCE-1 경유 $20, 세금 체납 없어야 발급, Board 날인 전 무효, 매년 갱신. 위반당 $10,000 + 직원당 일 $50, 20일 시정기간.

**효과**: 타 주 대비 본문 중복 46.7% → TN 24.1% / MD 25.9% / IN 26.1%. **누적 10개 주**(NJ·MT·CA·TX·ND·ME·AZ·TN·MD·IN).

**작업 도구**: `/home/claude/deepen.py` 형태의 헬퍼(앵커=`Workers Comp Benefits in {State}` h2 앞 삽입, FAQ 유무 자동 판별, 스키마 병합)를 이번에 만들었다. 다음 세션에서 같은 구조로 재작성하면 주당 3~4개도 가능하다.

---

## 🎯 다음 작업 우선순위 (9/22)

**P0. GSC 수동 조치 탭 — 6주째 미확인.** 9/15에 예고한 대로 **이번 세션부터 알고리즘 강등으로 확정 간주**한다. Google은 더 이상 작업 판단에 쓰지 않는다. 혹시 수동 조치가 떠 있는 게 확인되면 그때 다시 연다.

**P1. workers-comp 심화 계속 — 주 3건.** 다음 순번(Bing): **new-mexico(노출 53, 클릭 0 — 9/15에 이월, 이번엔 IN/MD/TN 클릭이 더 확실해서 밀렸다)**, idaho(8/1), mississippi(7/1, Google 미색인 목록에도 있음), alabama(5/1), arkansas(5/1), hawaii(13/0), massachusetts(9/0).
- **독점기금 묶음 Ohio·Washington·Wyoming**은 ND 템플릿(stop-gap)이 그대로 적용된다. wyoming 7노출.

**P2. business-insurance 심화 착수 시점이 됐다.** Bing 클릭 19개로 2위 채널, 본문 중복 62%로 최악 카테고리. 클릭 상위: new-jersey(4노출 3클릭), georgia(1/3), florida(3/2 — Google 미색인 목록 포함), alabama(1/2). **workers-comp 10개 주 달성했으니 다음 세션은 workers-comp 2 + business 1~2 비율을 권장.**

**P3. 수익화 — 제휴는 불가로 확정(9/22 사용자 확인). 목록에서 제외. 다시 꺼내지 말 것.**
**AdSense 재신청은 보류(9/22 판단).** 근거: (1) 사이트가 8/18 스팸 업데이트(scaled content abuse)에 걸린 상태이고, AdSense 거절 사유 '가치가 낮은 콘텐츠'가 같은 신호를 본다 — states 350페이지 본문 중복 42~62%가 그대로면 거절 가능성이 높다. (2) 승인돼도 현재 트래픽(월 활성 ~200, 비US 비중 큼)으로는 월 수 달러 수준. 거절 자체가 사이트에 불이익을 주진 않지만 얻는 정보도 없다.
**재신청 조건(제안)**: 트래픽 상위 카테고리(workers-comp·business-insurance)의 Bing 유입 페이지 대부분이 심화 완료되어 본문 중복이 20%대로 내려온 뒤. 신청 전 About/Contact/Privacy 페이지 존재 확인(이미 있음)과 ads.txt 확인(이미 있음). 페이지에 AdSense 스크립트·adslot 자리는 이미 들어가 있어 승인 시 추가 작업 거의 없음.

**❌ 하지 말 것**: how-to-lower-car-insurance CTR 재시도 / states noindex·대량삭제 / 신규 대량 발행(5주 회수 0) / Google 지표로 판정 / 클래스코드 격자·신체부위 보상액 / GL 계산기 / Ezoic / IndexNow 재론.

# MyInsuranceCalc.com 인수인계 (2026-09-15 업데이트, 18회차 — 주간 정기작업)

## 🔗 화면 확인 필요 (9/15)
- [ ] https://myinsurancecalc.com/states/workers-comp/arizona.html — **표 3개 신규 + FAQ 섹션이 이 페이지에 처음 생겼다**. 이번 주 최대 리스크.
- [ ] https://myinsurancecalc.com/states/workers-comp/maine.html — h3 소제목 다수 신규(표는 없음).

---

## ✅ 9/8 '심화 전환' 판단이 2주 연속 데이터로 확인됐다

### 심화한 페이지는 계속 오른다
| 페이지 | 보강 시점 | 이후 Bing 추이 |
|---|---|---|
| states/workers-comp/**new-jersey** | 8/31 | 노출 44 → 75 → **116** / 클릭 3 → 4 → **5** / 순위 6.27 → **5.52** |
| states/workers-comp/**north-dakota** | 9/8 | 11노출 1클릭 → **15노출 2클릭** (1주 만에 클릭 2배) |
| states/workers-comp/montana | 8/31 | 15노출 1클릭 유지, 순위 4.20 |
| states/workers-comp/texas | 9/8 | 5노출 2클릭 유지 (1주차) |

**New Jersey는 2주 만에 노출 +164%.** 단일 페이지 보강이 이만큼 움직인 사례는 프로젝트 전체에서 이게 처음이다.

### 신규 발행은 4주째 회수 0
8/19 이후 발행 12페이지:
- **Google**: 미색인 19건 중 **12건이 신규분**, 최종 크롤링 전부 `1970-01-01` — **4주째 한 번도 크롤되지 않았다.** 미색인 건수는 8/29부터 19에서 완전 평탄.
- **Bing**: 노출이 잡힌 건 `ev-battery-total-loss`(7노출) / `life-insurance-for-dangerous-hobbies`(5노출) **2개뿐, 둘 다 클릭 0.**

→ **심화 우선 기조를 유지한다.** 신규를 금지하는 게 아니라, 같은 시간에 회수가 나오는 쪽이 2주 연속 명확했다는 뜻이다.

## 📉 Google (변화 없음)
주간 노출 421 → 18 → 11 → **17**. 3개월 클릭 12. 8/18 스팸 업데이트 피격 후 4주째 바닥이고 반등 신호 없다. 미색인 19건도 평탄.

## 🟢 Bing (4주 연속 성장)
| | 8/24 | 8/31 | 9/8 | 9/15 |
|---|---|---|---|---|
| 노출 | 970 | 1,178 | 1,399 | **1,677** |
| 클릭 | 38 | 56 | 69 | **92** |

- how-to-lower-car-insurance 제외 시 노출 938 / 클릭 91 / **평균순위 5.30**.
- 카테고리별 클릭: **workers-comp 28** / business-insurance 15 / tools 13 / health 8 / home 8 / blog 7 / car 6 / life 4 / renters 3.
- **B2B(workers-comp + business-insurance) = 43클릭 / 전체 92의 47%.** 4주 연속 절반 수준 유지.
- ⚠️ `how-to-lower-car-insurance`는 여전히 **739노출 0클릭**. 8/24 CTR 작업 후 3주간 변화 없음. **재시도 금지 유지.**
- ⚠️ `states/workers-comp/new-mexico`가 **53노출 0클릭**(순위 6.1) — 노출 2위인데 클릭 0. 심화 후보로는 나쁘지 않으나 CTR 문제일 수도 있으니 다음에 심화 대상으로 넣고 결과를 보면 판별된다.

## 📊 GA4 (8/18~9/14)
활성 사용자 220 → **?**(이번 export 기준 확인), bing 45+ / yahoo / ddg 계열이 google organic 6을 계속 압도. 구조는 전주와 동일하므로 별도 조치 없음.

## ✅ 이번 세션(9/15) 작업 — states 심화 2건

**선정 기준을 한 단계 정교화했다**: Bing 클릭 상위 × **Bing 쿼리가 실제로 묻는 내용이 있는 주**. 지난주까지는 '제도가 특이한 주'였는데, 이번엔 검색자가 쓸 내용을 지정해준 주를 골랐다.
- **maine**: Bing에서 4개 쿼리가 각각 클릭됨 — `maine wcc comp rate`, `maine workers compensation surcharge`, `maine workers compensation law that determines payroll on a policy will be separated for each class or the governing class will be charged`, `when hiring an employee... fair rates if annual salary is ~$22k`
- **arizona**: 2건 — `what workers comp % of salary should business pay in arizona 2026`, `workers compensation arizona rates`

1. **`states/workers-comp/maine.html`** (977→2,279단어, Bing 35노출 4클릭)
   - **NJ와 정반대 구조**: NCCI가 loss cost만 내고 캐리어가 LCM을 따로 올리므로 **메인에서는 쇼핑이 실제로 요율을 움직인다**(NJ는 승인요율 고정). 단 상위 10개 그룹이 90% 이상 점유라 선택지가 무한하지 않다는 한계도 같이 적었다.
   - MEMIC = 1993년 주의회 설립, 자율시장 경쟁자이자 **동시에 assigned risk 제공자**. 배당 존재.
   - **핵심(Bing 쿼리 직답)**: governing class vs 개별요율. 건설업은 공종별 개별요율이 가능하지만 **클래스별 급여 기록이 있어야 한다** — 없으면 최고요율 클래스로 몰린다. 사무직 $0.10~0.40 vs 루핑 $5~20+니까 배수 차이다. standard exception(사무·외판·운전)은 업체가 아니라 '개인'을 분류하므로 루핑회사 경리는 사무직 요율을 주장할 수 있다.
   - 요율에 안 들어가는 항목(expense constant·테러·대재해·2차손해기금 부과금) — `surcharge` 쿼리 직답. FAQ 4→9.
2. **`states/workers-comp/arizona.html`** (857→2,171단어, Bing 15노출 3클릭)
   - **사실 정정: 애리조나에는 이제 주기금이 없다.** CopperPoint는 SCF Arizona였고 2013년 민영화됐는데 다수 자료가 아직 '주기금'으로 서술 중이다. 완전경쟁시장이라 선접촉 의무도 최후보장도 없다.
   - 2024년까지 **10년 연속 요율 인하**(2024.1.1 −10.3%). 요율표(사무 $0.50~1.80 / GC $3.25~7.80 / 건설 $4~15+ / 루핑 $16~38) — Bing 쿼리 직답.
   - **미가입은 Class 6 중범죄**(벌금 최대 $10,000 + 징역 1년, ICA 영업중지 가처분). 대부분 주가 민사 과태료인데 애리조나는 형사다.
   - 소유자 포함 기본값이 **엔티티별로 반대 방향**: 개인사업자·파트너는 자동 제외(§23-961(G)), 법인임원·LLC 멤버는 **자동 포함**이라 서면 거부 미제출이면 보험료가 발생한다. 50% 미만 비임원 주주는 직원 취급이라 제외 불가. 급여 상하한(개인사업자 최소 $31,200 / 임원 최소 $65,000·최대 $260,000).
   - OCIP·공공공사는 소유자 포함을 요구하므로 제외 전 계약문구 확인 경고. **FAQ 6개 + FAQPage 스키마 신규**(원래 FAQ 없던 페이지).

**효과**: 타 주 대비 본문 중복 미수정 **44.4% → ME 20.3% / AZ 19.5%**. 누적 **7개 주**(NJ·MT·CA·TX·ND·ME·AZ) 차별화 완료.

**검증**: 459파일 / ld+json 파싱 실패 0, div·table 밸런스 0, 깨진 내부링크 0, sitemap 458 유효, 문서 순서(FAQ→Related Tools→xstate-links) 사이트 관행 일치.

---

## 🎯 다음 작업 우선순위 (9/15)

**P0. 5주째 미확인 — GSC "수동 조치"·"보안 문제" 탭.** 8/31부터 매주 요청하고 있다. 알고리즘 강등이면 경고가 없지만 수동 조치면 재심사 경로가 생겨 대응이 완전히 달라진다. **이거 하나만 확인해주면 Google 쪽 전략 판단이 끝난다.** 계속 미확인이면 다음 세션부터는 알고리즘 강등으로 확정 간주하고 Google은 논의에서 빼겠다.

**P1. states 심화 계속 — 주당 2~3개.** 유일하게 회수가 확인된 작업이고 2주 연속 입증됐다.
- **다음 순번**: maryland(8노출 3클릭), tennessee(13/2), **new-mexico(53노출 0클릭 — 노출 2위인데 클릭 0, 심화하면 CTR 문제인지 콘텐츠 문제인지 판별된다)**, mississippi(7/1), indiana(7/1), hawaii(13/0), massachusetts(9/0).
- **효율 묶음**: 독점기금 나머지 3주(**Ohio·Washington·Wyoming**). ND에서 쓴 stop-gap(주기금에 employer's liability 없음) 논리가 그대로 적용되고 각 주 고유 요소만 조사하면 된다. ND가 템플릿 역할.
- 선정 기준 업그레이드: **Bing 쿼리가 그 주에 대해 실제로 묻는 게 있는지** 먼저 확인하면 쓸 내용이 정해진다. 이번 maine이 그 방식이었고 가장 쉬웠다.

**P2. business-insurance 카테고리 심화.** Bing 클릭 15개로 2위 채널이고 본문 중복 62%로 최악이다. workers-comp가 7개 주 끝나면 여기로.

**P3. 제휴(Hiscox/CJ) — 5주째 이월.** Bing 클릭 92개, B2B 43개(47%). 트래픽은 4주 연속 늘고 있는데 수익화 장치가 여전히 0이다. **지금 가장 아까운 항목이고, 다음 세션엔 결정하든 목록에서 빼든 해야 한다.**

**❌ 하지 말 것**:
- **how-to-lower-car-insurance CTR 재시도** — 3주간 0클릭 고정. 두 번 실패.
- **states noindex / 대량 삭제** — Bing 클릭 92개 중 72개가 states다.
- **신규 페이지 대량 발행** — 4주간 12개 발행해 회수 0 실측.
- **Google 지표로 단기 성패 판정** — 판정 기준은 Bing.
- workers comp 클래스코드 격자, 신체부위별 보상액(법률 리스크), GL 계산기 신규, Ezoic, IndexNow 재론.

## 💰 수익화 (9/15)
Google 클릭 0 / Bing 클릭 92. Bing 단일 채널이 4주 연속 성장(38→56→69→92, 누적 +142%). B2B 비중 47% 고정. **트래픽 측면은 해결되고 있고 병목은 이제 수익화 장치의 부재다.** P3을 계속 미루면 성장분이 그대로 새는 구조다.

# MyInsuranceCalc.com 인수인계 (2026-09-08 업데이트, 17회차 — 주간 정기작업)

## 🔗 화면 확인 필요 (9/8)
- [ ] https://myinsurancecalc.com/states/workers-comp/texas.html — **FAQ 섹션이 이 페이지에 처음 생겼다**(기존엔 없었음). 위치가 Related Tools 앞으로 들어갔는지, h3 스타일이 다른 주 페이지와 같은지 확인.
- [ ] https://myinsurancecalc.com/states/workers-comp/north-dakota.html — h3 소제목 다수 신규. 스타일 확인.

---

## 🔴 이번 주 핵심: 신규 페이지는 지금 회수가 0이다 (데이터로 확정)

8/19 이후 3주간 발행한 **12페이지**(위험취미 4 + EV 1 + B2B 4 + 무직원계약자 3)의 성적:

| | 결과 |
|---|---|
| **Google** | 12개 중 **11개가 '발견됨-현재 색인 생성되지 않음'**. 최종 크롤링 날짜가 전부 `1970-01-01` = **한 번도 크롤된 적 없음** |
| **Bing** | 12개 중 노출이 잡힌 건 `ev-battery-total-loss` **1개뿐**(5노출 0클릭) |

반면 **8/31에 '보강'한 기존 2페이지**는 즉시 반응했다:

| 페이지 | 8/31 이전 | 9/8 | 변화 |
|---|---|---|---|
| states/workers-comp/new-jersey | Bing 44노출 3클릭 @6.27 | **75노출 4클릭 @5.80** | **노출 +70%, 순위 개선** |
| states/workers-comp/montana | 15노출 1클릭 | 15노출 1클릭 @4.20 | 순위 개선 |

**결론: 신규 발행 12개 = 사실상 0. 기존 심화 2개 = +70%.**

미색인 건수도 **11 → 19로 증가**했고, 증가분이 전부 신규 발행분이다. 즉 Google은 이 도메인의 신규 URL을 발견은 하되 크롤 순위에서 계속 밀어내고 있다.

**→ 이번 주 자원을 전부 심화에 배분한 근거다.** 확장 전략 자체는 유지하되, **확장의 축을 '개수'에서 '깊이'로 옮긴다.** 다음 세션도 이 기조를 유지할 것. 신규를 만들지 말라는 뜻이 아니라, 같은 시간을 쓸 때 회수가 나오는 쪽이 명확해졌다는 뜻이다.

## 📉 Google 현황 (회복 없음, 계속 악화)
주간 노출: 3,114(8/10~16) → 421 → 18 → **9**(8/31~9/6). 3개월 클릭 12.
8/18 스팸 업데이트 피격 이후 3주째 바닥이고 **반등 신호 없다.** 8/31에 적은 대로 회복은 수개월 단위로 놓고 볼 것.

## 🟢 Bing 현황 (계속 성장)
| | 8/24 | 8/31 | 9/8 |
|---|---|---|---|
| 노출 | 970 | 1,178 | **1,399** |
| 클릭 | 38 | 56 | **69** |

- how-to-lower-car-insurance(734노출) 제외 시 노출 665 / 클릭 69 / **평균순위 5.50**.
- ⚠️ **how-to-lower-car-insurance는 8/24 CTR 작업 후에도 여전히 0클릭**(726→734노출, 순위 7.09 유지). title/meta 개선으로는 안 움직였다. 이 페이지는 포기하거나 다른 접근이 필요하다. **다음 세션에 또 손대지 말 것** — 두 번 시도해서 두 번 실패했다.
- 카테고리별 클릭: workers-comp 23 / business-insurance 9 / tools 7 / health 6 / home 6 / car 6 / blog 5 / life 4 / renters 3.
- GA4: 활성사용자 220(+11%). bing 45 + yahoo 17 + ddg 11 = **73세션** vs google 6 + search.google.com 9 = 15. **Bing 계열이 Google의 약 5배.**

## ✅ 이번 세션(9/8) 작업 — states 심화 2건
**선정 기준**: Bing 수익 상위 × 제도가 실제로 특이한 주(차별화 재료가 실재해야 한다). NJ(CRIB 요율산정)·MT(guaranteed market)가 잘 된 이유가 그것이었다.

1. **`states/workers-comp/texas.html`** (894→1,983단어, Bing 5노출 2클릭)
   미국 유일의 opt-out 주. 핵심 각도는 **"가입 안 함이 제도 밖이 아니다"** — non-subscriber도 4가지 의무가 있다: (a) DWC Form-005를 **매년 2/1~4/30 재신고**(1회 등록으로 오해해 수년째 미준수인 사업자가 다수라는 게 실무 최대 함정), (b) 사업장 게시(영어·스페인어), (c) 신규채용 시 서면통지, (d) 5인 이상은 DWC Form-007 매월 7일까지 재해보고.
   - 포기하는 것: 기여과실·위험인수·동료과실 **3대 항변권 상실** → 민사 직접 피소, 보상 상한 없음. 제소기간도 subscriber 1년 vs non-subscriber 2년.
   - occupational injury plan은 비용은 줄지만 **항변권을 되돌려주지 않는다**(중재합의는 별건)는 점을 명시 — 이 부분을 흐리게 쓰는 경쟁사가 많다.
   - **FAQ 4개 + FAQPage 스키마 신규**. 이 페이지엔 원래 FAQ가 아예 없었다.
2. **`states/workers-comp/north-dakota.html`** (1,083→2,297단어, Bing 11노출 1클릭)
   독점기금 주(WSI가 공급자이자 규제기관, 민영 인수 자체가 불법).
   - **최대 발견: 주기금 정책에는 employer's liability(Part Two)가 없다.** GL에 stop-gap 특약을 붙여야 하는데 WSI 계정 개설 과정에서 아무도 안 알려준다. 독점주 4곳 공통 이슈라 **OH·WA·WY 페이지에도 그대로 적용 가능**(다음 세션 후보).
   - 전 직원 근무 개시 '전' 가입(유예 없음), 임금 공제 불법·권리포기 각서 무효, 미가입 시 소급보험료 + 일시 $10,000 + 일 $100, 허위신고는 보험료 10배.
   - 독립계약자 면제는 WSI 검증신청이 필요하고 **유효기간 1년**(갱신 누락이 함정).
   - 주 경계 양방향 문제: 유입은 significant contacts 3요건(25% 기준), 유출은 WSI가 주 밖 인수 불가(연속 30일 한도) → **타주 원격근무자는 해당 주 정책이 별도로 필요**. 원격근무 확산으로 실무 빈발.
   - FAQ 4→9.

**효과**: 타 주 대비 본문 중복률 미수정 **44.9% → TX 20.4% / ND 19.8%**. 누적 5개 주(NJ·MT·CA·TX·ND) 차별화 완료.

**검증**: 459파일 / ld+json 파싱 실패 0, div·table 밸런스 0, 깨진 내부링크 0, sitemap 458 유효, 문서 순서(FAQ→Related Tools→xstate-links) 사이트 관행 일치 확인.

---

## 🎯 다음 작업 우선순위 (9/8)

**P0. 8/31·9/2에 이어 3주째 미확인 — GSC "수동 조치"·"보안 문제" 탭.** 알고리즘 강등이면 경고가 없지만 수동 조치면 재심사 경로가 생겨 대응이 완전히 달라진다. 내가 볼 수 없는 데이터다. **이것만 확인해주면 전략 판단이 크게 달라진다.**

**P1. states 심화 계속 — 주당 2~3개.** 이게 유일하게 회수가 확인된 작업이다.
- **다음 순번(Bing 클릭/노출 기준)**: maine(27/3), maryland(8/3), arizona(14/2), tennessee(13/2), indiana(7/1), wisconsin, georgia(1노출 3클릭 — 노출 대비 클릭 이상치, 확인 가치 있음).
- **효율 높은 묶음**: 독점기금 나머지 3주(**Ohio·Washington·Wyoming**). ND에서 쓴 stop-gap 논리가 그대로 적용되고, 각 주 고유 요소(OH의 BWC·그룹 요율, WA의 시간당 부과·근로자 분담, WY의 산업 한정)만 조사하면 된다. ND 작업이 템플릿 역할을 한다.
- 조사 없이 문장만 바꾸면 의미 없다는 원칙 유지.

**P2. business-insurance(중복 62%)·renters-insurance(59%) 카테고리.** workers-comp(45%)보다 나쁘다. business-insurance는 Bing 클릭 9개로 가치가 있다.

**P3. 제휴(Hiscox/CJ) 검토 — 4주째 이월.** Bing 클릭 69개, 그중 B2B(workers-comp 23 + business 9) 32개. 계속 미루고 있으니 다음엔 결정하든 목록에서 빼든 할 것.

**❌ 하지 말 것**:
- **how-to-lower-car-insurance CTR 재시도** — 두 번 실패했다.
- **states 페이지 noindex / 대량 삭제** — Bing 클릭 대부분이 거기서 나온다.
- **신규 페이지 대량 발행** — 3주간 12개 발행해서 회수 0이라는 실측이 있다. 심화가 우선.
- **Google 지표로 단기 성패 판정** — 판정 기준은 Bing.
- workers comp 클래스코드 격자, 신체부위별 보상액(법률 리스크), GL 계산기 신규, Ezoic, IndexNow 재론.

## 💰 수익화 (9/8)
Google 클릭 0 / Bing 클릭 69. Bing 단일 채널이고 3주 연속 성장 중이다(38→56→69). B2B 비중이 46%(32/69)로 제휴 단가가 가장 높은 트래픽이 절반 가까이 된다. **P3 제휴 검토가 계속 밀리는 게 지금 가장 아까운 지점**이다 — 트래픽은 있는데 수익화 장치가 없다.

# MyInsuranceCalc.com 인수인계 (2026-09-02 업데이트, 16회차 — 신규 클러스터)

## 🔗 화면 확인 필요 (9/2)
- [ ] https://myinsurancecalc.com/blog/workers-comp-ghost-policy.html — 표 2개(2열 가격표 + **3열 비교표에 빈 헤더 셀**). 이번 신규분 최대 리스크.
- [ ] https://myinsurancecalc.com/blog/california-contractor-workers-comp-2026.html — 3열 법령 타임라인 표(7행). 모바일 가로스크롤 확인.
- 세 번째(hiring-subcontractors-insurance-verification)는 표가 없어 확인 불필요.

## ✅ 이번 세션(9/2): 신규 클러스터 — 무직원 계약자 workers-comp 3페이지

### 스팸 업데이트 피격 상태에서 신규를 만든 근거
8/31에 진단한 대로 사이트는 Google August 2026 spam update(scaled content abuse)로 8/18부터 노출 99% 붕괴 상태다. 그 상태에서 신규를 만든 판단 기준은 handover에 적어둔 **"차별화된 소량 클러스터는 괜찮지만 대량 생산은 금지"**다. 이번 3페이지는:
- 기존 페이지 대비 중복 **0.62~0.71%**, 신규 3개 상호 중복 4.5~5.0%(사이드바 보일러플레이트뿐)
- 대조군: states 350페이지는 본문 중복 42~62%
→ 스팸 정책이 겨냥하는 프로필의 정반대다.

**수익 채널 정조준**: Bing 클릭 56개 중 workers-comp 20 + business-insurance 7 = **27개(48%)**. Google이 죽은 지금 이 클러스터의 독자가 실제로 돈이 되는 유일한 트래픽이다.

### 클러스터 선정 과정
단서는 **8/31 Montana 작업에서 ghost policy가 자연 발생한 것**이었다 — 면제된 하도급자가 결국 정책을 사는 이유(면제증으로는 waiver of subrogation을 못 준다)를 쓰다가, 이게 독립 클러스터라는 걸 알았다.

경쟁강도 조사 결과: 헤드 키워드("ghost policy")는 Insureon·TechInsurance·SimplyBusiness가 잡고 있다. 하지만 **각 페이지가 겨냥한 롱테일 지점은 브로커·로펌 블로그만 존재하고 대형 퍼블리셔가 없다.**

### 신규 3건
1. **`blog/workers-comp-ghost-policy.html`** (허브, 1,645단어)
   $0 payroll "if any" 정책의 실체 — 진짜 ACORD 증서가 나오지만 소유자는 제외돼 **본인이 다치면 한 푼도 안 나온다**는 역설. 최저보험료 $500~1,500(위험등급은 수천), 그리고 **가격을 움직이는 건 주가 아니라 class code**.
   - **경쟁사가 안 쓰는 2가지**: (a) 연말 감사에서 무직원 입증 시 **보험료 부분 환급** 가능한데 대부분 감사에 무응답해 포기한다 (b) **GC들이 ghost policy를 점점 거부**하는 이유 — 다음 주 채용한 직원이 다치면 구조가 붕괴하기 때문.
   - 면제증 vs ghost policy 6행 비교표.
2. **`blog/california-contractor-workers-comp-2026.html`** (1,558단어)
   **이 페이지의 존재 이유는 모순 해소다.** 검색하면 2026과 2028 답이 정면충돌한다 — SB 216은 2026이었고 SB 1455(2024)가 2028로 미뤘는데 구 기사들이 그대로 상위에 남아 있다.
   - 법령 타임라인 7행 표, 이미 적용 중인 5개 등급(C-8 콘크리트/C-20 HVAC/C-22 석면/D-49 수목 + 기존 C-39 지붕), 2027 면제 검증 절차, SB 291 위반당 최소 $10,000(sole owner), **CSLB 조회로 컴플라이언스가 공개돼 법보다 시장이 먼저 강제한다**는 점.
   - ⚠️ **법령 변동 주의**: 이미 두 번 바뀐 영역이다. 다음에 이 페이지를 손댈 때는 SB 1455 이후 추가 개정이 있었는지 먼저 확인할 것. 페이지 본문에도 CSLB 직접 확인 안내를 넣어뒀다.
3. **`blog/hiring-subcontractors-insurance-verification.html`** (1,726단어)
   발주자(GC) 관점 — 앞의 두 개와 독자가 다르다. statutory employer 근거를 실제 조문으로 제시(FL Statute 440.10 / NC Gen. Stat. §97-19 / MI 책임이전).
   - 주거용 목공 $19.51/$100 기준 **$60,000 하도급이 감사에서 약 $11,700 추가보험료**로 돌아온다는 계산.
   - 증서가 있어도 청구되는 5가지(기간 불일치·중도해지·단일담보만 표시·한도 미달·추가피보험자 누락), 업계 관행인 지급 유보(유보율 = 요율 그대로).

### 연결
인바운드: ghost **9** / 하도급자검증 **9** / California **6** — 전부 5개 기준 충족.
경로: blog/index 카드 3장, 8/26 B2B 클러스터 3건 사이드바, workers-comp-audit-guide 본문+사이드바, emr-calculator·tools/workers-comp·freelancer 사이드바, **states/workers-comp/california 본문에 SB 216 문단 신규**, montana 본문 ghost 링크. sitemap 455→458, llms.txt 3건.

**부수 효과**: california 주 페이지에 다른 주에 없는 SB 216 문단이 들어가면서 그 페이지의 템플릿 중복도 소폭 낮아졌다. 8/31 P1(주 페이지 차별화)과 같은 방향이다.

### 검증
459파일 / ld+json 파싱 실패 0, div·table 밸런스 0, 깨진 내부링크 0, sitemap 458 XML 유효, FAQPage 17개 전부 본문 h3 1:1 대응.

---

## 🎯 다음 작업 우선순위 (9/2)

**P0. 8/31 P0 미확인 — GSC "수동 조치"·"보안 문제" 탭 확인 요청이 아직 답을 못 받았다.** 알고리즘 강등이면 경고가 없지만 수동 조치가 있으면 재심사 경로가 생겨 대응이 완전히 달라진다. 내가 볼 수 없는 데이터다.

**P1. states 페이지 차별화 계속.** 8/31에 NJ·MT 2건으로 본문 중복 48%→23% 반감을 실증했다. Bing 클릭 순서로 계속: maine(25노출/3클릭), maryland(6/3), tennessee(11/2), arizona(9/2), texas(5/2), north-dakota(11/1), indiana(7/1).
- **제도가 실제로 특이한 주부터** 할 것(독점기금 ND·OH·WA·WY, 독립요율국 주, 주 기금 보유 주) — 차별화 재료가 실재해야 한다. NJ(CRIB 요율 산정)·MT(guaranteed market)가 잘 된 이유가 그거다.
- 주당 2~3개. 조사 없이 문장만 바꾸면 의미 없다.

**P2. business-insurance(62%)·renters-insurance(59%) 카테고리가 중복 최악.** workers-comp(43%)보다 심하다. business-insurance는 Bing 클릭 7개로 가치가 있으니 P1 다음.

**P3. 제휴(Hiscox/CJ) 검토.** Bing 클릭 56개 중 B2B 27개. 이번 클러스터로 랜딩 대상이 더 늘었다. 8/24부터 3주째 이월 중이니 다음엔 실제로 결정할 것.

**❌ 하지 말 것**:
- **states 페이지 noindex / 대량 삭제** — Bing 클릭 84%가 거기서 나온다. 자해다.
- **대량 신규 페이지 생산** — 이번처럼 심층 리서치 기반 3~4개 클러스터는 괜찮지만, 템플릿 확장은 제재 원인을 키운다.
- **Google 지표로 단기 성패 판정** — 알고리즘 강등 회복은 수개월 단위다. 판정 기준은 당분간 Bing.
- workers comp 클래스코드 격자, 신체부위별 보상액(법률 리스크), GL 계산기 신규, Ezoic, IndexNow 재론.

## 💰 수익화 (9/2)
Google 실질 클릭 0 / Bing 56. 사업은 Bing 단일 채널이다. 다행히 Bing은 성장 중이고(38→56) 롱테일 state 전략이 거기서는 계속 작동한다(가중평균 순위 5.4). 이번 클러스터도 Bing에서 먼저 반응이 올 것으로 보는 게 맞고, **다음 주 판정도 Bing 데이터로 할 것.**

# MyInsuranceCalc.com 인수인계 (2026-08-31 업데이트, 15회차 — 긴급)

## 🔗 화면 확인 필요 (8/31)
- [ ] https://myinsurancecalc.com/states/workers-comp/new-jersey.html — h3 소제목 다수 신규 삽입. 기존 state 템플릿에 h3가 거의 없었으므로 스타일 확인 필요.
- [ ] https://myinsurancecalc.com/states/workers-comp/montana.html — 동일.

---

# 🚨 최우선: Google 8월 스팸 업데이트 직격 (콘텐츠 작업보다 이게 중요하다)

## 무슨 일이 있었나
| 날짜 | Google 일일 노출 |
|---|---|
| 8/16 | 479 |
| 8/17 | **406** |
| **8/18** | **4** |
| 8/19~8/29 | 1~4 (12일 연속) |

**노출 99% 붕괴. 하루 만에.**

**데이터 지연이 아니다.** 8/24 export와 8/31 export의 8/18~8/21 수치가 완전히 동일하다(4/4/1/2). 8/24 세션에서 내가 "지연이지 붕괴가 아니다"라고 판단했는데 **그 판단은 틀렸다.** 일주일 뒤에도 채워지지 않았으므로 확정된 실측치다.

## 원인 특정
**Google August 2026 spam update가 2026년 8월 18일 오전 9시 27분(PT)에 롤아웃 시작, 8월 21일 완료.** 우리 붕괴일과 정확히 일치한다.

- 타겟: **scaled content abuse** — 순위 조작 목적의 대량 생산 콘텐츠. 누가/무엇이 썼는지는 무관하고 "가치가 거의 없는 다수 페이지"가 기준이다.
- 업데이트가 타겟하지 **않은** 것: link spam, site reputation abuse (구글이 명시).
- 성격: SpamBrain 알고리즘 강등이며 **수동 조치가 아니다.** 따라서 GSC에 경고가 뜨지 않고 **재심사 요청 경로도 없다.**
- 회복: 구글은 수정 후에도 **수개월** 걸릴 수 있다고 안내. 재크롤링·재평가가 필요하고 다음 스팸 시스템 갱신에 좌우된다.

## 우리 데이터로 교차검증 (추정이 아니라 측정했다)
states 350페이지의 **본문(nav/aside 제외) 10-gram 중복률**을 카테고리별로 측정:

| 카테고리 | 같은 카테고리 내 본문 중복 중앙값 |
|---|---|
| business-insurance | **62.3%** |
| renters-insurance | **59.4%** |
| health-insurance | 47.5% |
| life-insurance | 45.0% |
| car-insurance | 43.4% |
| workers-comp | 43.1% |
| home-insurance | 41.7% |
| *(대조) 최근 차별화 블로그 클러스터* | *0.4%* |

**350페이지가 서로 본문의 42~62%를 공유한다.** 스팸 정책이 묘사하는 프로필과 정확히 일치한다. 원인 진단은 사실상 확정으로 봐도 된다.

## 🟢 Bing은 무피해 — 그리고 지금 사업의 전부다
| | 노출 | 클릭 |
|---|---|---|
| Bing (전주 → 이번주) | 970 → **1,178** | 38 → **56** |
| Google (3개월 누적) | 31,850 | 14 |
| Google (8/18~8/29 실질) | ~25 | **0** |

- **Bing 클릭 56개 중 47개(84%)가 states 페이지에서 나온다.** workers-comp 20, business-insurance 7, home 5, health 5, car 4, renters 3, life 3.
- GA4: bing 35 + yahoo 19 + duckduckgo 9 = **63세션** vs google organic **6세션**. 활성사용자 193→198로 오히려 소폭 증가 — Bing이 Google 붕괴를 완전히 상쇄했다.
- 사이트는 정상 가동 중이다(Bing이 정상 크롤·노출 중이므로 다운/robots 문제 아님).

## ⚠️ 여기서 반드시 주의할 역설
**states 350페이지는 동시에 (a) Bing 수익의 84%이자 (b) Google 제재의 원인이다.**

따라서 **noindex나 대량 삭제는 절대 하면 안 된다.** 그건 유일하게 작동하는 채널을 스스로 죽이는 것이다. 해법은 제거가 아니라 **차별화**다.

---

## ✅ 이번 세션(8/31) 작업 — 신규 페이지를 만들지 않았다

**판단**: scaled content abuse 제재를 받는 중에 대량 페이지를 더 얹는 것은 역효과다. 확장 전략 자체는 유지하되, 이번 주는 **지금 실제로 돈이 되는 채널의 상위 수익 페이지를 '주별 실체'로 깊게 차별화**하는 데 자원을 썼다. 이게 제재 대응과 Bing 매출 성장을 동시에 만족하는 유일한 방향이다.

**대상 선정**: Bing 수익 상위 workers-comp 2개 주(합계 노출 59 / 클릭 4). 두 주 모두 **제도 자체가 다른 주와 근본적으로 다르므로** 템플릿이 아니라 실체로 차별화가 가능하다는 점이 결정적이었다.

1. **`states/workers-comp/new-jersey.html`** (1,046→1,976단어, Bing 44노출 3클릭)
   - NJ는 **loss cost가 아니라 full manual rate를 CRIB이 산정하고 DOBI 국장이 승인**하는 administered pricing 주다(약 40개 주의 NCCI loss cost 방식과 다름). 400여 민영사 전부가 같은 승인요율에서 출발하고 주 기금은 없다.
   - **따라서 캐리어 쇼핑으로 기본요율이 안 움직인다.** 협상은 schedule rating credit(상한 25%, 비상선포 시 35%)에서 일어난다 — 이게 NJ 고용주의 최대 레버다.
   - 최저보험료 공식($160 expense constant + 290×manual rate, 상한 $1,200), 2026 임원 급여 상하한(주 $3,430 = 연 $178,360 ~ 주 $860), Second Injury Fund 3.58% / UEF 0.00%(잔액 초과로 정지).
   - 미가입 적발이 **CRIB DB 교차대조**로 자동 이뤄지고, 벌칙이 법인이 아니라 **임원 개인 자산에 Superior Court 유치권**으로 간다는 점.
2. **`states/workers-comp/montana.html`** (1,012→2,064단어, Bing 15노출 1클릭 + Google striking distance 28@25.9로 수주째 이월돼 있던 건)
   - MT는 독점주가 **아니다**(ND·OH·WA·WY와 혼동 빈번). MSF는 1990년 설립 **guaranteed market**으로 어떤 고용주도 거절할 수 없고, 민영사는 거절할 수 있다 → 손해이력 깨끗하면 민영 비교, 위험군이면 MSF가 유일 창구. 배당 존재.
   - **ICEC(독립계약자 면제증) 미확인 시 발주자가 부상 책임을 진다** — MT 최대 함정이며 보험이 아니라 검증 실패의 문제.
   - 39-71-401 MCA 면제 대상, 그리고 "신고하지 않으면 기본값이 피보험자"라는 함정.
   - 면제 subcontractor가 결국 ghost policy(연 $1,000~2,000)를 사는 이유 — **면제증으로는 waiver of subrogation을 줄 수 없다.** 8/26 B2B 클러스터와 자연 연결됨.

**효과 측정**: 두 페이지의 타 주 대비 본문 중복률 **48% → NJ 24.1% / MT 22.9%로 반감**. FAQ NJ 4→6, MT 4→7. 전부 출처 확인 가능한 주별 사실이며 생성형 변형이 아니다.

**검증**: 456파일 / ld+json 파싱 실패 0, div·table 밸런스 0, 깨진 내부링크 0, sitemap 455 유효.

## 신규분 색인 현황
8/19 이후 만든 9페이지(위험취미 4 + EV 1 + B2B 4) **전부 Google 노출 0**. 미색인 목록에는 위험취미 3건만 올라 있고 나머지는 목록에도 없다. 스팸 업데이트 이후 신규 페이지가 정상 평가받지 못하는 상태로 보인다. **이 상태에서 신규를 더 만들어도 회수되지 않는다**는 게 이번 판단의 근거이기도 하다.

---

## 🎯 다음 작업 우선순위 (8/31 확정) — 전략이 바뀌는 지점

**P0. 사용자 확인 필요 — GSC "수동 조치"와 "보안 문제" 탭을 직접 볼 것.**
알고리즘 강등이면 경고가 없지만, 만약 **수동 조치가 떠 있다면 대응이 완전히 달라진다**(재심사 요청 경로가 생김). 이건 내가 볼 수 없는 데이터다. 다음 세션에 이 결과를 알려달라.

**P1. states 페이지 차별화를 계속할 것. 신규 대량 생산은 중단.**
이번에 NJ·MT 2개로 중복률 반감을 실증했다. 같은 방식으로 **Bing 클릭 순서대로** 계속 내려가는 게 맞다. 다음 대상(Bing 클릭/노출 기준): maine(25/3), maryland(6/3), tennessee(11/2), arizona(9/2), texas(5/2), north-dakota(11/1), indiana(7/1).
- **주당 2~3개씩, 실제 주별 제도 차이를 조사해서** 쓸 것. 조사 없이 문장만 바꾸면 의미 없다.
- 우선순위는 **제도가 실제로 특이한 주**(독점기금 ND·OH·WA·WY, 독립요율국 주, 주 기금 있는 주)가 차별화 여지가 커서 효율이 높다.

**P2. business-insurance(62%)·renters-insurance(59%) 카테고리가 최악.**
workers-comp(43%)보다 심하다. 다만 renters는 Bing 클릭 3개뿐이라 후순위. business-insurance는 클릭 7개로 가치가 있으니 P1 다음.

**P3. Google 회복은 수개월 단위로 놓고 볼 것.** 알고리즘 강등은 즉시 회복이 없다. **주간 리포트에서 Google 지표로 작업 성패를 판정하지 말 것** — 당분간 판정 기준은 Bing이다.

**P4. 제휴(Hiscox/CJ) 검토 — 오히려 지금이 적기일 수 있다.**
Bing 클릭 56개, 그중 B2B(workers-comp+business) 27개. Google 붕괴와 무관하게 Bing 매출은 성장 중이다. 8/24부터 올려둔 항목인데 이번 주 데이터로 근거가 더 강해졌다.

**❌ 절대 하지 말 것**:
- **states 페이지 noindex / 대량 삭제** — Bing 클릭 84%가 거기서 나온다. 자해다.
- **신규 대량 페이지 생산** — 제재 원인을 키우는 행위. 차별화된 소량 클러스터는 괜찮지만, 지금은 기존 페이지 차별화가 우선순위가 더 높다.
- Google 지표로 단기 성패 판정.
- workers comp 클래스코드 격자, 신체부위별 보상액(법률 리스크) — 기각 유지.
- GL 계산기 신규, Ezoic, IndexNow 재론(8/19 반영 완료).

## 💰 수익화 현황 (8/31)
- **Google 실질 클릭 0 / Bing 클릭 56.** 사업이 Bing 단일 채널이 됐다는 사실을 직시할 것.
- 다행히 Bing은 성장 중이고(38→56, +47%), 우리 롱테일 state 전략이 Bing에서는 계속 작동한다(가중평균 순위 5.4).
- 1년 데드라인 관점: Google 회복을 기다리는 것보다 **Bing에서 클릭을 늘리고 제휴로 전환하는 게 현실적인 경로**다. 다음 세션부터 판단 기준을 그렇게 잡는 게 맞다.

# MyInsuranceCalc.com 인수인계 (2026-08-26 업데이트, 14회차 — 신규 클러스터)

## 🔗 화면 확인 필요 (8/26)
- [ ] https://myinsurancecalc.com/blog/insurance-requirements-in-contracts.html — **4열 가격표 + blockquote 인용블록** 신규. blockquote는 이 사이트에서 처음 쓴 요소라 스타일이 없을 수 있다. 이번 세션 최대 리스크 지점.
- [ ] https://myinsurancecalc.com/blog/additional-insured-vs-certificate-holder.html — 3열 비교표(빈 헤더 셀 있음).
- 나머지 2건(certificate-of-insurance-explained / hired-non-owned-auto-insurance)은 단순 표라 위 2건만 보면 된다.

## ✅ 이번 세션(8/26): 신규 B2B 클러스터 — 계약서 보험요구조항

GSC를 보지 않고 외부에서 새 클러스터를 찾는 세션이었다(사용자 지시). 후보 4개를 실제로 경쟁강도 조사한 뒤 채택.

| 후보 | 조사 결과 | 판정 |
|---|---|---|
| **계약서 보험요구조항(COI/추가피보험자/HNOA)** | 지배자가 B2B 컴플라이언스 SW와 브로커뿐 | ✅ **채택** |
| 상업임대차 보험요구사항 | Hiscox·Insureon·Vouch + 브로커 다수(Kinro만 3페이지) | ❌ 기각 |
| workers comp 클래스코드 요율 | 주×코드 전용 사이트 격자 커버 | ❌ 기각(8/24 판정 유지) |
| 신체부위별 보상액(PPD) | 로펌 지배 + 법률자문 인접 리스크 | ❌ 기각(8/24 판정 유지) |

**채택 근거 3가지**:
1. **수익성 정조준.** Bing 클릭 38개 중 workers-comp 12 + business-insurance 6 = **18개(47%)가 B2B**다. 이 클러스터의 독자가 정확히 그 사람들이고, 제휴 단가가 가장 높은 트래픽이다.
2. **경쟁의 방향이 반대다.** 검색 상위가 CertFocus·TrackMyVendor·coisoftware·docutrax 등 **"증서를 받는 GC에게 컴플라이언스 SW를 파는 사이트"**와 브로커 리드젠이다. **"요구받는 소상공인 쪽" 관점이 통째로 비어 있다.** lawinsider는 조항 DB라 소비자에게 무용.
3. **우리만의 장치 = 가격을 매긴다.** 경쟁사는 전부 용어를 *설명*만 하고, 누구도 "이 조항이 연간 얼마"를 말하지 않는다. 8/10 Maine/Vermont 작업에서 확보한 GL 실비용 + 이번 조사의 특약 단가를 결합해 전 페이지에 금액을 넣었다.

### 신규 4건
1. **`blog/insurance-requirements-in-contracts.html` (허브, 2,005단어)**
   실제 조항 원문을 인용하고 줄단위 가격표를 붙였다(추가피보험자 $100~500/yr, 대위권포기 <$300, HNOA $150~600, 엄브렐러 $400~1,000).
   - **핵심 통찰: 비싼 건 특약이 아니라 한도(limits)다.** 조항이 비싸 보이는 건 빽빽해서지 비싸서가 아니고, 한도가 유일하게 실질 협상 가능한 항목이다. 협상 논리는 "비례성"(소액 계약에 과대 한도 요구 시 증분보험료를 계약금액에 반영 요청).
   - **30일 해지통보 조항은 ACORD 현행 서식상 보험사가 이행 불가**라 그대로 서명하면 안 된다는 점 — 이건 경쟁사가 거의 안 다루는데 실무에서 가장 흔한 함정.
   - 면책(indemnification)조항이 보험 담보범위를 초과하는 위험 + 주별 anti-indemnity 법령.
2. **`blog/certificate-of-insurance-explained.html` (1,678단어)**
   ACORD 25가 스스로를 "information only"라 명시한다는 점(NY 보험법 근거), 90초 판독 필드표, **총한도(aggregate)는 이미 소진됐을 수 있으나 증서에는 안 나온다**는 점.
3. **`blog/additional-insured-vs-certificate-holder.html` (1,514단어)**
   CG 20 10(진행중 작업) vs CG 20 37(완성 작업) 구분 — **하자소송은 준공 수년 뒤에 터지므로 여기가 실무 최대 함정.** 그리고 **숨은 비용: 추가피보험자는 내 한도를 나눠 쓴다**(경쟁사 전부 미언급). blanket vs scheduled.
4. **`blog/hired-non-owned-auto-insurance.html` (1,531단어)**
   GL은 자동차 면책 / 개인자동차보험은 업무 면책 / 상업자동차는 소유차량만 → **3중 사각지대**. 책임한정(직원 차·직원 부상 미보상)이 최대 오해. respondeat superior. 최근 계약서에서 요구 항목으로 등장 증가 중이라 클러스터와 자연 연결.

### 검증
- 중복검사(shingle 8-gram): 기존 페이지 대비 **최대 0.67%**, 신규 4개 상호 최대 5.59%(사이드바·면책 보일러플레이트).
- 인바운드: 허브 9 / COI 7 / HNOA 6 / 추가피보험자 5 — **전부 5개 기준 충족**.
- 연결 경로: blog/index 카드 4장, freelancer·gig-workers·umbrella·tools/business-insurance 사이드바, **emr-calculator 본문**(EMR 1.00 통과 후 다음 관문이 보험조항), **workers-comp-audit-guide 본문**(하도급자 증서 미비 = 감사 최대 청구원인). sitemap 451→455, llms.txt 4건.
- 456파일 / ld+json 파싱 실패 0, div·table 밸런스 0, 깨진 내부링크 0, FAQPage 22개 전부 본문 h3 1:1 대응.

## 🎯 다음 작업 우선순위 (8/26 확정)
**P0. `how-to-lower-car-insurance.html` Bing 클릭이 0을 벗어났는지 확인.** 8/24 CTR 작업(title/meta 금액 명시 + 누적절감표)의 검증 지점. 사이트 최대 노출 자산(Google 1,176@87 + Bing 726@7)이 양쪽 다 클릭 0이었다. 벗어났으면 → 다른 Bing 상위권 페이지에 같은 처방 확대.
**P1. 이번 B2B 4건 색인 확인.** 8/19 위험취미 4건이 참고치 — scuba는 5일 만에 색인, 나머지 3건은 대기했다. 인바운드 5개 규칙이 계속 유효한지 보는 지점이기도 하다.
**P2. 8/24 EV 신규 1건 + 위험취미 3건 색인·순위 확인.**
**P3. 암 클러스터 분화**(방광암 38@23.6 / 신장암 9@20.2 / 기저세포암 7@27.1) — **4주 연속 이월 중.** 계속 밀리고 있으니 다음엔 실제로 하든가, 아니면 후보에서 빼든가 결정할 것.
**P4. 제휴(Hiscox/CJ) 가입 검토** — 8/24에 올린 항목. 이번 B2B 클러스터가 자리잡으면 랜딩 대상이 생기므로 타이밍이 맞아간다.

**🔶 차순위 신규 클러스터 후보(조사만 하고 보류)**:
- **상업임대차 보험요구사항** — 경쟁 포화라 기각했으나, "임대인이 요구하는 조항 읽는 법"으로 각도를 좁히면 이번 계약서 클러스터의 스포크로는 가능. 단독 페이지로는 하지 말 것.
- 비시민권자·비자소지자 생명보험(8/19 보류), 이혼 판결 생명보험(8/19 보류, 법률 민감).

**❌ 하지 말 것**:
- workers comp 클래스코드 격자, 신체부위별 보상액(법률 리스크) — **2주 연속 기각. 재검토 금지.**
- 미색인 잔여 8건 추가 대응.
- state FAQ 잔여분, states/life-insurance 보강.
- GL 계산기 신규(MoneyGeek 50개주 보유), Ezoic 재검토.
- **IndexNow 재론** — 8/19 반영 완료(`d3b860d`). 색인 주채널은 사이트맵 재제출.

## 💰 수익화 메모
이번 클러스터는 블로그지만 **tools 우선 원칙과 충돌하지 않는다.** 수익 경로가 블로그 자체가 아니라 `tools/business-insurance.html` · `tools/workers-comp.html` · `tools/emr-calculator.html` · `tools/umbrella-insurance.html`로 트래픽을 넘기는 것이고, 4페이지 전부 계산기로 링크를 걸었다. 계약서 조항을 읽는 사람은 **지금 당장 보험을 사야 하는 사람**이라 인텐트가 사이트에서 가장 높다.

# MyInsuranceCalc.com 인수인계 (2026-08-24 업데이트, 13회차 — 주간 정기작업)

## 🔗 화면 확인 필요 (8/24)
- [ ] https://myinsurancecalc.com/blog/ev-battery-total-loss.html — 신규. 표 2개(3열 배터리비용 + 2열 주별기준 비교표). 모바일 확인.
- [ ] https://myinsurancecalc.com/blog/how-to-lower-car-insurance.html — 4열 누적절감표 신규 삽입. 모바일 가로스크롤 확인.

## 🟢 8/17 결론 정정: 내부링크 가설은 옳았다 (기각을 철회한다)

**미색인 21건 → 11건.** 8/17 handover에 "내부링크로는 안 풀린다, 크롤예산 문제"라고 단정했는데 **그 판단이 틀렸다.**

Coverage 차트 일자별 추이가 명확하다:
```
8/14: 21  →  8/15: 8  →  8/17: 8  →  8/18: 11 (신규 위험취미 3건 유입)
```
8/15에 **13건이 한 배치로 색인**됐다. 8/10 내부링크 작업(states 350페이지 상호링크 + long-term-care 고아 해소)의 효과가 약 5일 뒤에 나타난 것이고, 8/17 export는 GSC coverage 데이터 지연(약 3일) 때문에 8/14까지만 반영돼 21로 보였던 것이다.

**교훈 2개, 다음 세션에서 반드시 지킬 것:**
1. **GSC coverage 데이터는 약 3일 지연된다.** export 당일 수치로 2주짜리 작업의 성패를 단정하지 말 것. 8/17에 성급하게 가설을 기각했다가 이번에 되돌렸다.
2. **내부링크 인바운드 확보는 실제로 작동한다.** "신규 페이지 인바운드 5개 이상" 규칙을 계속 유지할 것. 8/19 위험취미 4건 중 **scuba-divers는 5일 만에 색인 완료**(미색인 목록에 없음), 나머지 3건은 대기 중 — 신규 페이지치고 정상 속도다.

**현재 미색인 11건**: 위험취미 신규 3(hobbies/skydivers/extreme-sports) + private-pilots + business-insurance/florida + car-insurance/alaska + health-insurance/virginia + home-insurance/utah + workers-comp/mississippi + workers-comp/new-hampshire + tools/long-term-care-insurance.
→ 신규 3건은 시간 문제. 나머지 8건은 8/10 작업 후에도 안 풀린 잔여분이니 **이제는 진짜로 놔둘 것.**

## 🔴 이번 주 최대 발견: 같은 페이지, Google 87위 vs Bing 7위

`blog/how-to-lower-car-insurance.html` 한 페이지의 성적이다.

| | 노출 | 클릭 | 평균순위 |
|---|---|---|---|
| Google | 1,176 | **0** | **87.2** |
| Bing | 726 | **0** | **7.08** |

**사이트 단일 최대 노출 페이지**(합계 약 1,900)인데 양쪽 다 클릭 0이다. 그리고 80위 차이는 콘텐츠 품질로 설명이 안 된다 — 같은 파일이다. **도메인 권위 격차의 가장 깨끗한 증거**이고, 지금까지 추정으로만 말하던 걸 처음으로 단일 변수 대조로 확인한 셈이다.

**실행 판단**: Bing은 이미 클릭 가능 구간(7위)이므로 순위작업이 아니라 **CTR 작업**이 정답이다. title/meta를 구체적 금액으로 교체하고, 경쟁사가 답하지 않는 "다 하면 얼마"를 표로 넣었다. 다음 export에서 이 페이지 Bing 클릭이 0을 벗어나는지가 검증 지점.

## ✅ 나머지 데이터 요약

### Google
3개월 노출 33,975 → **33,367**(-1.8%), 클릭 16 → **15**. 사실상 횡보.
- ⚠️ **8/18~8/21 노출이 4/4/1/2로 붕괴한 것은 데이터 지연이지 트래픽 붕괴가 아니다.** 마지막 완전 주는 8/10~8/16의 **3,114노출**(직전 2,301 → **+35%, 7월 중순 이후 최고**). 다음 세션에서 이 주를 기준선으로 볼 것.
- tools CTR 0.103% vs blog 0.024% — **4배 격차 4주 연속**. 클릭 15개 중 tools 9개. 확정된 사실로 취급해도 된다.
- tools 노출 8,113 → 8,774(+8%), blog 14,153 → 12,612(-11%). tools 우위 계속 벌어지는 중.
- `tools/valuables-insurance.html` **순위 5.67**(48노출 1클릭) — 사이트 최고 순위. 볼륨이 작아 액션은 없지만 기록해둔다.

### Bing (폭증)
노출 44 → **970**(22배), 클릭 12 → **38**, 가중평균순위 **6.66**.
- how-to-lower-car-insurance(726) 제외하면 노출 244 / 클릭 38 / 평균순위 5.43 — **CTR 15.6%**.
- 카테고리별 클릭: **workers-comp 12** / business-insurance 6 / tools 4 / health 4 / car 4.
- **workers-comp가 Bing 최대 수익 채널이다.** Google에서도 클릭 2개. B2B라 제휴 단가도 유리하다.

### GA4 (7/27~8/23)
활성사용자 151 → **193**(+28%). 이벤트 919, 참여시간 34.5초(39.3→34.5 악화). 홈 이탈률 **80.8%**(76.9→80.8, 다시 악화).
- **bing 27 + yahoo 18 + duckduckgo 11 = 56** vs **google 7 + search.google.com 12 = 19**. Bing 계열이 Google의 **약 3배**(전주 2배 → 확대).
- AI 어시스턴트 12세션(copilot 11, chatgpt 1, perplexity 1). llms.txt 유지.

### 8/17·8/19 작업분 경과
- `tools/term-vs-whole.html`: 노출 28 → **81**(+189%), 단 순위 20.4 → 41.7로 악화. Bing에선 3노출 2클릭@7위. **노출은 늘고 순위는 내려간 건 새 쿼리로 확장됐다는 뜻**이라 나쁘게만 볼 필요 없다.
- `tools/emr-calculator.html`: 19노출@42.3 **클릭 1**(Google) + Bing 7노출 1클릭@6.4. 양쪽에서 클릭 발생.
- 위험취미 4건: scuba 색인 완료, 나머지 3건 대기. 아직 노출 0 — 정상.

## 🎯 이번 세션 실행 (커밋 `d182b36`)
1. **`how-to-lower-car-insurance.html` CTR 구조 개선** (2,372→3,035단어) — 위 참조. title/meta 금액 명시 + 누적절감 계산표(\$2,400→\$1,430, 40% 절감, 1단계가 절반 차지) + 주별 격차 섹션(50개주 페이지 연결). FAQ 5→7.
2. **`blog/ev-battery-total-loss.html` 신규** (2,051단어)
   - **선정 근거**: Bing에 EV 배터리 전손 쿼리가 **독립적으로 2건** 등장(둘 다 5위), 그리고 `tools/ev-insurance.html`이 사이트 최고 CTR(58노출 2클릭 **3.45%**). 검증된 니치의 확장이지 신규 도박이 아니다.
   - **경쟁 빈틈**: 전손기준 일반론(Policygenius·WalletHub·Insurify·carinsurance.com)은 EV를 안 다루고, EV 배터리 기사(Liberty Mutual·KBB·UK 매체·손해사정사)는 주별 기준을 안 다룬다. **교차점이 비어 있다.** 우리는 50개 car-insurance 주 페이지가 있어 이 교차점을 구조적으로 소유할 수 있다.
   - 내용: 팩=차량가치 30~40%, 봉인팩 진단데이터 부재로 안전인증 불가→전손이 기본값, 교체비(하이브리드 \$3~6K / 주류EV 설치 \$12~20K), **주별 전손기준 60~100%에서 동일 손상이 정반대 결과를 내는 비교표**, TLF 주 별도, EV 급감가+낮은 전손문턱→gap보험 논거, ACV 협상 6단계, 보증≠보험.
   - 중복검사 최대 0.49%. 인바운드 5개 확보.
3. 검증: 452파일 / ld+json 파싱 실패 0, div·table 밸런스 0, 깨진 내부링크 0, sitemap 451 유효.

## 📊 키워드 리서치 (다음 세션 재활용)
**striking distance(8~32위) = 28쿼리 / 901노출.** 3주 연속 900~1,000선 횡보.

| 클러스터 | 노출 | 순위 | 상태 |
|---|---|---|---|
| DUI | 161 | 26.0 | 8/10 확장, 무반응 |
| Maine 소상공인 | 237 | 25.4 | 8/10 확장, 무반응 |
| 파일럿 | 93 | 31.4 | 대기 |
| 간호사 | 84 | 27.3 | 8/10 확장, 개선 |
| **암(방광/신장/기저세포)** | **58** | **20~27** | **미착수 — 3주 연속 이월** |
| EMR/SC | 45 | 14.2 | ✅ 8/17 고도화 |
| term vs whole | 22 | 22.6 | ✅ 8/17 고도화 |
| Montana state fund | 28 | 25.9 | 미착수 |

**❌ 이번에 조사 후 기각한 신규 클러스터 2개 (재검토 금지)**:
- **workers comp 클래스코드 요율** — Bing 쿼리("clerical worker rate tennessee" 등)가 유도했으나, workerscompensationshop / workerscompcost.com / wcclasscode.com / brightcoastins 등 **주×클래스코드 전용 사이트가 이미 격자로 커버**. 최포화.
- **workers comp 신체부위별 보상액(scheduled injury/PPD)** — Bing "body part values in workers comp delaware"(2위)가 유도했으나 **로펌 사이트가 지배**(Roden·Cruz·Van Camp·Deputy&Mizell·Marker) + compcharts.org·workcompcalc.com 전용사이트. 게다가 **법률자문 인접 영역이라 우리가 손대면 리스크**. 명확히 기각.

**🔍 다음 세션 후보**:
- **암 클러스터 분화** (58노출@20~27) — 3주째 이월 중. 20위권 진입 시 CTR 급등 패턴(colon-cancer 21.3위에서 4.55%)을 감안하면 여전히 최우선.
- **EV 클러스터 2차 확장** — 이번 신규분 성과 확인 후. 후보: 충전기/홈차저 보험, 하이브리드 전용.
- **workers-comp 주 페이지 보강** — Bing 최대 수익 채널(클릭 12). 신규가 아니라 기존 50개 강화 방향. Bing 쿼리가 요구하는 건 "employer 관점 요율"(maryland/tennessee/nj) — 클래스코드 격자는 기각했지만 **주 페이지 안에서 요율 맥락을 두껍게 하는 건 별개**.

## 💰 수익화 판단 (8/24)
- **tools 4배 우위 4주 연속 = 확정.** 신규 자원 배분은 계산기 우선 원칙 유지.
- **Bing이 실질 수익 채널이다.** 클릭 38 vs Google 15. 그리고 Bing workers-comp 클릭 12는 B2B라 제휴 단가가 가장 높은 트래픽이다. **다음 세션 제휴 검토는 workers-comp/business-insurance 쪽부터 볼 것**(Hiscox/Next는 소상공인 대상).
- **제휴 가입 타이밍 재평가 필요**: 8/17까지는 "클릭 절대량 부족으로 시기상조"였는데, Bing 38클릭이 붙으면서 월간 실클릭이 50건대로 올라왔다. **다음 세션에 Hiscox/CJ 가입을 실제로 검토할 것.** 단 여전히 비US 트래픽 비중을 확인하고 판단.
- 1년 데드라인: Google 클릭은 15로 정체지만 **Bing 포함 실질 클릭은 53**. 8/10에 세운 "30 클릭" 기준은 이미 넘겼다. 기준을 Google 단독이 아니라 **전체 검색 클릭**으로 바꿔서 볼 것.

## 🎯 다음 작업 우선순위 (8/24 확정)
**P0. `how-to-lower-car-insurance.html` Bing 클릭이 0을 벗어났는지 확인.** 이번 CTR 작업의 검증 지점. 벗어났으면 → 다른 Bing 상위권 페이지에도 같은 CTR 처방 적용. 안 벗어났으면 → Bing 상위 노출이 클릭으로 안 바뀌는 구조적 이유를 따로 찾아야 한다.
**P1. 위험취미 3건 + EV 신규 1건 색인 확인.**
**P2. 암 클러스터 분화** — 3주째 이월. 이번엔 실제로 할 것.
**P3. 제휴(Hiscox/CJ) 가입 검토** — Bing workers-comp 클릭 기반. 위 수익화 항목 참조.

**❌ 하지 말 것**:
- **미색인 잔여 8건 추가 대응** — 8/10 작업으로 13건 풀렸고 남은 8건은 그 후에도 안 풀린 잔여분. 이제 놔둘 것.
- workers comp 클래스코드 격자, 신체부위별 보상액(법률 리스크).
- state FAQ 잔여분, states/life-insurance 보강(노출 71, 페이지당 3).
- GL 계산기 신규(MoneyGeek 50개주 보유), Ezoic 재검토.
- **IndexNow 재론** — 8/19 반영 완료(`d3b860d`). 색인 주채널은 사이트맵 재제출.

# MyInsuranceCalc.com 인수인계 (2026-08-19 업데이트, 12회차 — 신규 클러스터)

## 🔗 화면 확인 필요 (8/19)
- [ ] https://myinsurancecalc.com/blog/life-insurance-for-dangerous-hobbies.html — **표 2개**(4열 수단비교표 + 4열 요금표). 4열 표가 모바일 가로스크롤 되는지 확인. 이번 신규분 중 최대 리스크.
- [ ] https://myinsurancecalc.com/blog/life-insurance-for-scuba-divers.html — 표 2개(2열 수심밴드 + 3열 요금표).
- [ ] 나머지 2건(skydivers / does-life-insurance-cover-extreme-sports)은 표 1개씩이라 위 2건만 보면 된다.

## ✅ IndexNow 반영 완료 (8/19)
`.github/workflows/indexnow.yml` + 루트 키파일 `71ef233f3022cae13700a4a2348237e0.txt` 모두 반영됨(커밋 `d3b860d`). html 변경이 포함된 push마다 변경분만 자동 제출된다. 전체 재제출이 필요하면 Actions 탭에서 "IndexNow submit" → Run workflow.

색인 관리의 주채널은 사이트맵 재제출이고 IndexNow는 보조다. **다음 세션에서 이 항목 다시 꺼내지 말 것.**

## ✅ 이번 세션(8/19) 작업: 신규 클러스터 발굴

이번엔 GSC 데이터를 보지 않고 **외부에서 새 클러스터를 찾는 세션**이었다(사용자 지시). 결과: **위험취미(avocation) 생명보험 클러스터 4페이지 신규**.

### 왜 이 클러스터인가 (선정 과정)
후보를 여러 개 놓고 경쟁강도를 실제로 조사한 뒤 골랐다.

| 후보 클러스터 | 조사 결과 | 판정 |
|---|---|---|
| **위험취미(스쿠버/스카이다이빙/등반/레이싱)** | 대형 지배자 없음. 활동별 롱테일은 전부 소형 브로커 블로그 | ✅ **채택** |
| 비시민권자/H1B·영주권자 생명보험 | Policygenius·Guardian이 이미 상위 점유. 다만 H1B/F-1/DACA 세부는 브로커 블로그뿐 | 🔶 차순위 후보로 보류 |
| 이혼 판결 생명보험(court-ordered) | NY Life·Progressive·MoneyGeek·Guardian·Aflac 전부 진입. 州별 revocation-on-divorce 법령 각도만 열려 있음 | 🔶 보류(법률 민감) |

**위험취미를 고른 결정적 이유 3가지**:
1. **우리에게만 있는 장치** — `tools/table-rating-calculator.html`(8/3 제작)이 flat extra를 계산한다. 아보케이션 요율의 기본 수단이 바로 flat extra다. **계산기×콘텐츠 결합은 경쟁사 누구도 못 가진 자산.** 4페이지 전부 계산기 공식과 수치를 일치시켰다(40세 남 비흡연 50만달러 20년 기준).
2. **검증된 패턴 재사용** — 8/3 파일럿 클러스터 분화(pilots→private→helicopter)에서 신규 페이지가 20~22위로 빠르게 안착했다. 아보케이션은 항공과 같은 언더라이팅 카테고리라 구조가 동일하다.
3. **경쟁 구조가 DUI·갑상선암과 같다** — 우리가 이미 성과를 낸 두 클러스터와 판박이(대형 미디어 부재, 브로커 블로그 난립).

### 신규 4건
1. **`blog/life-insurance-for-dangerous-hobbies.html` (허브, 1,957단어)**
   flat extra / table rating / exclusion rider **3개 수단 비교표**(시간에 따른 거동 차이가 핵심 — flat extra는 소멸 가능, exclusion은 영구), 실제 달러 환산표, 요율 결정 4변수(빈도·강도·자격증·안전맥락), MIB 7년 기록 경고.
   - **차별점**: 경쟁사는 "비싸진다"까지만 쓴다. 우리는 **50만달러 기준 flat extra $2.50이면 아보케이션 charge만으로 보험료의 2배**라는 걸 숫자로 보여주고, **Table 2가 최소 flat extra보다 훨씬 싸다**는 역전 현상을 짚는다.
2. **`blog/life-insurance-for-scuba-divers.html` (1,791단어)**
   수심 밴드 60/100/130ft, 연간 다이브 횟수 밴드, **자격증 레벨 초과 다이빙이 수심 문제가 아니라 판단력 문제로 읽힌다**는 점, 케이브·난파선 침투·아이스는 별개 활동, DAN 사고보험≠생명보험.
3. **`blog/life-insurance-for-skydivers.html` (1,811단어)**
   USPA 회원+규제 드롭존이면 **Preferred Plus 가능**(캐리어 선택이 최대 변수). USPA 2023년 3.65M 점프/10명 사망=10만 점프당 0.27. **총 점프수는 유리하고 연간 점프수는 불리한 비대칭** — 스쿠버와 반대 구조라 이 점을 명시.
4. **`blog/does-life-insurance-cover-extreme-sports.html` (1,862단어)**
   클레임 측면. 부지급 3사유(면책특약 / contestability 내 미고지 / 불법행위 중 사망).
   - **이번 세션 최대 차별점: "보험 가입 후에 취미를 시작한 경우"**. 경쟁사가 한 문장으로 넘기는 지점을 질문 시제(현재형 vs 미래의향형)·부활·전환까지 나눠 정면으로 다뤘다. 실제 소송 사례 패턴(휴가 중 스쿠버 시도 후 무관한 사망 → 초기 부지급 → 이의신청에서 뒤집힘)까지 반영. **롱테일 검색 의도로는 이게 가장 명확한 빈틈이었다.**
   - AD&D가 극한스포츠를 면책하는 경우가 많다는 경고 포함(사람들이 안전망으로 착각하는 지점).

### 중복 검증 (사용자 지시사항)
shingle(8-gram) 중복 검사 실행:
- 기존 페이지 대비 최대 **2.6%**(hobbies vs after-dui, flat extra 설명 부분)
- 신규 4개 상호간 최대 **5.0%**(사이드바·면책조항 보일러플레이트)
→ 카니발라이제이션 위험 없음.

### 내부링크 (8/17 크롤예산 결론 반영)
8/17에 "신규 페이지는 인바운드 5개 이상을 기본으로" 규칙을 세웠으므로 처음부터 그렇게 깔았다.
**hobbies 9 / skydivers 6 / scuba 5 / extreme-sports 5.**
경로: blog/index 카드 4장, table-rating-calculator 3곳(조건별 가이드 목록·위험취미 항목·flat extra 본문), pilots·private-pilots·helicopter-pilots·after-dui 사이드바. sitemap 446→450, llms.txt 4건 추가.

## 🎯 다음 작업 우선순위 (8/19 확정)
**P1. 이번 신규 클러스터 4건의 색인·순위 확인.** 파일럿 클러스터는 7일 만에 색인+20위권이었다. 같은 속도가 나오는지가 "새 클러스터 발굴" 전략의 검증 지점. **특히 4건이 미색인 21건 목록에 새로 들어가는지 반드시 볼 것** — 들어간다면 인바운드 5개 규칙도 무력하다는 뜻이고, 크롤예산 고갈이 확정되어 신규 콘텐츠 생산 자체를 재검토해야 한다.
**P2. 8/17 고도화 2건(term-vs-whole 20.4 / emr 45) 순위 변화 확인.**
**P3. 암 클러스터 분화**(방광암 38@23.6 / 신장암 9@20.2 / 기저세포암 7@27.1) — 8/17부터 이월.
**P4. 위험취미 클러스터 2차 확장** — P1이 잘 나오면 등반/모터스포츠/BASE 추가. **먼저 성과 확인하고 판단할 것, 선제 확장 금지.**

**🔶 차순위 신규 클러스터 후보(이번에 조사만 하고 보류)**:
- **비시민권자·비자소지자 생명보험** — H1B/F-1/DACA/ITIN 세부는 브로커 블로그만 있다. 다만 상위 헤드는 Policygenius·Guardian이 잡고 있어 롱테일로만 진입 가능. GA4에 싱가포르·이스탄불 등 비US 트래픽이 많다는 점과 연결해볼 가치 있음(단 제휴 수익 전환은 여전히 US 한정).
- **이혼 판결 생명보험** — 州별 revocation-on-divorce 법령 차이가 우리 50개주 구조와 맞물린다. 다만 법률 민감 영역이라 신중.

**❌ 하지 말 것(유지)**:
- **미색인 21건 추가 대응** — 내부링크로는 안 풀린다는 게 2주 실험으로 확인됨.
- state FAQ 잔여분 완결, states/life-insurance 보강(노출 69, 페이지당 3).
- **GL 계산기 신규 제작**(MoneyGeek 50개주 보유, 최포화), Ezoic 재검토.
- 검색 수요 미확인 니치 툴.

## 💰 수익화 판단 (8/19 — 변경 없음, 근거만 추가)
- tools CTR 4배 우위 유지. 다만 이번 세션은 사용자 지시로 신규 클러스터(블로그)를 만들었다. **블로그는 CTR이 낮지만 클러스터 진입 자체가 목적**이므로 이건 tools 우선 원칙과 충돌하지 않는다 — 위험취미 클러스터의 수익 경로는 블로그 자체가 아니라 **table-rating-calculator로 트래픽을 넘기는 것**이고, 4페이지 전부 계산기로 링크를 걸어놨다.
- 아보케이션은 **고소득·고관여 응답자**(파일럿·다이버·점퍼)라 제휴 단가 관점에서 일반 생명보험 트래픽보다 유리하다. 다만 클릭 절대량이 여전히 병목이라는 판단은 그대로.

# MyInsuranceCalc.com 인수인계 (2026-08-17 업데이트, 11회차 — 주간 정기작업)

## 🔗 화면 확인 필요 (8/17)
- [ ] https://myinsurancecalc.com/tools/term-vs-whole.html — **BTID 결과 블록 신규**. "Compare Now" 누른 뒤 나타나는 5열 연도별 표(Year/Whole paid/Cash value/Term paid/Portfolio)가 모바일에서 가로스크롤 되는지 확인. 여기가 이번 세션 최대 리스크 지점.
- [ ] https://myinsurancecalc.com/tools/emr-calculator.html — 결과 표에 primary/excess 들여쓰기 행(└) 추가됨. 정렬 깨짐 확인 + 빈도vs심도 비교표 렌더링.

## ✅ 이번 세션(8/17) 분석 요약

### 🔴 이번 주 최대 발견: Bing이 실질 1번 채널이다
처음 붙인 Bing 웹마스터 데이터가 지금까지의 전제를 뒤집는다.

| | 노출 | 클릭 | CTR | 평균순위 |
|---|---|---|---|---|
| Google (3개월) | 33,975 | 16 | 0.05% | 65.4 |
| **Bing** | **44** | **12** | **27%** | **1~9위** |

- Bing에서 우리는 **1페이지에 있다.** `states/life-insurance/texas` 1위, `blog/life-insurance-after-leukemia` 1위, `blog/life-insurance-with-obesity` 3위, `states/home-insurance/connecticut` 3.5위, `states/business-insurance/new-york` 4.8위, `states/workers-comp/illinois` 2.3위.
- GA4 세션 소스도 같은 방향: **bing 18 + yahoo 15 + duckduckgo 11 = 44** vs **google 7 + search.google.com referral 14 = 21**. Bing 계열이 Google의 2배 이상이고, 야후·덕덕고는 Bing 인덱스를 쓰므로 전부 같은 채널로 봐야 한다.
- **해석**: 우리 콘텐츠 품질이 문제가 아니다. Google에서만 65위인 것이고, 이는 도메인 권위/신뢰도 축적 문제다. Bing은 신생 도메인에 훨씬 관대하다.
- **전략적 함의**: Google 순위를 밀어올리는 데만 자원을 쓰면 회수가 느리다. **Bing 노출 자체를 늘리는 게 단기 수익화에 훨씬 빠른 길**이다. 그래서 이번에 IndexNow를 넣었다(Bing/Yandex/Seznam 즉시 색인 제출 프로토콜, Google은 미지원이라 손해 없음).
- **다음 세션 필수**: Bing 데이터 기간이 짧고 노출 44로 표본이 작다. **다음 export에서 Bing 노출이 세 자리로 늘었는지 확인할 것.** 늘었다면 Bing 우선 전략을 공식화하고, 안 늘면 Bing Webmaster에 사이트맵이 제대로 제출됐는지부터 점검.

### Bing 쿼리가 알려주는 것 (Google 데이터엔 안 보이던 패턴)
Bing 상위 쿼리는 전부 **극단적 롱테일 + 구체적 수식어**다: "workers comp maryland rates for employers"(6위), "tennessee workers compensation construction payroll requirements"(3위), "connecticut homeowners insurance rates by county"(3위), "kansas homeowners insurance rates by county"(4위), "small business insurance ny cost factors"(3위), "california self employed health insurance cost calculator"(9위), "can you get life insurance if you had a stem cell transplant for leukemia"(1위).
- **"rates by county"가 서로 다른 두 주(CT/KS)에서 각각 클릭됨.** 우리 home-insurance 페이지엔 "Rates by City" 표만 있다. 카운티 단위 요청이 반복된다는 신호 — 다만 50개 주 카운티 데이터를 지어낼 수는 없으니, 다음 세션에 **기존 city 표에 해당 city의 county명을 병기**하는 저비용 대응을 검토할 것(사실 매핑이라 안전).
- 롱테일 전략이 Bing에서는 이미 작동 중이라는 증거다. 전략 유지.

### Google 트래픽
3개월 노출 31,946 → **33,975**(+6.4%), 클릭 13 → **16**. 주간 노출 2,023 → 2,301 → **2,213** — 3주 연속 2,000선. **주 2,200이 새 기준선으로 확정됐다고 보면 된다.**
- 클릭 16개 중 **tools 9개**. tools CTR 0.111% vs blog 0.028%로 **4배 격차 유지**(3주 연속). tools 노출도 6,638→8,113(+22%)로 계속 최고 성장. 이번 세션에 tools 2건을 고른 근거.
- `tools/ev-insurance.html`이 클릭 3개(CTR 5.77%, 순위 24.5)로 단일 최다. 노출 52뿐인데 클릭 3 — **순위 20위권 tools는 실제로 클릭이 나온다**는 직접 증거.
- `blog/life-insurance-after-colon-cancer.html` 클릭 2 (CTR 7.69%, 순위 19.7). 20위 안쪽 진입 시 CTR이 급등하는 패턴 확인.

### 🔴 색인: 21건 그대로 (8/10 가설 기각)
"발견됨-현재 색인이 생성되지 않음" **21건 전혀 안 줄었다. URL 목록도 8/10과 완전히 동일**, 차트도 7/25부터 21에서 평탄. 최종 크롤링 날짜가 전부 `1970-01-01`(=크롤링된 적 없음).
- **8/10의 "내부링크 부족 때문" 가설은 기각한다.** states 350페이지에 상호링크를 넣어 인바운드를 2~4 → 7로 올렸는데 2주간 변화 0.
- **새 해석**: 인바운드 링크 수 문제가 아니라 **Google의 이 도메인에 대한 크롤 예산 자체가 고갈**된 상태다. 21개는 "발견은 했으나 크롤 순위가 밀려 영원히 대기 중"인 것. 사이트 전체 평균순위 65위라는 것도 같은 원인(도메인 신뢰도)이다.
- **함의**: 내부링크 추가로는 못 푼다. 외부 신호(백링크)나 시간이 필요하다. **다음 세션에 이 21건을 또 건드리지 말 것.** 대신 Bing 쪽에서 이 URL들이 색인돼 있는지 확인하는 게 실용적이다(IndexNow가 그 역할).

### GA4 (7/20~8/16, 28일)
활성사용자 **151**(123→151, +23%), 이벤트 945, 참여시간 39.3초(37.5→39.3, 소폭 개선). 홈 이탈률 **76.9%**(79.2→76.9, 3세션 연속 개선 중이나 여전히 높음).
- direct 103세션(비중 68%). **AI 어시스턴트 경유 13세션**(copilot 10, perplexity 2, chatgpt 1) — 8세션→13세션으로 증가. llms.txt 유지 근거 강화.
- 지역: Singapore 19 / Istanbul 8 — 미국 외 비중이 높다. **US 트래픽이 아니면 보험 제휴 수익으로 전환되지 않는다.** 클릭 16개의 실질 가치를 판단할 때 이 점을 감안할 것.

### 카테고리 효율
| 카테고리 | 노출 | 페이지 | 페이지당 | 클릭 | CTR |
|---|---|---|---|---|---|
| blog | 14,153 | 50 | 283 | 4 | 0.028% |
| **tools** | **8,113** | 31 | **262** | **9** | **0.111%** |
| states/workers-comp | 4,676 | 44 | 106 | 2 | 0.043% |
| states/business-insurance | 3,885 | 49 | 79 | 1 | 0.026% |
| states/renters-insurance | 1,766 | 51 | 35 | 0 | 0 |
| states/car·health·home | 1,214 | 89 | 14 | 0 | 0 |
| states/life-insurance | 69 | 25 | 3 | 0 | 0 |

### 8/10 작업분 성과 (2주차 — 아직 판정 이르다)
- `blog/life-insurance-after-dui.html`: 303노출@24.74 → **261@26.36**. 노출·순위 모두 소폭 악화. 단 3개월 평균이라 7일치가 희석된다.
- `blog/life-insurance-for-nurses.html`: 순위 **27.6 → 23.01로 개선**, 노출 86→129(+50%). 4건 중 가장 뚜렷한 반응.
- `states/business-insurance/maine.html`: 327@30.71 → 328@30.77. 변화 없음.
- `states/business-insurance/vermont.html`: 271@58.22 → 274@57.66. 변화 없음.
- `blog/life-insurance-after-thyroid-cancer.html`(8/3분): 486@27.14 → 507@27.14. 노출만 소폭.
- **판정**: nurses만 확실히 반응, 나머지는 무반응. **"기존 페이지 확장"의 효과가 생각보다 약하다.** 3주 연속 이 패턴이면 확장 전략 자체의 비중을 낮추고 신규 계산기 쪽으로 더 옮겨야 한다.
- `blog/life-insurance-for-private-pilots.html`, `tools/long-term-care-insurance.html`: **여전히 노출 0, 미색인 21건에 포함.** 위 크롤예산 결론과 일치.

## 🎯 이번 세션 실행 내역 (커밋 `15dabd2`)
1. **IndexNow 키 파일 커밋** + 워크플로는 토큰 권한 부족으로 미반영(위 미완 항목 참조).
2. **`tools/term-vs-whole.html` 고도화** (646→2,101단어). 순위 20.4로 tools 중 1페이지에 가장 근접했는데 본문이 646단어로 사이트 최하위권이었다. 기존 계산기는 meta description에 "break-even analysis"를 약속해놓고 실제로는 월 보험료 비교만 했다 — 약속 불일치부터 해소.
   - BTID(buy term & invest the difference) 엔진 신규: 입력 2개 추가(비교기간, 기대수익률), 종신 해약환급금 연도별 시뮬(1년차 0원, 취득비용 선반영, 4.5% 부리) vs 차액투자 포트폴리오.
   - 산출 3종: **환급금 손익분기 연차(≈14년)**, **무차별수익률(≈3.1~4.0%)**, **자가보험 도달 연차**.
   - 무차별수익률이 종신 보증이율(2~4%)과 겹친다는 걸 수치로 보여주는 게 핵심 차별점. 경쟁사(InsuranceGeek·Policygenius·CostSignals·NextInsurance)는 전부 보험료 비교까지만 하고 이 계산을 안 한다.
   - 본문 신규: 환급금 0원 시작 이유(취득비용·해약공제 10~15년), PUA 설계 차이, MEC 7-pay 테스트, 컨버전 특약. FAQ 5→9.
3. **`tools/emr-calculator.html` 고도화** (1,229→2,724단어). workers-comp 클러스터(4,676노출) 허브인데 계산 로직이 단순 손해율이었다.
   - **실제 NCCI 구조로 교체**: claim 건수 입력 신규 → 클레임당 **$17,500 split point**로 primary/excess 분리, 규모기반 credibility 가중(W), ballast 적용. 결과에 primary/excess 내역·무사고 시 최소 mod·**1.00 prequalification 통과 여부** 표시.
   - 이로써 **"소액 다건이 대형 1건보다 불리"가 실제로 계산된다** (동일 15만달러 손해: 6건→1.32 vs 1건→1.01). 단순 비율 계산기는 이 역전을 못 잡는다. 경쟁사(everycalculators·metricgate·occupros·smartqhse)는 공식을 *설명*만 하고 구현은 안 했다 — 여기가 우리 우위.
   - 신규 섹션: 빈도vs심도, 계약 수주 걸림돌로서의 1.00 기준선·open reserve 조정(단기에 mod를 움직일 유일한 레버), 독립요율국/독점기금 주(ND·OH·WA·WY) 구분.
   - **버그성 이슈 함께 해소**: FAQPage 스키마 5개가 본문에 대응 h3 없이 존재했다(구조화데이터 정책 위반 소지). 가시 FAQ 섹션 신설 + 4개 추가(총 9).
4. llms.txt 두 계산기 설명 갱신.
5. 검증: 447파일 / ld+json 파싱 실패 0, div·table 밸런스 0, 깨진 내부링크 0, sitemap 446 URL 유효, 신규 JS 2건 `node --check` 통과 + 케이스별 런타임 출력 확인(로직 검증까지 완료).

## 📊 키워드 리서치 (다음 세션 재활용)
**striking distance(8~32위) = 27쿼리 / 935노출**(전주 31/1,031에서 축소). 풀 자체가 줄고 있다는 점 주의.

| 클러스터 | 노출 | 순위 | 상태 |
|---|---|---|---|
| DUI 생명보험 | 204 | 25.7 | 8/10 확장, 무반응 |
| Maine 소상공인 | 237 | 25.4 | 8/10 확장, 무반응 |
| 파일럿(airline term) | 89 | 31.2 | 8/3 분화, 대기 |
| 간호사 | 84 | 26.6 | 8/10 확장, **개선** |
| 갑상선암 | 59 | 29.8 | 8/3 확장, 미미 |
| 방광암/신장암/기저세포암 | 54 | 20~27 | **미착수 — 다음 최우선 후보** |
| EMR/사우스캐롤라이나 | 45 | 14.2~32 | ✅ 이번 세션 계산기 고도화 |
| **term vs whole 계산기** | 28 | 20.4 | ✅ 이번 세션 고도화 |
| Montana state fund | 28 | 25.9 | 미착수 |

**❌ 조사 후 기각 유지**: GL 계산기 신규(MoneyGeek이 50개주 각각 보유 — 최포화). 재검토 금지.

**🔍 다음 세션 후보**:
- **암 클러스터 분화** — 방광암 38@23.6(상승 중), 신장암 9@20.2, 기저세포암 7@27.1. 갑상선/대장암 페이지가 이미 있고 대장암이 클릭 2개를 냈다. 20위권 진입 시 CTR 급등 패턴을 감안하면 여기가 가장 현실적.
- **home-insurance city 표에 county명 병기** — Bing "rates by county" 신호 대응. 사실 매핑이라 안전하고 저비용.
- **Montana state fund** 28@25.9 — 독점/경쟁 주 구분 콘텐츠는 EMR 계산기에서 이미 다뤘으니 state 페이지와 연결 가능.

## 💰 수익화 판단 (8/17)
- **tools 우위는 이제 확정 사실**(3주 연속 CTR 4배, 클릭 16 중 9). 신규 자원은 계산기에 배분.
- **"기존 블로그 확장"의 ROI가 약하다는 증거가 쌓였다.** 8/10 확장 4건 중 1건만 반응. 다음 세션부터 확장:신규 비중을 조정할 것.
- **Bing 우선이 단기 수익화 최단 경로.** Google 65위를 20위로 올리는 것보다, 이미 1~9위인 Bing에서 노출을 늘리는 게 훨씬 빠르다. IndexNow 워크플로를 꼭 넣어라.
- **다만 냉정하게**: 클릭 16개 중 상당수가 비US 트래픽(싱가포르 19명, 이스탄불 8명)이다. 제휴 수익으로 전환 가능한 US 클릭은 그보다 적다. 제휴 가입(Hiscox/CJ, Lemonade/Impact)은 여전히 시기상조 판단 유지 — 넣어도 0에 수렴한다.
- **1년 데드라인 관점**: 8/10에 "다음 2~3세션 안에 클릭 13→30 못 가면 전략 재검토"라고 적었다. 현재 16. **아직 미달이지만 방향은 맞다(+23%)**. 단 그 성장의 실체는 Google이 아니라 Bing 쪽이라는 게 이번에 드러났으므로, 재검토의 내용은 "콘텐츠를 만드느냐 마느냐"가 아니라 **"어느 검색엔진을 타깃하느냐"**로 바뀌어야 한다.

## 🎯 다음 작업 우선순위 (8/17 확정)
**P0. Bing 노출이 세 자리로 늘었는지 확인.** IndexNow 워크플로가 반영됐다는 전제. 늘었으면 Bing 우선 전략 공식화.
**P1. 이번 고도화 2건(term-vs-whole 20.4 / emr 45)의 순위 변화 확인.** 특히 term-vs-whole이 20 → 10위권 진입하는지. tools는 20위권에서 실제 클릭이 나온다는 게 ev-insurance로 입증됐다.
**P2. 암 클러스터 분화** (방광암/신장암/기저세포암 54노출@20~27).
**P3. home-insurance county명 병기** (Bing 신호 대응, 저비용).

**❌ 하지 말 것**:
- **미색인 21건 추가 대응** — 내부링크로는 안 풀린다는 게 2주 실험으로 확인됨. 크롤 예산 문제.
- state FAQ 잔여분 완결, states/life-insurance 보강(노출 69, 페이지당 3).
- GL 계산기 신규 제작, Ezoic 재검토.
- 검색 수요 미확인 니치 툴.

# MyInsuranceCalc.com 인수인계 (2026-08-10 업데이트, 10회차 — 주간 정기작업)

## 🔗 확인 필요 (8/10)
- [ ] https://myinsurancecalc.com/states/business-insurance/maine.html (GL 비용 비교표 신규 — 표 렌더링/반응형 확인)
- [ ] https://myinsurancecalc.com/states/business-insurance/vermont.html (동일 비교표)
- [ ] https://myinsurancecalc.com/blog/life-insurance-after-dui.html (DUI 비용 추정표 신규 — 8행 표 모바일 확인)
- [ ] https://myinsurancecalc.com/states/health-insurance/virginia.html (전 state 350페이지에 들어간 "All Virginia Insurance Guides" 블록 샘플)
- [ ] https://myinsurancecalc.com/blog/life-insurance-for-nurses.html (텍스트 추가만, 낮은 우선순위)

## ✅ 이번 세션(8/10) GSC/GA 분석 요약

**P0(noindex↔sitemap 충돌) 완료 확인**: privacy/contact의 noindex 메타 제거됨(레포 전체 noindex 0건). 8/3 지시사항 해소 완료.

**트래픽**: 3개월 노출 29,665 → **31,946**(+7.7%), 클릭 12 → **13**. 기기별 데스크톱 7 / 모바일 6 / 태블릿 0.
- **주간 노출 추세(중요, 8/3 플래그 후속)**: 5,824(7/13주, 피크) → 3,448 → 2,208 → **2,023(8/3~8/9)**. 하락은 멈추고 **주 2,000선에서 안정화**. 다만 6월 베이스라인(주 1,200~2,200)과 같은 수준으로 되돌아온 것 — 즉 7월 초의 급등은 신생 사이트 디스커버리 부스트였고 소멸이 확정됐다고 봐야 한다. 평균 순위도 60→68~72로 악화 상태 유지. **"회복"은 오지 않았다. 다음 export에서도 2,000선이면 이게 새 기준선이니 그렇게 놓고 판단할 것.**

**색인(⚠️ 퇴행)**: 8/3에 0건이던 "발견됨-현재 색인 생성되지 않음"이 **21건으로 재발**. 21건은 7/25경부터 21로 고정(차트 평탄) — 신규 발생이 아니라 한 배치가 계속 대기 중인 상태.
- **원인 규명(이번 세션 핵심 발견)**: 21개 URL의 공통점은 콘텐츠 품질이 아니라 **내부 인바운드 링크 수가 사이트 최저군(2~4개)**이라는 것. 특히 `tools/long-term-care-insurance.html`은 인바운드 **1개**(tools/index뿐)로 사실상 고아 페이지였다. 사이트 전체 링크그래프를 만들어 확인한 결과 미색인 21건이 정확히 하위군에 몰려 있었음.
- **조치**: states 350페이지 전체에 "All {State} Insurance Guides"(동일 주의 나머지 6개 카테고리 링크) 블록 삽입 → 미색인 state 20곳 인바운드 **2~4 → 7**. long-term-care는 사이드바 링크 3건 추가.
- **다음 export 필수 확인**: 21건이 실제로 줄었는지. 줄었다면 "미색인 = 내부링크 부족" 가설이 검증되는 것이고, 앞으로 신규 페이지는 만들 때부터 인바운드 5개 이상을 기본으로 깔아야 한다는 규칙이 확정된다.

**GA4(7/13~8/9, 28일)**: 활성사용자 **123**(전기간 116), 신규 123, 이벤트 891, 참여시간 37.5초(50초→37.5초로 악화). 홈페이지 이탈률 **79.2%**(81%→79%, 여전히 구조적 이탈 지점 — 4세션 연속 확인).
- **유입 구조 변화(주목)**: direct 85명(비중 69%로 하락, 이전 85~87%) / **bing 13 + yahoo 7 + duckduckgo 3 + google 3 + search.google.com referral 12 = 실질 검색 38세션**. 즉 **오가닉 비중이 실제로 오르고 있다.** 그리고 **Bing+Yahoo(20)가 Google(15)보다 많다** — 우리 순위대(60~70위)에서는 빙 계열이 더 관대하다는 뜻. 콘텐츠 기획 시 참고.
- **AI 어시스턴트 경유 8세션**(copilot 6, perplexity 2) — 전체의 약 6%. llms.txt 유지할 가치 있음.

**카테고리별 효율(노출/페이지)**:
| 카테고리 | 노출 | 페이지 | 페이지당 | 클릭 |
|---|---|---|---|---|
| blog | 14,455 | 50 | 289 | 4 |
| **tools** | **6,638** | 31 | **214** | **7** |
| states/workers-comp | 4,511 | 44 | 103 | 1 |
| states/business-insurance | 3,725 | 49 | 76 | 1 |
| states/renters-insurance | 1,676 | 51 | 33 | 0 |
| states/car·health·home | 1,138 | 85 | 13 | 0 |
| states/life-insurance | 58 | 22 | 3 | 0 |
→ **tools가 노출 +32%로 최고 성장, 그리고 클릭 전환율이 blog의 약 4배**(tools CTR 0.105% vs blog 0.028%). **계산기 포맷이 실제로 클릭을 만든다**는 게 이번 데이터로 확인됨. 신규 콘텐츠 판단 시 "블로그 vs 계산기" 갈림길에서는 계산기 쪽에 가중치를 둘 것.

**8/3 신규분 색인/성과 확인**:
- `tools/table-rating-calculator.html` → 노출 13, 순위 **38.9**. 7일 만에 색인+노출, 정상 출발.
- `blog/life-insurance-for-helicopter-pilots.html` → 노출 6, 순위 **22.2**. 신규 페이지치고 순위 매우 양호.
- `blog/life-insurance-for-private-pilots.html` → **노출 0, 미색인 21건에 포함**. 파일럿 분화 3분의 1이 아직 안 잡힘. 다음 export에서 재확인.
- `blog/life-insurance-after-thyroid-cancer.html`(8/3 확장) → 페이지 노출 486, 순위 **27.1**. 단 쿼리별 수치는 8/3과 거의 동일(3개월 평균이라 7일치가 희석됨) — **확장 효과 판정은 다음 export로 미룰 것. 이번 데이터로 성공/실패 결론 내리지 말 것.**

## 🎯 이번 세션 실행 내역 (커밋 `0dffc93`)
1. **내부링크 구조 개선** — states 350페이지 동일주 상호링크 블록 + long-term-care 고아 해소. (위 색인 항목 참고)
2. **`blog/life-insurance-after-dui.html` 확장** — 235노출@24.8로 **사이트 최대 striking distance 클러스터**. 경쟁자 재확인(PinnacleQuote/DiversifiedQuotes/BestLifeQuote/TermInsuranceBrokers + 로펌블로그 — NerdWallet·Forbes급 없음, thyroid와 동일한 저~중경쟁 구조). 경쟁자에게 없는 것 = **실제 달러 금액**. 우리는 8/3에 만든 table-rating-calculator가 있으므로 그 공식과 수치를 일치시킨 월납 추정표(경과연수별 Table등급 + flat extra)를 넣었다. + "어느 보험사가 관대한가"(구매처 인텐트) 섹션. FAQ 5→7.
3. **`blog/life-insurance-for-nurses.html` 확장**(1,106→2,053단어) — 86노출@27. 웹서치로 확보한 차별화 소재: 트래블너스 에이전시 단체보험($10~50K, 계약종료 시 실효), CRNA/AANA 협회플랜, 플라이트너스 항공노출 언더라이팅, 니들스틱은 사실상 무영향, 퇴사 시 conversion/portability 31일 창구.
4. **`states/business-insurance/{maine,vermont}.html` 확장**(467노출@25~31, 각 881→1,497/1,249단어) — GL 실제 비용 비교표(ME $112 / VT $122 / NH $135 / MA $169 / 전국 $123, 2026 기준), 계약상 요구한도·추가피보험자 설명, Maine 2026 워커스컴프 -9.6% 인하 vs 겨울폭풍·연안홍수發 재물보험 경화, Vermont 시즈널 사업중단 특약.
5. **검증**: 447파일 / ld+json 644블록 파싱 실패 0, div 밸런스 0, 깨진 내부링크 0, sitemap 446 URL 유효.

## 📊 이번 세션 키워드 리서치 결과 (다음 세션에서 재활용할 것)

**striking distance(8~32위) 전체 풀 = 31쿼리 / 1,031노출.** 이게 현재 우리가 현실적으로 클릭으로 바꿀 수 있는 전부다. 규모가 작다는 걸 직시할 것.
| 클러스터 | 노출 | 순위 | 이번 세션 처리 |
|---|---|---|---|
| DUI 생명보험 | 235 | 24.8 | ✅ 확장 |
| Maine 소상공인보험 | 237 | 25.4 | ✅ 확장 |
| Vermont 소상공인보험 | 230 | 30.6 | ✅ 확장 |
| 파일럿(term/airline) | 89 | 31.2 | 8/3 분화 완료, 대기 |
| 간호사 생명보험 | 86 | 27.6 | ✅ 확장 |
| 갑상선암 | 773 | 27~45 | 8/3 확장, 판정 대기 |
| EMR/사우스캐롤라이나 | 38 | **14.2** | 사이트 최고 순위 — 무보강 |
| term vs whole 계산기 | 44 | 17.8~21.8 | 미착수(다음 후보) |
| 방광암/신장암 생명보험 | 41 | 20~24 | 미착수 |

**❌ 이번에 경쟁강도 조사 후 기각한 것**:
- **General Liability 계산기 신규 제작 → 기각.** 우리 GSC에 GL 계산기 인텐트 쿼리가 166노출(순위 85~92) 있어서 후보로 검토했으나, 웹서치 결과 **MoneyGeek(전국+50개주 각각 별도 계산기 페이지 보유), NEXT Insurance(보험사 직영), TechInsurance, Insureon, ConstructionCoverage, blakeinsurancegroup**까지 전부 계산기를 이미 갖고 있음. 우리가 본 계산기 니치 중 **가장 포화된 시장**. 다시 검토하지 말 것.
- 자체 계산기가 있는 head 계산기 키워드(dwelling coverage 265노출@68.8, homeowners how-much 231@88.9, motorcycle 클러스터 ~673@55~93, flood ~384@57~93, condo 118@68, umbrella 117@75.7)는 전부 노출은 크나 순위 60~90. **콘텐츠 부재가 아니라 도메인 권위 문제**이므로 신규 페이지로 대응할 수 없음. 착각하지 말 것.

**🔍 다음 세션 신규 후보(미조사 — 경쟁강도 확인부터 할 것)**:
- **"general liability insurance [state]" 클러스터** — 12개 주에서 총 ~330노출(vermont 53@71, maine 39@57, delaware 37@79, montana 26@88.5, mississippi 23@60, kansas 22@85, rhode-island 20@66, alaska 17@82, indiana 12@61, north-dakota 10@77 등) + "kentucky minimum general liability" 단일 쿼리 **101노출@75.7**. 이번에 Maine/Vermont에만 GL 섹션을 넣었으니, **효과 확인 후 나머지 주로 확대할지 결정**. 확대한다면 신규 페이지가 아니라 기존 business-insurance state 페이지 보강 방식(이번과 동일).
- **미용실 업종 니치** — "kentucky hair salon insurance" 17@39.1, "south dakota hair salon insurance" 9@42.3. 볼륨 26으로 여전히 전용 페이지 정당화 안 됨. 계속 모니터링만.
- **STD/LTD 분화** — "short term disability premium calculator" 15@58.7, "long term disability insurance cost calculator" 20@56.2 등. tools/disability.html 단일 페이지가 250노출을 얇게 받고 있음(순위 50대). 파일럿 분화와 같은 패턴 적용 가능성 있으나 볼륨이 작아 우선순위 낮음.

## 💰 수익화 판단 (8/10 갱신)
8/3의 결론(**제휴 > 애드센스**)은 그대로 유효. 추가된 근거와 수정사항:
- **tools가 blog 대비 클릭 전환 4배**라는 게 이번에 확인됐다. 제휴 CTA를 붙일 때 **블로그 본문보다 계산기 결과 카드 하단**이 우선이라는 8/3 원칙이 데이터로 뒷받침됨.
- 다만 **클릭 13회/3개월**이라는 절대량은 여전히 병목. 제휴 가입(Hiscox/CJ, Lemonade/Impact)은 지금 넣어도 손해는 없지만 수익은 0에 수렴한다. **P1~P3(순위 밀어올리기)이 여전히 선행조건**이라는 판단 유지.
- **트래픽 성장이 멈췄다는 점은 솔직히 인지할 것.** 주간 노출이 6월 수준으로 회귀했고 신규 페이지 투입이 총량을 밀어올리지 못하고 있다. 1년 수익화 데드라인 관점에서, **다음 2~3세션 안에 클릭이 13→30 수준으로 못 올라가면 "콘텐츠를 더 만든다" 전략 자체를 재검토해야 한다**(도메인 권위가 병목이면 콘텐츠 추가는 한계수익 체감).

## 🎯 다음 작업 우선순위 (8/10 확정)
**P0. 다음 Coverage export에서 "발견됨-미색인 21건"이 줄었는지 확인.** 이게 이번 세션 최대 가설의 검증 지점. 줄었으면 → 신규 페이지 제작 시 인바운드 링크 5개 이상 확보를 표준 절차로 확정. 안 줄었으면 → 색인 문제는 내부링크가 아니라 도메인 크롤 예산 문제이므로 다른 접근 필요.

**P1. 이번 확장 4페이지(DUI/nurses/maine/vermont) 순위 변화 확인.** 특히 DUI(24.8)와 Maine(25.4)이 20위 안쪽으로 들어오는지. thyroid(8/3 확장분) 판정도 이때 함께.

**P2. GL 섹션 나머지 주 확대 여부 결정** — 위 "다음 세션 신규 후보" 참고. Maine/Vermont 효과 확인 후.

**P3. 신규 계산기 1건** — tools 카테고리가 클릭 전환 4배라는 근거로 신규는 계산기 쪽에 배분. 단 **니치 선정 기준 2개(①실제 검색 수요 있음 ②웹서치로 계산기 보유 경쟁자 3곳 이하)를 반드시 둘 다 통과**시킬 것. GL 계산기는 ②에서 탈락했다.

**❌ 하지 말 것(유지)**: state FAQ 잔여분 완결(renters 9, workers-comp 20), states/life-insurance 보강(3개월 노출 58, 페이지당 3), 검색 수요 미확인 니치 툴, **GL 계산기 신규 제작**, Ezoic 재검토.

# MyInsuranceCalc.com 인수인계 (2026-08-03 업데이트, 9회차 — 주간 정기작업 / Opus 분석세션)

## 🔴 수익화 정책 (사용자 지시, 2026-08-03 — 이후 모든 세션에 항구 적용)
1. **우리는 구글 애드센스에 의존하지 않는다.** 애드센스는 여러 수익화 옵션 중 하나일 뿐이다.
2. **돈이 되는 제휴/광고면 무엇이든 병행한다.** 제휴 마케팅, 리드젠, CPA, 대체 광고 네트워크 — 전략적으로 구분하거나 배제하지 않는다.
3. **애드센스 게시 탈락(반려) 시 재심사 여부는 Opus가 데이터를 보고 판단한다.** 다른 제휴사·광고사 가입/탈락도 동일하게 Opus가 판단한다. 사용자에게 매번 확인받지 않는다.
4. **애드센스보다 다른 제휴/광고가 이득이라고 판단되면, 그 방향을 사용자에게 명시적으로 추천할 것.** 판단 근거(트래픽 구조, 인텐트, 예상 RPM/리드단가)를 함께 제시한다.

## 💰 수익화 판단 (2026-08-03, Opus 결론) — **제휴 > 애드센스**
**결론: 현재 이 사이트에서 애드센스는 수익 기여도가 사실상 0이며, 리드젠 제휴가 최소 100배 이상 유리하다. 애드센스 재심사는 "비용 0"이라 병행하되, 리소스는 제휴 쪽에 배분할 것을 추천한다.**

근거:
- 3개월 총 클릭 12회. 보험 버티컬 애드센스 RPM을 넉넉히 $15로 잡아도 **3개월 수익 ≈ $0.05**. 애드센스 승인 여부는 현재 수익에 유의미한 영향이 없다.
- 반면 보험 리드젠 제휴는 **리드 1건당 $10~$150** (완료 견적/신청 기준). 우리 트래픽은 극도로 고인텐트(암 생존자 생명보험, SR-22/DUI, 워커스컴프, 소상공인 배상책임)라 방문자 1명의 기대가치가 디스플레이 광고 대비 압도적으로 높다. **월 3~5리드만 나와도 애드센스 1년치를 넘는다.**
- **⚠️ Ezoic은 완전히 제외됨(handover 6회차 기록 정정)**: 2026년 2월 19일부로 신규 가입 요건이 월 활성사용자 **250,000명**으로 상향됨. 우리(월 116명)와 자릿수가 다르다. 기존 가입자만 grandfathered. 이 옵션은 다시 검토하지 말 것.
- Mediavine 50k 세션 / Raptive 100k PV / Monumetric 10k PV — 전부 미달. 저트래픽 수용 네트워크(Newor Media 5k MAU, Adsterra 무제한)는 CPM이 낮고 UX를 훼손해 지금 단계에서 득보다 실.
- **애드센스 재심사는 지금 넣어도 된다고 판단** — 사유는 아래 "애드센스 재심사 판단" 참고. 단, 승인돼도 수익 기대치는 0에 가깝다는 점을 사용자가 알고 있어야 한다.

**클러스터별 제휴 매칭 (조사 결과, 아직 미실행 — 다음 세션 실행 후보)**
| 우리 콘텐츠 클러스터 | 3개월 노출 | 매칭 제휴 후보 | 비고 |
|---|---|---|---|
| 암/고위험 생명보험 | 6,618 | 임페어드리스크 전문 브로커, Policygenius | ⚠️ Ethos/Bestow/Haven Life는 고위험 인수 거절이라 **부적합** |
| 워커스컴프 | 3,286 | Hiscox(CJ, 견적완료당 $25), Next Insurance, Simply Business | 51개 주 페이지 + EMR계산기와 직결 |
| 소상공인/business | 2,228 | 동일(Hiscox/Next/Simply Business) | |
| 직업별(파일럿/간호사/트럭) | 2,182 | 생명보험 리드젠 | |
| 렌터스/펫 | 1,593 | Lemonade(Impact Radius, 완료 신청당 ~$35) | |
| 자동차/SR-22 | 2,122 | 자동차 비교 리드젠(SmartFinancial/Insurify류) | |

**전환 설계 원칙**: 우리는 계산기 사이트다. 배너보다 **"계산 결과 카드 하단 CTA"**가 자연스럽고 전환율이 높다. 제휴 도입 시 이 패턴을 우선 적용할 것.

## 🔴 애드센스 재심사 판단 (2026-08-03, Opus)
**"이제 넣을 때 됐다" — 재심사 제출 진행.** 근거: Coverage 지표가 결정적으로 개선됐다. 지난 세션들 내내 정체돼 있던 "발견됨-현재 색인 생성되지 않음 22건 / 크롤링됨-미색인 5건"이 **이번 export에서 둘 다 0건(통과)**으로 바뀌었고, **색인 생성된 페이지가 419개**다. 구글이 우리 콘텐츠를 색인할 가치가 있다고 판단했다는 뜻이며, 이는 "가치가 별로 없는 콘텐츠" 반려 사유에 대한 가장 강한 반증이다.
**단, 제출 전에 아래 P0 기술 이슈(noindex↔sitemap 충돌)를 먼저 고칠 것.**

## 📌 확인 필요 (8/3)
- [ ] https://myinsurancecalc.com/privacy.html (noindex 제거 후 정상 표시 확인)
- [ ] https://myinsurancecalc.com/contact.html (noindex 제거 후 정상 표시 확인)

## ✅ 이번 세션(8/3) GSC/GA 분석 요약
**색인(대폭 개선)**: 색인 생성됨 **419페이지**, 미색인 8. "발견됨-미색인" 22건과 "크롤링됨-미색인" 5건이 **전부 0으로 해소**(통과). 남은 심각한 문제 3종 — ①NOINDEX 태그로 제외 2페이지(**유효성 검사 실패**) ②404 3페이지 ③적절한 표준 태그가 포함된 대체 페이지 3페이지.
- **①의 원인 규명 완료**: `privacy.html`, `contact.html`이 `<meta name="robots" content="noindex, follow">`를 달고 있으면서 **동시에 sitemap.xml에 등록**돼 있음 → 구글에 "색인해라"와 "하지 마라"를 동시에 지시하는 모순. 유효성 검사가 계속 실패하는 이유. **noindex를 제거하는 방향으로 해결할 것**(privacy/contact는 색인되는 게 오히려 신뢰 신호이고, 애드센스 심사 시에도 유리).
- ②③은 사이트 내부 링크/사이트맵 전수 스캔 결과 깨진 링크 0건, sitemap 443 URL 전부 실존 확인 → 구글이 기억하는 과거 URL로 추정, 방치해도 무방.

**트래픽**: 3개월 누적 노출 27,578 → **29,665**(+7.6%), 클릭 11 → **12**. 기기별로 데스크톱 6클릭/모바일 6클릭. 국가는 미국 26,572노출(89%)로 타겟팅 정상.
- **⚠️ 주간 노출 급감 추세 포착**: 7/6~7/12 주 5,683 → 7/13~7/19 주 5,824(피크) → 7/20~7/26 주 3,448 → **7/27~8/2 주 1,907(피크 대비 -67%)**. 평균 순위도 59.6 → 69.9로 악화. 신생 사이트의 초기 디스커버리 부스트 소멸(전형적 패턴)일 가능성이 높지만, **다음 export에서 회복하지 않으면 별도 진단 필요**. 절대 놓치지 말 것.

**GA4(7/6~8/2, 28일)**: 활성사용자 116, 신규 117, 이벤트 926, 사용자당 평균 참여시간 50초. **홈페이지 이탈률 81.2%로 또 악화**(77% → 81%). 허브 페이지들은 0~14%로 여전히 양호 — 홈페이지 자체가 구조적 이탈 지점이라는 판단 3세션 연속 재확인.

**카테고리별 효율(노출/페이지수) — 전략 재조정 근거**:
| 카테고리 | 노출 | 페이지 | 페이지당 노출 | 평균순위 |
|---|---|---|---|---|
| blog | 14,100 | 49 | **288** | 44.5 |
| tools | 5,023 | 30 | 167 | 54.0 |
| states/workers-comp | 4,380 | 43 | 102 | 50.6 |
| states/business-insurance | 3,551 | 48 | 74 | 59.9 |
| states/renters-insurance | 1,637 | 51 | 32 | 73.8 |
| states/car·health·home | 1,109 | 80 | 14 | 63.7 |
| states/life-insurance | 43 | 21 | **2** | 17.7 |
→ **blog가 state 페이지 대비 페이지당 효율 4~140배.** state 페이지 FAQ 잔여분(renters 9곳, workers-comp 20곳) 완결 작업은 **ROI 최저이므로 중단 권장**. states/life-insurance는 순위 17.7로 좋아 보이지만 3개월 노출 43회(페이지당 2회)로 **수요 자체가 없음** — "다크호스" 가설은 이번 데이터로 기각. 더 이상 후보로 올리지 말 것.

**신규 콘텐츠 색인 확인(7/24·7/27 투입분)**: workers-comp-audit-guide 노출1(순위83), short-term-rental 19, does-homeowners-insurance-cover-airbnb 95, aircover 13 — 전부 색인은 됐으나 노출 미미. **teen-driver-insurance는 노출 0으로 아직 미노출.** 7/20 이후 신규 투입분 중 실질 성과를 낸 건 없음.

**⚠️ 중요 패턴 발견 — 니치 툴은 순위는 잡히나 검색량이 없다**: valuables-insurance 순위 **5.6**(노출14), mobile-home-insurance 순위 **8.8**(노출10), wedding-insurance 순위 **6.0**(노출2). **우리 도메인은 저경쟁 니치에서 실제로 TOP10을 잡을 능력이 있다**는 결정적 증거. 문제는 그동안 고른 니치의 **검색량이 0에 가까웠다**는 것. → **앞으로 신규 니치 선정 시 "경쟁강도 낮음"만 보지 말고 반드시 "실제 검색 수요가 있는가"를 함께 확인할 것.** 이게 이번 세션 최대 교훈.

## 🎯 다음 작업 우선순위 (수익화 관점, 8/3 확정)
클릭 12회가 병목이다. 수익화 수단을 늘리는 것보다 **이미 순위 15~50위에 올라 있는 롱테일 클러스터를 페이지1로 밀어올리는 것**이 유일하게 의미 있는 수익화 레버다. 아래 순서대로 진행.

**P0. noindex↔sitemap 충돌 해소** — privacy.html·contact.html의 noindex 메타 제거. 5분 작업, GSC 심각 오류 해소. 이후 애드센스 재심사 제출.

**P1. 갑상선암 클러스터 심화(기존 페이지 보강)** — `blog/life-insurance-after-thyroid-cancer.html`. 단일 페이지가 **25개 쿼리·767노출**을 받고 있는데 평균 순위 42, 본문 1,277단어로 얇다. 경쟁자는 RiskQuoter/PinnacleQuote/Abrams/SimpleLifeInsure 등 **소형 브로커 블로그뿐(NerdWallet·Forbes급 없음) — 저~중경쟁, 충분히 이길 수 있음**. 우리에게 없고 경쟁자에게 있는 것: ①실제 샘플 요율표(달러 금액) ②승인 사례(케이스 스터디) ③"어디서 사야 하나 / 누가 전문인가" 섹션. 쿼리 순위가 가장 나쁜 것들이 정확히 이 인텐트다: "where can i buy…"(51노출@45.0), "what will life insurance cost me after…"(46@48.8), "how to get…"(55@45.5). **신규 페이지 만들지 말고 기존 페이지를 2,500단어급으로 확장할 것**(카니발라이제이션 방지).

**P2. 파일럿 클러스터 분화(신규 2건)** — `blog/life-insurance-for-pilots.html` 1페이지가 **45개 쿼리·1,206노출**을 감당 중, 평균 순위 47.8. 특징: 헤드("life insurance for pilots" 237@58)보다 **세부 롱테일이 더 잘 나옴** — "term insurance for airline pilots" 89@**31.2**, "life insurance for private pilots" 39@38.1, "private pilot life insurance" 30@42.7, "life insurance for helicopter pilots" 24@42.1, "general aviation pilots" 23@40.0. 페이지가 얇게 퍼져 있다는 신호. → **①민간/일반항공(private·GA) 파일럿 전용, ②헬리콥터 파일럿 전용** 2개로 분화하고 기존 페이지는 항공사 파일럿 중심 허브로 재편 + 상호링크.

**P3. 신규 툴 `tools/table-rating-calculator.html`** — 웹서치 확인 결과 **table rating을 설명하는 글은 많지만 실제 계산기는 아무도 없음**(insurance.com·MoneyGeek·InsuranceGeek·DiversifiedQuotes 전부 산문 설명만). 우리의 검증된 "고경쟁 키워드 → 계산기 포맷 전환" 패턴에 정확히 부합. 공식은 공개돼 있고 단순함(Table당 Standard 대비 +25%, flat extra는 $1,000당 별도 가산). **전략적 가치가 특히 큰 이유: 암 20편 + 조건별 6편 + DUI + 파일럿 = 28개 블로그 전부와 자연스럽게 상호링크되는 허브가 되며, "what will it cost" 인텐트(암 클러스터 전반에 분포)의 착지 페이지가 된다.**

**P4. 제휴 프로그램 실제 가입 착수** — 위 표의 Hiscox(CJ)·Lemonade(Impact)부터. 단, P1~P3보다 후순위인 이유는 클릭이 없으면 제휴도 $0이기 때문.

**❌ 하지 말 것(ROI 최저, 명시적 보류)**: state FAQ 잔여분(renters-insurance 9곳, workers-comp 20곳) 완결, states/life-insurance FAQ 보강, 검색 수요 미확인 니치 툴 추가 생산.



# MyInsuranceCalc.com 인수인계 (2026-07-27 업데이트, 8회차 — 주간 정기작업)

## 📌 확인 필요 (7/27)
- [ ] https://myinsurancecalc.com/blog/workers-comp-audit-guide.html (신규 블로그 — 화면 깨짐 확인)
- [ ] https://myinsurancecalc.com/tools/emr-calculator.html (본문/사이드바에 감사가이드 링크 추가됨 — 정상 렌더링 확인)
- [ ] https://myinsurancecalc.com/tools/workers-comp.html (사이드바에 감사가이드 링크 추가됨)
- [ ] https://myinsurancecalc.com/states/renters-insurance/idaho.html (신규 FAQ 21개 주 중 최고노출 샘플)
- [ ] https://myinsurancecalc.com/states/business-insurance/texas.html (opt-in 특수케이스 FAQ 반영 샘플)

## ✅ 이번 세션(7/27) 요약
**GSC 분석**: 전체 노출 23,974→27,578(+15%), workers-comp/tools/business-insurance/car-insurance 카테고리 26~36% 증가 — 전반적으로 좋은 성장 흐름 지속. **EMR 콘텐츠가 실제 성과 확인**: "experience modification factor south carolina workers comp" 쿼리 노출 16→30(거의 2배), 순위 13.19→12.53 개선 — 지난 세션 EMR 계산기+SC 페이지 투자가 결실 보는 중. GA(신규 export)는 direct 트래픽 비중 여전히 크고 홈페이지 이탈률 계속 77%대(허브페이지는 0~8%로 양호) — 구조적 이슈 지속 확인만 하고 이번엔 콘텐츠 작업 우선.

**FAQ 보강**: renters-insurance 노출 상위 21개 주 신규(idaho/south-dakota/mississippi 등) + business-insurance 잔여 14개 주 신규 → **business-insurance 카테고리 51/51 완료**(텍사스 opt-in, 플로리다 건설업예외 특수처리). renters-insurance는 아직 9개 주 잔여(노출 매우 낮은 것들, texas/new-mexico/west-virginia/new-hampshire/kansas/connecticut/wyoming/new-york/montana) — 보류. workers-comp 잔여 20개 주도 노출 총 32로 미미해 보류.

**경쟁강도 조사 4건 (전부 보류)**: dog-bite liability(로펌SEO 고경쟁+사실관계 상충, 지난주 확인), e-bike보험(예상보다 붐빔), home warranty vs homeowners insurance(Bankrate/NerdWallet/Progressive 등 초포화), classic/collector car insurance(CalcBee가 이미 유사 계산기 보유, MoneyGeek 등도 커버).

**신규 채택**: `blog/workers-comp-audit-guide.html` — 워커스컴프 프리미엄 감사 대비 가이드. 경쟁자가 급여대행업체(Paycor/BlueWave HR)·소형 에이전시 블로그라 경쟁강도 낮음, 이미 성과 내는 EMR 콘텐츠와 자연스러운 클러스터(EMR계산기↔감사가이드↔workers-comp계산기 상호링크). Overtime straight-time 규칙, 하도급업체 COI 미비시 리스크, 오너/임원 exemption certificate 등 실용적 팩트 기반, 문제해결형 콘텐츠.

**검증**: 사이트 전체 444파일 ld+json 638블록 파싱 0건 실패, div 밸런스 0건 불일치, 내부링크 스캔 실제 깨짐 0건. 커밋 `d098eab`.

**다음 세션 참고**: renters-insurance 잔여 9개(노출 매우 낮음), workers-comp 잔여 20개(노출 32) 완결 여부는 다음 export에서 노출 변화 보고 재판단. workers-comp-audit-guide.html 색인/노출 여부 다음 GSC export에서 필수 확인.



## 📌 프로세스 규칙(7/24 추가): 작업 후 "확인 필요 링크"를 handover.md에 남길 것
채팅으로 링크 말해주는 것 말고, **작업 끝날 때마다 이 handover.md에 "사용자가 꼭 확인해야 할 페이지" 링크를 남겨둘 것.** 아래 각 세션 기록 바로 밑에 체크리스트 형태로 추가.

### 🔗 확인 필요 (7/24, 단기임대 클러스터)
- [ ] https://myinsurancecalc.com/tools/short-term-rental-insurance.html (신규 계산기 — 계산 버튼 동작 확인)
- [ ] https://myinsurancecalc.com/blog/does-homeowners-insurance-cover-airbnb.html (신규 블로그)
- [ ] https://myinsurancecalc.com/blog/aircover-vs-real-insurance.html (신규 블로그 — 비교표 반응형 확인)
- [ ] https://myinsurancecalc.com/tools/landlord-insurance.html (상호링크 추가된 기존 페이지)

## ✅ 신규 클러스터 추가(7/24) — 단기임대(Airbnb/VRBO) 보험
경쟁강도 조사(dog-bite liability는 로펌 SEO 고경쟁+소스간 사실관계 상충으로 위험 판단, e-bike보험도 예상보다 붐벼서 보류) 후 **단기임대 보험**으로 결정 — 경쟁자가 Forbes/NerdWallet급 대형미디어가 아니라 Steadily/Obie 같은 전문중개사·부동산블로그라 non-owner-SR22 때와 비슷한 경쟁강도, 기존 `tools/landlord-insurance.html` 인프라와 바로 클러스터 형성 가능.

신규 3건(계산기1+블로그2) + landlord-insurance 상호링크 + 체크리스트 전부 반영, 커밋 `9e08445`. 상세는 커밋 메시지 참고.

# MyInsuranceCalc.com 인수인계 (2026-07-24 업데이트, 6회차 — 사용자 지시사항/제약조건)

## ⚠️ 매우 중요 — 다음 세션 필독, 최우선 확인 사항

**1. 애드센스 재검토 프로세스: Claude가 데이터 보고 "이제 넣을 때 됐다"고 이야기하면, 그 자체가 진행 신호 — 그때 바로 진행한다.** 별도의 추가 확인 절차 없음. Claude가 지표를 계속 체크하다가 때가 됐다고 판단해서 말을 꺼내는 순간 = 진행. 지난 세션들에서 진행한 기술적 조치: ads.txt 생성, privacy.html 보강, state 350페이지 "How to Save" 팁 실제 차별화, tools 20개 FAQPage 신규 삽입, tools/term-vs-whole.html 레이아웃 버그 수정 — 이 정도면 "가치가 별로 없는 콘텐츠" 반려 사유는 상당 부분 해소됐다고 판단되나, **재검토 요청 자체는 아직 넣지 않은 상태**.

**2. 수익화 데드라인: 1년 내 실질적 수익화(애드센스든 다른 방식이든) 없으면 도메인/사이트 1년 연장이 어려울 수 있음.** 사용자가 명시적으로 밝힌 제약조건. 애드센스 하나에만 의존하지 말고 대안도 병행 검토할 것 — 특히 제휴(어필리에이트) 마케팅(보험사 리드 제휴 프로그램, Bankrate/NerdWallet류가 실제 주력으로 쓰는 방식)은 애드센스 승인과 무관하게 지금 바로 조사/시작 가능. 다음 세션에서 우선적으로 다룰 주제: (a) 보험 버티컬 제휴 프로그램 가입조건/RPM 조사, (b) 애드센스 대체/병행 가능한 광고 네트워크 조사(Ezoic 등, 단 트래픽 문턱 확인 필요), (c) 현재 트래픽 수준에서 현실적으로 가능한 수익화 우선순위 재정리.

## ⚠️⚠️ 매우 중요 — 애널리틱스(GA) 심층분석 결과, 우선순위 재검토 필요 (7/24 6회차 추가)
사용자가 "GSC만 보고 애널리틱스는 왜 제대로 안 보냐" 지적 → 첫 세션 때 받았던 GA CSV(6/22~7/19, 28일)를 이번에 제대로 분석. **결과가 지금까지의 전제를 흔드는 수준이라 최우선으로 기록.**

**핵심 발견**: 활성 사용자 119명(28일) 중 **첫 방문 유입원의 86.6%(103명)가 "(direct)/(none)"** — 출처를 알 수 없는 트래픽. 진짜 오가닉 검색 유입(google+bing organic)은 **딱 7명**. GSC의 3개월 클릭 11회와 대략 정합. 나머지는:
- foundrlist/findly.tools/newtool.site 등 메이커 런칭 디렉토리 유입 5명 (KittyLaunch 런칭 관련으로 추정)
- chatgpt.com/copilot.com/perplexity AI 어시스턴트 경유 4명
- **도시별 1위가 이스탄불 27명(전체의 23%)** — 미국 보험 콘텐츠 사이트치고 비정상적 비중, 봇/크롤러 가능성
- 세션 소스에 `ahrefs.com/referral` 8건 — SEO 크롤러 트래픽으로 사람 아님
- 활성 사용자당 평균 참여시간 53초, 신규사용자 비율 118/119(99%, 재방문자 사실상 없음)
- 홈페이지 이탈률 72%(반면 blog/states/tools 허브 페이지는 7~13%로 양호 — 홈페이지 자체가 이탈 지점)

**⚠️ 정정(같은 날, 사용자가 직접 지적)**: 위 "오가닉 7명이라 사실상 없다"는 판단은 틀렸음 — 개별소스 표만 보고 잘못 합산한 것. 채널 그룹 기준(지난 28일) 재확인 결과 **Organic Search 26세션(전주 대비 +766.7%, 뚜렷한 증가 추세)**, Direct 99(-19.5%, 감소 중), Referral 8(-69.2%), Unassigned 5, AI Assistant 2 — 실제로는 오가닉이 늘고 direct가 줄어드는 긍정적 추세였음. 아래 "함의"와 "다음 세션 필수 작업" 문단은 이 정정 이전에 쓴 것이라 과장된 비관론이니 참고 시 감안할 것.

**사용자 지시(7/24)**: (1) 애드센스 재검토는 데이터 보고 Claude가 "이제 넣을 때다"라고 말하는 순간 그 자체가 진행 신호 — 별도 확인 절차 없이 그때 바로 진행. (2) 애드센스/제휴 마케팅을 전략적으로 구분하지 말 것 — 돈 되는 방법이면 뭐든 병행 진행. (3) 요청받지 않은 분석/작업을 세션 중간에 스스로 벌이지 말 것 — 다음 정기 세션(주간 작업) 때 필요한 것만 처리, 토큰 낭비 금지.

**함의**: 지금까지 "콘텐츠 고치면 애드센스 승인 → 트래픽 쌓이면 수익화" 프레임으로 접근했으나, **실제로는 진짜 오가닉 방문자가 28일간 7명 수준**이라 애드센스 승인 자체가 수익화의 병목이 아닐 수 있음 — **"진짜 사람이 이 사이트에 거의 안 온다"는 게 더 근본적인 문제.** 1년 수익화 데드라인 앞에서 우선순위를 "콘텐츠 품질/애드센스 승인"에서 "실질 오가닉 트래픽 확보"로 재조정할 필요 있음을 인지할 것.

**다음 세션 필수 작업**: 
1. GSC+GA 교차분석으로 실제 클릭이 발생하는 롱테일 페이지 패턴 재확인 (어떤 유형 콘텐츠가 진짜 사람을 데려오는지)
2. Direct 103명 트래픽의 정체 추가 조사 가능하면 진행 (GA에서 세션 상세 흐름, 첫 방문 페이지 등 추가 데이터 요청 고려)
3. 애드센스 승인에만 매몰되지 말고 트래픽 확보 자체(백링크, 커뮤니티 노출, 추가 런칭 디렉토리 등)를 병행 검토
4. 홈페이지 이탈률 72%가 왜 이렇게 높은지 UX 관점에서 점검(허브 페이지들은 양호한데 홈페이지만 유독 높음)


**최신 스크린샷으로 재확인(같은 세션 내, 7/24)**: 사용자가 "오래된 CSV 말고 오늘 최신 걸로 봐야지"라고 지적 → 최신 GA 개요 대시보드 스크린샷으로 재검증. **결과: 패턴 동일하게 재확인됨** — direct 비중 85.1%(97/114명), 홈페이지 이탈률 오히려 악화(77.1%, 전보다 +5%p), 재방문자 그래프 기간 내내 거의 0. 단, 한 가지 보정: 세션 소스에 `search.google.com/referral` 15건이 별도로 잡히는데 이는 구글 검색결과 클릭이 종종 organic이 아닌 referral로 오분류되는 GA의 흔한 현상 — 이걸 포함하면 **실질 구글 유입은 organic 6 + referral 15 = 세션 21건**으로, 처음 판단한 "7명"보다는 약간 더 있음(단 비중은 여전히 작음). **교훈: 이런 트래픽 판단을 할 때는 오래된 export 재사용하지 말고 반드시 최신 데이터를 먼저 요청할 것.**


사용자가 스크린샷으로 tools/term-vs-whole.html 데스크톱 뷰에서 Whole Life 결과 카드가 사이드바(Key Differences 박스) 밑으로 겹쳐 들어가는 버그 지적. 원인 추적 결과 **7/20 세션의 "사이트 전체 테이블 반응형 처리"(커밋 c490376) 스크립트가 states/뿐 아니라 사이트 전체를 대상으로 돌면서, JS로 나중에 채워지는 빈 `<table id="term-table">`/`<table id="whole-table">`까지 정적 테이블로 오인해 table-scroll(min-width:560px)로 잘못 감쌌던 것**이 원인 — 좁은 2열 compare-grid(1fr 1fr) 카드 안에서 560px 최소폭이 강제되며 레이아웃이 깨짐.

**수정**: 해당 두 테이블에서 table-scroll 래핑 제거(원래도 필요없는 짧은 key-value 테이블) + `.compare-card`에 `min-width:0` 방어 코드 추가. **사이트 전체에서 동일 패턴(JS로 채워지는 빈 테이블이 table-scroll로 잘못 감싸진 케이스) 재검색 → 이 파일이 유일했음 확인.** 커밋 `3cd65b1`.

**교훈**: 반응형 CSS 일괄 수정처럼 사이트 전체에 영향 주는 스크립트는 "정적 테이블 vs JS로 채워지는 빈 테이블"을 구분하는 로직이 필요했는데 놓쳤음. 향후 유사 일괄작업 시 `<table id="...">...</table>`가 완전히 비어있는(내용 없이 바로 닫히는) 패턴은 JS 대상일 가능성을 의심하고 별도 처리할 것.

# MyInsuranceCalc.com 인수인계 (2026-07-24 업데이트, 5회차 — tools FAQ 전수 보강)

## ✅ 이번 세션(7/24 5회차) — blog/tools 전수검사, tools 20개 FAQ 누락 발견 및 전수 보강
사용자가 "blog/tools도 전수검사했냐"고 강하게 지적 → 실제로 전수 스캔해보니 **tools 30개 중 20개(2/3)에 FAQPage 스키마가 전혀 없었음** 확인. `car-insurance`, `life-insurance`, `home-insurance`, `workers-comp`, `business-insurance` 등 사이트에서 가장 트래픽 많을 핵심 계산기가 전부 포함돼 있었음 — state 페이지 반복문단(4회차 세션)보다 실질적으로 더 큰 문제였을 가능성이 높음.

**진단 방법**: blog 45개/tools 30개 전체를 정규식 Counter 스캔(5회 이상 완전동일 반복문단 탐지) → blog는 문제 거의 없음(디스클레이머 1문장만 반복, 정상), tools는 반복문단은 없었지만 `grep -L "FAQPage" tools/*.html`로 확인한 결과 20개 파일에 FAQ 자체가 없는 훨씬 심각한 갭 발견. 단어수도 확인(blog 평균 1,677단어/최소 849, tools 평균 1,003단어/최소 398 — freelancer-insurance가 가장 얇았음).

**보강 완료 (20개 전부)**: car-insurance, life-insurance, home-insurance, workers-comp, business-insurance, disability, dwelling-coverage, ev-insurance, flood-insurance, freelancer-insurance, gap-insurance, landlord-insurance, life-insurance-seniors, long-term-care-insurance, motorcycle-insurance, pet-insurance, renters-insurance, sr22-insurance, travel-insurance, umbrella-insurance — 각 페이지에 이미 있던 실제 콘텐츠(계산 로직 설명, 비용 범위, 커버리지 상세)에서 FAQ 4-5개씩 추출해 FAQPage 스키마 + 화면 표시 FAQ 섹션 둘 다 삽입, 신규 사실 날조 없음.

**작업 중 발견/수정한 버그 2건 (품질 재검토 중요성 재확인)**:
1. `tools/car-insurance.html` 스키마 삽입 시 `<script>` 태그를 잘못 중첩시켜 즉시 깨뜨렸다가 발견 즉시 수정 — 이후 모든 파일에서 삽입 전 정확한 head 구조를 먼저 view로 확인하는 방식으로 재발 방지.
2. `states/car-insurance/new-hampshire.html`: "How to Save" 팁 문구가 데이터값("None required")을 그대로 문장에 꽂아넣어 "requirement of None required (financial responsibility) is the legal floor"라는 비문 발생 — financial responsibility 제도를 정확히 설명하는 문장으로 재작성. `states/home-insurance/{texas,new-york,mississippi,georgia}.html` Primary Risk 데이터박스 괄호 불일치 4건도 함께 수정(기존 버그, 이번 세션에 발견).

**검증**: tools 30/30 FAQPage 보유 확인(사후 독립 재검사), 사이트 전체 440파일 ld+json 595블록 파싱 0건 실패, div 밸런스 0건 불일치, li 태그 밸런스 0건 불일치(초기 검증스크립트의 `<li>`/`<link>` 오매칭 버그를 발견해 수정 후 재검증).

**교훈(중요, 반복 강조)**: "일부 샘플만 보고 괜찮다고 판단하지 말 것" — state 페이지 몇 개 diff 비교로 "본문은 이미 잘 차별화돼 있다"고 판단했다가, 정작 더 큰 문제(tools 2/3의 FAQ 완전 누락)는 놓쳤다. **새로운 카테고리를 점검할 때마다 반드시 전수 스캔(grep -L, Counter 기반 반복 탐지, 단어수 분포)부터 먼저 돌리고, 그 결과를 근거로 우선순위를 정할 것** — 눈대중 샘플링은 진짜 구멍을 놓친다.

# MyInsuranceCalc.com 인수인계 (2026-07-24 업데이트, 4회차 — 애드센스 재승인 대응)

## ✅ 이번 세션(7/24) — 애드센스 "가치가 별로 없는 콘텐츠" 반려 대응, state 350페이지 실제 차별화
애드센스 심사 반려("가치가 별로 없는 콘텐츠", Ads.txt "찾을 수 없음") 스크린샷 확인 → 1차로 ads.txt 생성 + privacy.html 보강했으나, **사용자가 "ads.txt는 승인과 무관하다, state 페이지들을 실제로 차별화하는 게 핵심"이라고 명확히 지적** → 진짜 원인 진단 재작업.

**진단 방법**: `states/` 358페이지(전체 콘텐츠의 83%) 중 같은 카테고리 두 주 페이지를 diff로 비교 → "What Makes X Unique", "Risk Factors", 법적 요건(무과실주 여부, 최소보장한도) 등 본문 대부분은 이미 실제 주별로 다른 정확한 내용이었음(예: 텍사스 TWIA/캘리포니아 FAIR Plan/루이지애나 허리케인 이력 등 실제 사실 기반 — 이 부분은 문제 아님). **진짜 문제는 각 카테고리의 "How to Save" 팁 리스트(하단 불릿 4-5개)가 51개 주 페이지에서 문장 단위로 100% 완전 동일 반복**되고 있었던 것 — 카테고리당 8-12개 문장이 각 50개 파일에서 한 글자도 다르지 않게 반복(정규식으로 정량 확인: 15회 이상 완전동일 반복 문단이 카테고리당 8-12개).

**수정**: 각 페이지에 이미 존재하는 실제 주별 데이터(법적 사실, 조작 아님 — 예: 최소보장한도 수치, 무보험운전자 비율, Primary Risk 유형, 규제기관명, Medicaid 확장여부, 신용점수 요율반영 허용여부, workers-comp 시장구조)를 팁 문장에 반영해 카테고리당 불릿 1-2개를 실제로 차별화:
- **car-insurance**: Minimum Liability 수치+PIP요구여부 / Uninsured Drivers 비율(주마다 다른 숫자, 3.5%~29.4% 실제 편차)
- **home-insurance**: Primary Risk 8종(wildfire/tornado/hurricane/earthquake/nor'easter/flooding/winter storms/hail)별 맞춤 완화 팁
- **life-insurance**: Regulator(주 보험감독기관 실제 명칭, 예 뉴욕은 "Department of Financial Services") 기반 민원제기 안내
- **renters-insurance**: Credit-Based Pricing(43개주 허용/7개주 금지) 여부별 안내
- **health-insurance**: Medicaid Expansion(40개주 확장/10개주 미확장) 여부별 커버리지 갭 안내
- **business-insurance**: Workers' Comp Market(민간/독점주펀드) 여부별 쇼핑전략
- **workers-comp**: Market Type(경쟁 33개주/경쟁+주펀드 13개주/독점주펀드 4개주) 여부별 비용절감 전략

**검증**: 350개 파일(7카테고리×50주, index 제외) 전부 반영 확인, 카테고리별 완전동일 반복문단 1-2개씩 실제 감소 확인, 사이트 전체 440파일 ld+json 575블록 파싱 0건 실패, div 밸런스 0건 불일치, li 태그 밸런스 0건 불일치(검증스크립트 자체의 `<li>`/`<link>` 오매칭 버그도 이번에 발견해 수정).

**부수 작업**: `ads.txt` 신규 생성(google.com, pub-5592663499707350, DIRECT, f08c47fec0942fa0), `privacy.html` 대폭 보강(GDPR/CCPA, COPPA, Google 파트너사이트 데이터정책 링크 추가) — 승인 여부와 무관하게 어차피 필요한 표준 정비였음, 커밋만 해두고 우선순위 논쟁은 하지 않음.

**교훈(중요)**: 개별 문장/섹션 단위가 아니라 **"같은 리스트가 N개 페이지에서 완전히 동일한가"를 정량적으로 스캔하는 습관**이 필요함 — diff 2개 샘플만 보고 "내용 충분히 다름"이라 판단하면 하단 반복 불릿 같은 걸 놓친다. 앞으로 대량 템플릿 페이지(state 페이지 등) 신규/수정 시, 카테고리 전체에서 완전동일 반복 문장이 있는지 정규식 스캔(Counter 기반, threshold 15회 이상)을 우선 돌려볼 것. 또한 페이지에 이미 존재하는 데이터박스 필드(법적 사실)를 활용하면 "지어내지 않고도" 진짜 차별화가 가능하다는 패턴 확립.

**다음 세션 참고**: 
- 애드센스 재검토 요청은 이번 수정 반영 후 1-2주 정도 트래픽 지표를 더 지켜본 뒤 진행 권장(11클릭/3개월인 신생 사이트 트래픽 신호 자체가 약한 것도 별개 요인일 가능성 — 콘텐츠 차별화만으로 100% 해결 보장 못함, 솔직하게 고지 필요).
- 남은 완전동일 반복문단(카테고리당 7-11개, 대부분 "Last updated: 2026", 방법론 디스클레이머 등)은 원래 통일돼야 하는 정상적 보일러플레이트라 추가 손볼 필요 없음.
- 이번에 만든 STATE_NAMES 슬러그→이름 매핑 스크립트(`/home/claude/work/scripts/state_names.py`)는 재사용 가능하니 향후 state 페이지 일괄작업 때 활용할 것.

# MyInsuranceCalc.com 인수인계 (2026-07-20 업데이트, 3회차 — 버그수정)

## ✅ 이번 세션(7/20 3회차) — 모바일 반응형 버그 발견 및 사이트 전체 수정
사용자가 신규 페이지 3개(critical-illness-insurance, teen-driver-insurance, non-owner-sr22-insurance)를 모바일 뷰(396px)로 스크린샷 확인 → 2가지 버그 발견해서 지적:
1. **체크박스 렌더링 버그**: 전역 CSS `.form-group input { width:100%; padding:10px 14px; }`가 `<input type="checkbox">`에도 그대로 적용되면서 체크박스가 거대한 파란 박스로 렌더링됨. `tools/teen-driver-insurance.html` 체크박스 3개에 인라인 스타일(18x18px 고정, flex 정렬)로 수정.
2. **비교표 모바일 미대응**: 신규 비교표 2개(critical-illness vs disability, SR-22/SR-22A/FR-44)가 좁은 화면에서 텍스트가 셀 안에서 세로로 짓눌려 보임. 사이트에 `.table-scroll`이라는 반응형 래퍼 클래스가 CSS에 이미 정의돼 있었으나(overflow-x:auto + min-width:560px) **실제로는 사이트 어디에도 적용된 적이 없었던** 것 발견.

**사용자 지시로 즉시 사이트 전체 일괄 수정 진행**:
- 전체 440개 파일 스캔 → 정적 콘텐츠 테이블(states city-rate 비교표, life-insurance 요율표 등) 405개 중 402개(301개 파일)가 미적용 상태였음 확인.
- Python 스크립트로 `<script>` 태그 경계 기준 split → non-script 영역의 `<table>...</table>`만 정규식 매칭해 `<div class="table-scroll">...</div>`로 일괄 래핑. JS로 동적 생성되는 계산기 결과 테이블(script 내부, 이미 2컬럼 단순구조라 문제없음)은 대상에서 정확히 제외됨.
- **검증**: 래핑 후 정적 테이블 405/405 전부 확인, 사이트 전체 440파일 ld+json 575블록 파싱 0건 실패, div 밸런스 0건 불일치.
- 커밋 `2df0ec7`(신규 페이지 3개 개별 수정) + `c490376`(사이트 전체 301개 파일 일괄 수정).

**교훈/향후 규칙**: 앞으로 표를 넣을 때는 반드시 `<div class="table-scroll">` 래핑을 기본으로 할 것. 체크박스류 폼 요소를 새로 쓸 때는 전역 `.form-group input` 스타일이 checkbox/radio에도 적용된다는 점을 감안해 인라인 스타일로 명시적으로 재정의할 것.

# MyInsuranceCalc.com 인수인계 (2026-07-20 업데이트, 2회차)

## ✅ 이번 세션(7/20 2회차) 핵심 요약 — "공격적으로 확장" 지시, 신규 콘텐츠 3건
사용자가 "신규 툴/블로그가 중요하다, 조회수는 많은데 문서수가 적은 지점을 찾고, 경쟁 센 키워드도 롱테일로 뚫어봐라" 지시 → GSC 쿼리 1,000개를 테마별로 재클러스터링해서 기존 커버리지 대비 갭 분석 → 대부분의 대형 클러스터(cancer 5,943회/248쿼리, workers-comp 2,549회/188쿼리, small business 1,505회/87쿼리, renters 1,451회/117쿼리)는 이미 두텁게 커버돼 있어 순위 정체가 콘텐츠 부재가 아닌 도메인 권위 문제로 재확인됨 → 전략 전환: **완전히 새로운 틈새를 웹서치로 경쟁강도 조사** 후 진행.

**경쟁강도 조사 결과 (진행/보류 판단)**:
- ❌ **"신규 10대 운전자 보험"(헤드키워드)**: Forbes Advisor·The Zebra·MoneyGeek·CNBC·Insurance.com 등 대형 금융미디어가 실제 견적 데이터(46개 보험사 조사 등)로 장악 — 고경쟁 확정, 헤드키워드 직접공략 포기.
- ❌ **"does homeowners insurance cover mold/water damage/dog bite"**: NerdWallet·US News·보험사 자체 콘텐츠(Liberty Mutual/Nationwide/Farm Bureau)로 포화 — 고경쟁.
- ❌ **"non-owner car insurance"(일반형)**: MoneyGeek·WalletHub·Insurance.com·ValuePenguin·Insurify 등 대형 비교사이트 장악 — 고경쟁.
- ❌ **RV/모터홈보험 계산기**: 예상보다 경쟁 치열함 확인(calcbee/homeprocalc/rvcostcalculator/blakeinsurancegroup 등 전용 계산기 다수 이미 존재) — 후순위.
- ✅ **"non-owner SR-22 insurance"(진행)**: 경쟁자는 있으나(carinsurance.com/wallethub/moneygeek 등) 소규모·단일목적 사이트 위주로 "non-owner car insurance" 일반형보다 훨씬 약함. **결정적으로 우리 사이트엔 이미 SR-22 툴+DUI 블로그+면허정지 블로그 3개 강한 자산이 있어 내부링크 시너지가 확실** — 진행 결정.
- ✅ **중대질병보험(Critical Illness) 계산기(진행)**: 중간 경쟁(RBC/Trailfolio는 캐나다향, blakeinsurancegroup/growcalculators/moneyhelpdesk 정도가 직접 경쟁) — 지난 세션에도 플래그됐던 후보, 실제 그룹보험 공개 요율표(Santa Barbara Courts 공시자료) 확보해 신뢰도 있는 계산 로직 구성 가능해 진행.
- ✅ **10대 운전자 "추가비용" 계산기(진행, 경쟁 센 키워드를 롱테일/포맷 전환으로 뚫은 사례)**: 키워드 자체(teen driver insurance)는 고경쟁이지만, 경쟁자들이 전부 "best company" 랭킹형 블로그 포맷인 반면 우리는 **"부모 보험에 얼마나 추가되나 + 우등생/기숙사 할인 시뮬레이션" 계산기 포맷**으로 차별화 — 동일 키워드를 다른 콘텐츠 포맷(계산기 vs 리스티클)으로 공략하는 롱테일 전략의 새로운 패턴으로 이번 세션에 확립.

**실행 내역**:
1. **신규 블로그: `blog/non-owner-sr22-insurance.html`** — 주별 비용($262~$1,487/yr, 전국평균 $631), SR-22/SR-22A(GA·MO·TX)/FR-44(FL·VA) 비교표, "무소유 정책으로 새 차 몰면 무보험" 함정과 전환 절차, 비용절감 팁. 기존 `blog/car-insurance-after-license-suspension.html`(기존 1문단짜리 얕은 언급을 확장판 링크로 교체), `blog/life-insurance-after-dui.html`, `tools/sr22-insurance.html` 3곳과 양방향 크로스링크.
2. **신규 툴: `tools/critical-illness-insurance.html`** — 나이대별/흡연여부별 요율표($1,000당 연 보험료, 실제 그룹보험 공개자료 기반) 계산기 + **"중대질병보험 vs 장애보험" 비교표**(사용자가 요청한 비교분석 콘텐츠 스타일 적용) + 조건별 생명보험 시리즈 3개(diabetes/heart-disease/high-blood-pressure) 블로그와 크로스링크 + `tools/disability.html`과 상호링크.
3. **신규 툴: `tools/teen-driver-insurance.html`** — "부모 보험에 자녀 추가 시 증가액" 계산(나이대별 증가율 16세 125%~21세 25%, 성별/우등생/운전교육/기숙사 할인 반영), node로 검증(16세 남 무할인 시 총액 $6,177로 실제 조사치 $5,910~$7,658 범위 내 확인). `tools/car-insurance.html`(Age 섹션 본문+사이드바), `blog/insurance-for-college-students.html`과 크로스링크.
4. **체크리스트**: blog/index.html·tools/index.html·index.html(최신글 로테이션: obesity 밀어내고 non-owner-sr22 추가, 최신툴 New뱃지 2개 추가)·sitemap.xml(439 URL, XML 검증)·llms.txt 전부 반영.
5. **검증**: 사이트 전체 440개 파일, ld+json 575블록 전수 파싱 통과(실패 0), div 밸런스 불일치 0건, 신규 계산기 3개(EMR 포함 재검증) JS 문법 node로 검증 통과, 내부링크 스캔 실제 깨진 링크 0건.

**변경/신규 파일 총 16개**: 신규 블로그 1 + 신규 툴 2 + 상호링크 수정 8(license-suspension, sr22-insurance, car-insurance, disability, diabetes, heart-disease, high-blood-pressure, insurance-for-college-students) + 체크리스트 4(blog/index, tools/index, index, sitemap, llms.txt) + handover.md.

**다음 세션 참고**:
- 신규 3건(non-owner-sr22 블로그, critical-illness-insurance/teen-driver-insurance 툴)의 색인/노출 여부를 다음 GSC export에서 필수 확인.
- **"경쟁 센 키워드 + 계산기 포맷 차별화" 전략을 검증된 패턴으로 기록** — 다음에 고경쟁 헤드키워드를 만나면 블로그 리스티클 대신 계산기/비교표 포맷으로 전환 가능한지부터 검토할 것.
- GSC 쿼리 클러스터링 방법론(테마별 정규식 매칭 → 노출 합계/쿼리수 집계)이 유효했음 — 다음 세션에도 새 export 받으면 동일 방식으로 재실행해 신규 클러스터 출현 여부 확인.
- 남겨둔 후보: 최종비용보험(고경쟁 확정), 소상공인 사이버보험(고경쟁 확정), RV/모터홈보험 계산기(경쟁 예상보다 셈, 재검토 필요), "dog bite liability by state"류 주법 차이 콘텐츠(아직 경쟁강도 미확인, 우리 50-state 인프라와 결합하면 차별화 가능성 있음 — 다음 세션 후보).

## ✅ 이번 세션(7/20 1회차) 핵심 요약 — 다음 세션 필독
GSC Performance/Coverage export(2026-07-20 기준) + GA 애널리틱스(7/22~7/19... 실제로는 7/19 리포트, 6/22~7/19 기간) 분석 후 **"수익화(AdSense) 관점에서 우선순위 판단"** 지시에 따라 작업 범위를 재조정: 노출량이 극히 작은(0~4회) workers-comp 잔여 20개 주는 이번엔 보류하고, **노출 총량이 가장 큰 미개척 풀인 renters-insurance(51개 주 전체 FAQ 0개, 노출 총 1,479회)를 최우선으로 착수**. 정확한 근거: 카테고리별 노출 재집계 결과 blog(12,824) > workers-comp(3,344, 대부분 기존 FAQ 페이지가 차지) > tools(2,846) > business-insurance(2,508) > **renters-insurance(1,484, FAQ 0%)** 순.

**이번 세션 실행 내역:**
1. **business-insurance 잔여 15개 주 FAQ+스키마 신규 삽입**(노출 상위순: new-jersey45·montana42·michigan36·louisiana29·minnesota28·nebraska28·california23·tennessee22·virginia21·georgia19·utah18·south-carolina17·illinois16·missouri15·oregon15 — 남은 노출 441회 중 404회(92%) 커버). tennessee/missouri는 건설업 예외조항(5인 기준, 건설업은 1인)을 Q1에 반영. 잔여 13개 주(플로리다·미시시피·뉴멕시코·텍사스 등, 대부분 노출 0~10회)는 보류.
2. **workers-comp 잔여 21개 주 중 minnesota만 FAQ 삽입**(노출 143회로 잔여분 전체 166회 중 압도적 1위, 나머지 20개는 각 0~4회로 무의미한 수준 판단해 보류). 미네소타 규제기관명(Department of Labor and Industry, DLI, Workers' Compensation Division)은 웹서치로 확인.
3. **renters-insurance 51개 주 중 노출 상위 20개 신규 FAQ+스키마 삽입**(louisiana206·georgia165·oklahoma61·oregon58·arizona57·new-jersey57·arkansas54·colorado50·wisconsin40·california36·kentucky34·hawaii33·alabama32·pennsylvania31·iowa30·north-dakota27·rhode-island27·missouri26·washington26·illinois25 — 노출 총 1,479회 중 1,075회(73%) 커버). FAQ 4문항 패턴: 법정의무 여부(전주 공통 "No, but landlords may require")/평균비용(주별 databox 재사용)/신용점수 기반 요율 허용여부(Oregon·California·Hawaii는 금지주라 Q3 답변 분기)/주별 최대 리스크요인(허리케인/토네이도/우박/산불/도심절도/저위험/복합/재조달비용 등 8개 패턴별 문구 차별화). 잔여 31개 주는 노출 낮아 보류.
4. **blog/does-car-insurance-cover-ev-battery.html FAQ+스키마 신규 삽입**(노출 11→34로 성장 확인, 기존 본문 내용만 재사용해 FAQ 5개 구성 — 새 사실 없음).
5. **신규 툴: tools/emr-calculator.html (EMR/경험수정요율 계산기)** — GSC에서 "experience modification factor south carolina workers comp" 쿼리가 순위 13.19(노출16)로 이례적으로 양호한 것을 발견 → South Carolina workers-comp 페이지의 기존 EMR 설명 콘텐츠가 원인으로 추정 → 웹서치로 경쟁강도 확인(workerscompcodes.com/everycalculators.com/occupros.com 등 기존 EMR 계산기 존재하는 중간 경쟁, 단 우리 사이트처럼 51개 주 workers-comp+business-insurance 페이지와 자연스럽게 상호링크 가능한 곳은 없음 — 진행 결정). 계산 로직: 3년 합산 payroll/incurred losses 입력 → 업종별 expected loss rate(tools/workers-comp.html의 기존 industryRates 객체 그대로 재사용, 사이트 내 일관성 유지) → EMR = 실제손실/기대손실 단순화 공식. **실제 NCCI 공식(primary/excess 분리, ballast, credibility weighting)과 다른 단순화 추정치임을 본문+디스클레이머에 명시** — 과장 없이 "간이 추정 도구"로 포지셔닝. node로 4개 케이스(루핑/사무직/건설/음식점) 계산 검증, 결과 EMR 범위(0.6~1.5대) 업계 통상 범위와 합치 확인. tools/workers-comp.html·states/workers-comp/south-carolina.html에 상호링크(사이드바+본문) 추가.
6. **체크리스트**: tools/index.html(EMR 카드 추가)·index.html(EMR New뱃지 추가)·sitemap.xml(436 URL, XML 검증 완료)·llms.txt 전부 반영.
7. **검증**: 사이트 전체 437개 파일, ld+json 569개 블록 전수 파싱 통과(실패 0), div open/close 전체 파일 불일치 0건, 내부링크 전수 스캔 결과 실제 깨진 링크 0건(JS 템플릿 리터럴 오탐 1건 제외).

**변경/신규 파일 총 44개**: business-insurance 15 + renters-insurance 20 + workers-comp(minnesota) 1 + workers-comp(south-carolina, EMR 링크만) 1 + blog 1 + 신규 tools/emr-calculator.html 1 + tools/workers-comp.html(EMR 상호링크) 1 + tools/index.html + index.html + sitemap.xml + llms.txt.

**다음 세션 우선순위 (수익화 관점 재확인 필요)**:
- **renters-insurance 잔여 31개 주** — 이번에 다룬 20개 다음으로 노출 큰 순서(virginia10·florida15·hawaii33은 이미 포함 재확인 필요·massachusetts23·kansas5 등 나머지는 대부분 5~24회 수준, 대량 노출 폭발은 없음). 노출 총량 관점에서 우선순위는 이번 세션으로 대부분(73%) 소진했으므로, 다음엔 완결 목적이 아니라면 후순위 가능.
- **workers-comp 잔여 20개 주(minnesota 제외)** — 전부 노출 0~4회로 여전히 낮음. 카테고리 "완결"이 목적이 아니라면 다음 GSC export에서 노출이 실제로 오르는지 먼저 확인 후 착수 여부 결정 권장.
- **business-insurance 잔여 13개 주** — florida/mississippi/new-mexico/texas는 노출 0, 나머지(arkansas11·nevada10·new-york9·massachusetts8·arizona7·hawaii6·pennsylvania6·oklahoma4·colorado3·connecticut3)도 낮음. 후순위.
- **tools/emr-calculator.html 색인/노출 여부 다음 export에서 필수 확인** — 신규 콘텐츠 검증 포인트.
- **states/life-insurance 다크호스**: 노출 24→28로 사실상 정체(4회 증가). 순위는 여전히 3~11위권 우수하나 표본이 너무 작아 이번에도 보류 판단 유지. 다음 export에서 노출이 20~30회대로 늘어나면 그때 FAQ 보강 착수 권장.
- **클릭 정체 재확인**: 3개월 누적 클릭이 11→11→11로 3세션 연속 동일. 콘텐츠량 증가에도 불구하고 클릭 전환은 사이트 평균 순위(50~90위대)가 구조적 병목 — 이는 콘텐츠 문제가 아니라 도메인 신뢰도/시간 누적 문제로 판단, 계속 롱테일 전략 유지하며 인내심 있게 지켜볼 것. (life-insurance-after-colon-cancer 2클릭, mesothelioma/lymphoma/gig-workers/boat/sr22/ev-insurance/freelancer/missouri-workers-comp 각 1클릭 등 소규모 실클릭은 꾸준히 발생 중 — 전략 자체는 작동하고 있음)

## ✅ 이번 세션(7/19) 핵심 요약 — 다음 세션 필독
GSC 데이터(Coverage + Performance, 3개월 누적) 분석 후 3라운드 진행: ①신규 1건(우울증/불안 블로그)+보강 29페이지 ②신규 2건(비만 블로그로 조건별 시리즈 완결, 모바일홈보험 툴) ③신규 3건(결혼식보험 툴, 귀중품보험 툴, 면허정지 자동차보험 블로그). "공격적으로 진행" 방침 계속 유지 — 되묻지 않고 바로 실행. 사용자가 세션 중 "롱테일 키워드 선점" 목적으로 신규 콘텐츠를 계속 추가 지시했고, **매번 착수 전 웹서치로 경쟁강도부터 확인 → 고경쟁이면 억지로 밀어붙이지 않고 롱테일 앵글로 전환하거나 후순위로 미루는 패턴을 이번 세션에 확립**(사고후/과속딱지 자동차보험 → 면허정지 롱테일로 전환한 사례가 대표적).

**핵심 발견 4가지:**
1. **states/life-insurance 카테고리가 새로운 다크호스** — FAQ가 51개 전부 없는데도 개별 페이지 순위가 3~11위(!)까지 나오는 곳이 다수 확인됨 (tools/life-insurance.html도 순위 3). 다만 노출 자체가 아직 총 24회로 극히 작아서(카테고리 중 최저) 표본이 작음 — 진짜 트래픽으로 이어지는지는 다음 export에서 재확인 필요. **다음 세션 최우선 후보로 남겨둠** (노출이 작아 이번엔 workers-comp/business-insurance보다 우선순위 낮춤).
2. **workers-comp·business-insurance state 카테고리가 여전히 최대 기회 영역** — 노출은 크지만(각각 2,857 / 2,080회) FAQ 미적용 페이지가 다수 남아있었음. 이번 세션에 workers-comp 16개 주, business-insurance 12개 주에 FAQ+스키마 일괄 삽입 완료 (아래 상세 참고).
3. **"car insurance calc" 쿼리가 순위 4위(!)로 tools/car-insurance.html에서 확인됨** — 노출 18회로 표본은 작지만 페이지1 상단. 타이틀/메타는 이미 최적화되어 있어 추가 조치 없음, 그냥 긍정 신호로만 기록.
4. **missouri workers-comp가 FAQ 없이도 실클릭 1회(CTR 25%, 순위 23)** 기록 중이었음 — FAQ 미적용 페이지 중 가장 강한 실성과 신호라 이번 배치에 포함해 우선 보강.

**신규 콘텐츠 갭 발견:** 쿼리 전수 스캔 중 "kentucky hair salon insurance"(17회 노출) 등 업종 특화(미용실) 보험 쿼리 3개 주에서 확인 — 아직 볼륨이 작아 별도 페이지 대신 켄터키 business-insurance 페이지에 FAQ 1문항으로 대응. 볼륨 늘면 전용 페이지 검토.

**Coverage export는 이번에도 데이터 변화 없음** (여전히 동일한 30건: NOINDEX 2, 크롤링됨-미색인 5, 대체페이지 1, 발견됨-미색인 22) — 리포팅 지연 지속 중, 색인 반영 확인은 다음 export 대기.

**트래픽**: 클릭 11→11 (변화 없음), 노출 20,473→22,228 (+1,755). 클릭이 정체된 건 우려할 수준은 아님 — 전체 사이트 평균 순위가 대부분 50~90위대(페이지 5~9)라 클릭 자체가 통계적으로 드문 구간, 노출 증가는 색인/크롤링이 계속 확장되고 있다는 신호로 해석.

## ✅ 공격적 확장 모드 실행 완료 (7/16) — 계속 유지
7/15에 지시된 "공격적으로 신규/보강 둘 다 진행" 방침을 7/16 세션에서 실제 실행함 (아래 "이번 세션(7/16)" 항목 참고). 이 방침은 계속 유효 — 다음 세션도 되묻지 말고 중복확인+경쟁강도 확인만 거쳐서 여러 건씩 진행할 것.

## 사이트 기본
- GitHub Pages 정적 HTML, 영어권 글로벌 타겟
- 레포: `canghun13/myinsurancecalc-`
- GA: `G-TB2KNRH23W` / 애드센스: `pub-5592663499707350` (승인 재검토 대기 중)
- **작업 방식**: 사용자가 매 세션 GitHub Personal Access Token을 채팅으로 제공 → Claude가 레포 클론/pull → 직접 커밋+푸시. **더 이상 zip 전달 방식 아님.** 작업 끝나면 사용자가 토큰 revoke.
- 로컬 작업 경로: `/home/claude/work/repo` (컨테이너 리셋되면 새 세션에서 처음부터 클론 필요)

## 콘텐츠 규모 (2026-07-19 세션 종료 기준)
- 블로그 45개 / 툴 31개 (7/20 2회차: non-owner-sr22 블로그 1건 + critical-illness-insurance·teen-driver-insurance 툴 2건 신규)
- **States 카테고리 7개 × 50페이지 = 350페이지**: car-insurance, health-insurance, home-insurance, life-insurance, workers-comp, renters-insurance, business-insurance
- sitemap.xml 총 435개 URL (XML 유효성 검증 완료)
- 총 400페이지 이상
- **State FAQ 적용 현황(7/20 기준)**: workers-comp 31/51(잔여 20개, 전부 저노출), business-insurance 37/51(잔여 14개, 대부분 저노출), **renters-insurance 20/51(잔여 31개, 이번 세션 노출 상위 20개 완료)**, car/health/home/life-insurance 각 0~1/51 — 잔여는 대부분 노출 낮은 주라 다음 export에서 노출 증가 확인 후 착수 권장.

## 색인 현황
- **7/19 Coverage export 확인 — 이번에도 데이터 변화 없음(리포팅 지연 지속)**: 이슈 구성 7/15~7/16과 완전 동일(NOINDEX 2, 크롤링됨-미색인 5, 대체페이지 1, 발견됨-미색인 22). 7/15~7/16에 수정/보강한 내용(깨진 링크, FAQ 18페이지, 신규 3건)의 색인 반영은 여전히 미확인 — 리포팅 지연이 예상보다 길어지는 중, 계속 다음 export 대기.
- 트래픽: 클릭 11→11 (변화 없음), 노출 20,473→22,228 (+1,755, 3개월 누적). 클릭 정체는 우려 신호라기보다 사이트 평균 순위가 여전히 50~90위대(페이지 5~9)인 게 근본 원인 — 노출은 계속 늘고 있어 색인/크롤링 확장은 정상 진행 중으로 판단.
- **7/19 새로 확인된 순위 신호**: states/life-insurance 카테고리 다수 페이지가 FAQ 없이도 순위 3~11위 기록 (tools/life-insurance.html도 순위 3) — 다만 노출 절대량이 카테고리 중 가장 작음(총 24회)이라 표본 노이즈 가능성 있음, 다음 export에서 노출량이 늘어나는지가 진짜 신호인지 판별하는 기준. missouri workers-comp는 FAQ 없이 이미 실클릭 1회(CTR 25%, 순위 23)를 내고 있어 이번 세션 보강 대상에 우선 포함.
- **다음 확인 시점**: "발견됨-미색인" 22건 감소 여부, 이번 세션 FAQ 추가한 workers-comp 16곳/business-insurance 12곳의 순위 변화, states/life-insurance 카테고리 노출량이 실제로 늘고 있는지(다크호스 가설 검증), 신규 depression-anxiety 글 색인 여부.

## 신규 콘텐츠 방침 — 전면 해제 상태 (7/16부터 유지)
- 모라토리엄 완전 해제됨. 신규 블로그/툴 자유롭게 진행 가능. 대량 state 카테고리 신규 생성(51개 일괄)만 사용자 확인 후 진행 권장, 나머지는 바로 실행.
- **7/19 세션에 실행한 신규 콘텐츠 (총 2건, 사용자가 세션 중 "롱테일 키워드 선점" 목적으로 추가 지시)**:
  - 조건별 시리즈 5번째(`life-insurance-with-depression-anxiety.html`) — 위에 상세.
  - 조건별 시리즈 6번째이자 **마지막**(`life-insurance-with-obesity.html`) — 웹서치로 BMI/build chart 등급 기준, GLP-1(오젬픽/위고비) 처방 목적별 언더라이팅 처리(체중감량 단독 vs 당뇨병 처방) 조사 반영. 시리즈 5개 기존 글과 양방향 크로스링크. **이걸로 조건별 생명보험 시리즈(당뇨병→심장질환→고혈압→수면무호흡증→우울증/불안→비만) 완결.**
  - 니치 툴 후보 중 첫 착수(`tools/mobile-home-insurance.html`) — 모바일/제조주택보험 계산기. 웹서치로 경쟁강도 확인(insure.com/moneygeek/blakeinsurancegroup 등 기존 계산기 존재, 중간 경쟁)했지만 실제 계산 로직에 쓸 수 있는 구체적 데이터(HUD 코드 1976년 기준, 앵커링/타이다운 시스템 영향, 윈드존 I/II/III 차등, ACV vs replacement cost 구분)가 풍부해 진행 결정. node로 계산 공식 검증(평균 케이스 $1,052/yr로 전국 평균 $700-1,500 범위 내).
- **니치 업종 보험 갭(작은 볼륨, 전용 페이지 대신 기존 페이지에 FAQ로 대응)**: "kentucky hair salon insurance"류 쿼리 확인 → 별도 페이지 대신 states/business-insurance/kentucky.html에 FAQ 1문항 추가로 대응(볼륨 26회로 아직 전용 페이지 정당화 안 됨).
- **7/19 세션 3번째 라운드 (사용자가 "할 수 있는 대로 진행" 지시, 신규 2개 + 블로그 1개 추가)**:
  - `tools/wedding-insurance.html` — 웹서치로 경쟁강도 확인(howmuchcover/calcbee 등 기존 계산기 있는 중간 경쟁이지만 실제 공식 데이터 확보돼있어 진행). 게스트수×장소유형+주류여부 기반 배상책임 + 예산×1.5% 취소보장 공식, node로 CalcBee 공개 공식과 교차검증($748 일치 확인).
  - `tools/valuables-insurance.html` — 웹서치 결과 상위 노출 다수가 stacker.com발 저품질 신디케이션 기사(여러 지역언론에 동일 기사 반복 게재)로 확인되어 실질 경쟁은 낮다고 판단, 진행. 감정가의 0.5~3%(평균 1.5%) 공식, 보관방식/커버리지타입(scheduled vs blanket) 반영.
  - `blog/car-insurance-after-license-suspension.html` — 상세 내용 위 "고위험 운전자 시리즈" 섹션 참고.
  - 소상공인 사이버보험/중대질병보험은 경쟁강도만 확인하고 이번엔 보류(사이버보험은 고경쟁 확정, 중대질병보험은 중간 경쟁이라 다음 세션 후보로 유지).
- **다음 후보**: 조건별 시리즈는 완결됐으니 이후엔 새 카테고리 검토 필요. 고위험 운전자 시리즈 — "신규 10대 운전자 보험" 경쟁강도 미확인, 다음 세션에 확인 권장. 니치 툴 잔여 3개 — 최종비용보험(고경쟁, 후순위), 소상공인 사이버보험(고경쟁, 후순위), 중대질병보험(중간 경쟁, 시도해볼만함).
- **미용실 보험처럼 업종 특화 니치가 GSC에 추가로 뜨는지 매 세션 확인할 것** — 볼륨이 쌓이면(주별 20~30회 이상) business-insurance 허브에 업종별 서브섹션 신설도 검토 가능.

## 운영 방식 변경 (2026-07-11부터)
- **"자주 업데이트" 체제로 전환**: 기존엔 주간 세션(블로그3+툴1) 단위였는데, 이제는 필요할 때마다 자주 짧게 업데이트하는 방식.
- **주간작업과의 차이**: 애널리틱스(GA)는 주간 세션에서만 확인. 평소 업데이트는 GSC 데이터(Performance + Coverage export) 위주로 진행.
- **GSC 데이터 받는 방식**: 사용자가 GSC "내보내기" 기능으로 zip 파일(Performance-on-Search, Coverage) 업로드하거나, 스크린샷(검색어 수 탭)으로 제공. zip은 `unzip`으로 풀면 `차트.csv`, `검색어 수.csv`, `페이지.csv`, `국가.csv`, `기기.csv`, `필터.csv` 등 CSV 다수 포함됨 (한글 컬럼명: 클릭수/노출/게재 순위/인기 검색어/인기 페이지).
- **GSC 프라이버시 필터링 주의**: 쿼리 리포트(검색어 수.csv) 개별 클릭수 합계가 0이어도, 페이지 리포트(페이지.csv) 합계엔 실제 클릭이 잡힐 수 있음 (구글이 저볼륨 쿼리는 익명화). 오류 아니니 당황하지 말 것.

## 확정된 결정 사항 (재검토 완료, 다시 논의할 필요 없음)
- **백링크: 사용자가 별도 채널(다른 사이트 70~90개)로 직접 충분히 확보 중 — Claude/이 세션 작업 범위 아님. 앞으로 백링크 관련 제안·언급 금지.**
- **E-E-A-T 저자/신뢰 신호: "MyInsuranceCalc Team" 조직명으로 통일, 실명·자격증·리뷰어(reviewedBy) 없음 — 없는 자격을 지어내지 않음. (7/15 작업 참고)**
  - **⚠️ 중요 — 오해 방지용 정정 (7/15)**: E-E-A-T author schema는 순위를 끌어올리는 주역이 아니라 "스팸/가짜 사이트가 아니다"를 확인해주는 보조 신호일 뿐. 실제 순위를 결정하는 핵심은 **롱테일/저경쟁 키워드 선택**(예: "car insurance" 같은 범용 키워드 난이도 80-90은 절대 안 건드리고, "life insurance after dui"·"life insurance for pilots"·주별 조합 같은 롱테일만 공략하는 기존 전략). 앞으로 E-E-A-T/스키마 작업을 "이걸 하면 순위가 오른다"는 식으로 제안하지 말 것 — 리스크 관리 차원으로만 언급.
- **PDF 다운로드 기능: 안 함**
- **renters-insurance by state (51페이지): 완료** (7/9경)
- **business-insurance by state (51페이지): 완료** — 소상공인 특화 앵글(주별 workers' comp 고용인원 기준, 독점주 4곳 ND/OH/WA/WY, 텍사스 옵트인 등 실제 규정 차별화)로 진행
- **용어사전(Glossary): 조건부 보류 유지** — thin content 우려, 사이트 신뢰도 더 쌓인 뒤 재검토
- **mywellnesscalc.com(건강/웰니스 계산기 사이트)과 교차 내부링크 작업 진행 중**:
  - mywellnesscalc.com → myinsurancecalc.com: bmi-calculator→life-insurance.html, body-fat-calculator→long-term-care-insurance.html (mywellnesscalc 쪽에서 이미 완료)
  - myinsurancecalc.com → mywellnesscalc.com: **완료** — tools/life-insurance.html, tools/long-term-care-insurance.html 사이드바에 각각 "Health & Wellness" 박스 추가하여 역링크 완료 (양방향 2쌍 완성)
  - 추가 교차링크 요청 오면 동일 패턴(`sidebar-box`, `target="_blank" rel="noopener"`)으로 진행

## 신규 콘텐츠 후보 리스트 (진행 중 — 자유롭게 이어서 진행)
### 조건별 생명보험 시리즈 (cancer 시리즈 패턴 복제) — ✅ 완결 (7/19)
- 완료: 당뇨병 → 심장질환 → 고혈압 → 수면무호흡증 → 우울증/불안 → **비만(7/19 완료, 시리즈 마지막)**
- 6개 전부 완료, 상호링크 그물망 완성. 이후 신규는 다른 카테고리에서 검토.

### 고위험 운전자 시리즈 (DUI 패턴 복제) — 방향 수정됨 (7/19)
- **완료**: `car-insurance-after-license-suspension.html` (7/19) — 원래 후보였던 "사고 후 자동차보험"/"과속딱지 후 자동차보험"은 웹서치 결과 Forbes Advisor·ValuePenguin·The Zebra·WalletHub·Experian 등 대형 금융 미디어가 이미 정교한 주별 데이터(Quadrant Information Services 소스)로 장악한 고경쟁 헤드 키워드로 확인됨 → 대신 "면허정지 후 재개(SR-22 재발급 절차)" 롱테일 앵글로 전환. 이 쪽은 검색결과가 주로 DMV 공식페이지/로펌 블로그/소형 보험대리점이라 경쟁이 훨씬 약하고, 기존 `tools/sr22-insurance.html`·`blog/life-insurance-after-dui.html`과 자연스러운 내부링크 시너지도 있어 우선 진행.
- **남은 후보(순서 조정 필요)**: "신규 10대 운전자 보험"은 아직 미확인 — 다음 세션에 경쟁강도 확인 권장. "사고 후"/"과속딱지 후"는 헤드키워드 직접공략 대신 우리 사이트에 이미 있는 주별(state) 자동차보험 페이지들과 결합한 세부 롱테일(예: "[state] 사고 후 자동차보험 평균 인상률" 같은 state+이벤트 조합)로 접근하면 승산 있을 수 있음 — 착수 전 반드시 재검토.

### 니치 툴 후보
- 완료: GAP보험 계산기, 임대인보험 계산기, 콘도(HO-6)보험 계산기, 모바일/제조주택보험 계산기, **결혼식보험 계산기(7/19 완료)**, **귀중품/보석보험 계산기(7/19 완료)**
- 남은 후보: 최종비용보험(⚠️ 고경쟁 확인, 후순위), 소상공인 사이버보험(⚠️ 7/19 웹서치로 고경쟁 확인 — Insureon/MoneyGeek/Zogby 등 대형 B2B 리드젠 업체 다수 장악, 후순위 권장), 중대질병보험(⚠️ 7/19 웹서치로 중~고경쟁 확인 — RBC/Sun Life/iA 등은 캐나다向이라 직접경쟁 아니지만 blakeinsurancegroup/growcalculators 등 US향 경쟁자 존재, 착수 시 중간 우선순위)

### 기타 신규 (GSC 데이터 기반 발견)
- 완료: Uber/Lyft 보험 설명 전용 글(7/16) — GSC에 "how does uber insurance work" 114회 노출·순위 90.7위로 뜨는데 기존 gig-workers 글이 이 쿼리에 제대로 안 맞는 것 확인, 전용 글로 분리

### state 후보 (신규 생성은 완료, 현재는 기존 51페이지 FAQ 보강이 핵심 작업)
- 신규 생성 완료: renters-insurance, business-insurance (총 7개 카테고리, 각 51페이지)
- **FAQ 보강 잔여 현황(7/19 기준, 노출량 순 우선 처리 권장)**:
  - **workers-comp 잔여 21개 주**: alaska, arizona, arkansas, california, connecticut, delaware, florida, illinois, louisiana, minnesota, mississippi, new-hampshire, new-york, north-carolina, ohio, oklahoma, south-dakota, texas, vermont, washington, west-virginia (washington은 독점주라 FAQ 문구 분기 필요)
  - **business-insurance 잔여 29개 주**: arizona, arkansas, california, colorado, connecticut, florida, georgia, hawaii, illinois, louisiana, massachusetts, michigan, minnesota, mississippi, missouri, montana, nebraska, nevada, new-jersey, new-mexico, new-york, oklahoma, oregon, pennsylvania, south-carolina, tennessee, texas, utah, virginia
  - **renters-insurance 51개 전부 FAQ 없음** — 아직 손대지 않음, 노출 총 1,419회로 business-insurance보다 크므로 다음 세션 우선순위 후보
  - **car/health/home/life-insurance 4개 카테고리도 FAQ 거의 없음** — 노출 절대량은 작지만(life-insurance는 특히 순위가 이미 좋아 다크호스 가능성, 위 "핵심 발견" 참고), 다음 세션에 가볍게 훑어볼 가치 있음

## 콘텐츠 구조 표준 (2026-07 기준 최신 패턴)
- **FAQ + FAQPage 스키마가 신규 표준**. 새 블로그 글은 반드시 FAQ 3개 이상 + `<script type="application/ld+json">` FAQPage 스키마 포함.
- **오래된 글(FAQ 없음) 리스트 — 7/13 기준 업데이트**: 12개 중 GSC 노출 상위 5개는 **7/13 세션에 전부 완료** (`how-to-lower-car-insurance.html`, `insurance-for-college-students.html`, `freelancer-insurance-guide.html`, `renters-insurance-for-college-students.html`, `umbrella-insurance-explained.html`). 남은 7개는 노출 미미(3~11회)해서 보류 중, GSC에서 노출 늘면 재검토:
  - `disability-insurance-guide.html`(7), `does-car-insurance-cover-ev-battery.html`(11), `ev-insurance-cost.html`(8), `how-much-life-insurance-do-i-need.html`(8), `life-insurance-for-remote-workers.html`(4), `pet-insurance-worth-it.html`(3), `term-vs-whole-life-insurance.html`(5)
- **cancer 시리즈(허브 포함 20개 글)는 전부 FAQ+스키마 완료** (2026-07-11에 일괄 작업). thyroid-cancer는 사이트 최대 쿼리 클러스터라 FAQ 5개로 확장돼있음(비용/구매처 앵글 포함).
- FAQ 섹션 위치 규칙: `<h2>Frequently Asked Questions</h2>` → 3개 이상 `<h3>질문</h3><p>답변</p>` → **disclaimer 문단(있는 경우) 앞에** 배치. (한 번 순서 꼬였던 적 있으니 새로 만들 때 유의)
- 사이드바는 `<aside>` (클래스 없음) 안에 `<div class="sidebar-box">` 여러 개. **`article-sidebar`나 `sidebar-section` 같은 클래스는 CSS에 정의 안 돼있어서 스타일 깨짐 — 절대 쓰지 말 것.** (실제로 brain/mesothelioma/pancreatic-cancer 3개 글에서 이 버그 있었고 수정함)

## 최근 대규모 작업 이력 (참고용, 재작업 불필요)
1. **renters-insurance by state 51페이지**: Python 데이터셋 스크립트로 생성, 주별 실제 리스크 티어(허리케인/토네이도/화재 등) + 크레딧스코어 금지주 등 실제 조사 데이터 반영
2. **당뇨병/심장질환 블로그**: 조건별 시리즈, FAQ+스키마 포함, 실제 언더라이팅 기준(A1C, 테이블 등급, Type1/2 구분 등) 조사 반영
3. **GAP보험/임대인보험 계산기**: 실제 amortization 공식+감가상각 곡선(GAP), DP-3 등급 구조(임대인) 반영, node로 수치 검증 완료
4. **business-insurance by state 51페이지**: 주별 workers' comp 임계값(실제 규정 조사: AL 5명, GA 3명, KS 급여기준, TX 옵트인, ND/OH/WA/WY 독점주 등)
5. **cancer 시리즈 17개 FAQ+스키마 일괄 추가**: 각 암종별 실제 임상 기준(병기/등급/바이오마커) 반영해서 개별 작성. 자동화 스크립트 버그로 FAQ 중복삽입 발생했다가 즉시 발견/수정한 이력 있음 (재발 방지: 대량 삽입 스크립트는 `str.find` 인덱스 기반으로, regex round-trip replace는 지양)
6. **사이트 전체 버그 수정**: 깨진 링크 100개(`/tools/disability-insurance.html`→`disability.html`), 사이드바 CSS 클래스 3개 파일
7. **GSC 데이터 기반 정밀 보강**: thyroid-cancer FAQ 확장, nurses/truck-drivers/teachers FAQ 신규, pilots 헬리콥터/초경량기 문구, term-vs-whole 문구매칭, workers-comp/iowa 문구보강
8. **(7/13) GSC 노출 상위 5개 FAQ-less 페이지 보강**: `how-to-lower-car-insurance.html`(FAQ는 이미 있었음, FAQPage 스키마만 추가), `insurance-for-college-students.html`(FAQ 5개+스키마 신규), `freelancer-insurance-guide.html`(FAQ 5개+스키마 신규 + 기존 div 태그 불균형 버그 수정), `renters-insurance-for-college-students.html`(FAQ 5개+스키마 신규), `umbrella-insurance-explained.html`(FAQ 5개+스키마 신규). 전부 GSC 노출량 순으로 우선순위 선정(1278/738/410/198/126회). 모든 페이지 JSON-LD 파싱 검증 + div 밸런스 확인 완료. 텍스트 추가만 있는 파일들이라 렌더링 확인용 URL 링크는 생략 가능한 수준이지만 아래에 제공함.
9. **(7/15) GSC 노출 상위 페이지 중 FAQ 없는 3개 페이지 보강**: `tools/health-insurance-self-employed.html`(FAQ 5개+스키마 신규, 노출 234회·순위 42.78), `tools/term-vs-whole.html`(FAQ 5개+스키마 신규, 노출 94회·"term vs whole life insurance calculator" 쿼리 순위 15.19로 top10 임박), `states/business-insurance/maine.html`(FAQ 4개+스키마 신규, 노출 100회·순위 27.39). 셋 다 tools/states 카테고리라 FAQ가 표준 패턴이 아니었지만(tools 24개 중 1개, business-insurance state 51개 중 0개), 노출량 기준 상위이면서 FAQ 없는 페이지만 선별 적용. 이미 FAQ+스키마가 있는 thyroid-cancer/dui/truck-drivers/nurses 등은 추가 조치 없음(순위 20~40대 정체는 콘텐츠가 아니라 도메인 권위 문제로 재확인). 모든 페이지 JSON-LD 파싱 검증(`json.loads`) + div 밸런스 확인 완료.
10. **(7/15) E-E-A-T 저자 신호 사이트 전체 일괄 추가**: blog/states 전 페이지(388개) Article schema에 `"author": {"@type":"Organization","name":"MyInsuranceCalc Team","url":"https://myinsurancecalc.com/about.html"}` 필드 삽입 (Python으로 JSON 파싱→author 키 삽입→재직렬화, 454개 ld+json 블록 전수 `json.loads` 검증 통과, 파싱 실패 0건). `about.html`에도 Organization schema 신규 추가. 실명/자격증/리뷰어(reviewedBy)는 넣지 않음 — 없는 자격을 지어내는 건 오히려 리스크라고 판단, 조직명(Organization) 신호로 통일. 시각적 바이라인(페이지에 "By MyInsuranceCalc Team" 텍스트 노출)은 이번엔 스키마만 처리, 필요시 다음 세션에 템플릿 레벨로 검토.
11. **(7/15 후반) 미색인 원인 조사 + 기술적 버그 수정**: 사용자가 "미색인 페이지 이유가 있을 것" 지적 → 조사 결과 두 가지 실제 기술 문제 발견 및 수정.
    - **깨진 내부링크 100개 발견/수정**: `states/health-insurance/*.html`, `states/workers-comp/*.html` 전체(51개씩)에 존재하지 않는 `/blog/health-insurance-for-freelancers.html`로의 링크가 있었음(원래 그런 페이지가 만들어진 적 없음). 실제로 존재하는 `/tools/health-insurance-self-employed.html`로 전체 일괄 치환.
    - **div 태그 불균형 버그 4건 발견/수정**: `blog/pet-insurance-worth-it.html`, `blog/how-much-life-insurance-do-i-need.html`, `tools/ev-insurance.html`에서 `</article>` 또는 다음 섹션 앞에 불필요한 `</div>` 하나가 더 있던 사전 존재 버그(이번 세션 작업과 무관, 이전부터 있던 문제) 3건 발견 수정 + 이번 세션 중 Claude가 직접 실수로 만든 `blog/life-insurance-with-diabetes.html` 중복 `</div>` 1건도 같은 스캔으로 발견 즉시 수정. Python으로 전체 사이트 div open/close 스택 트레이스 스캔 방법 사용(재사용 가능, 아래 작업 규칙 참고).
    - **미색인 의심 페이지(nevada workers-comp, new-york home-insurance) + 고노출·FAQ없음 페이지(utah/iowa workers-comp) 4곳에 FAQ 4개+스키마 추가**: workers-comp 카테고리는 51개 전체가 FAQ 0개였고, state 페이지 간 텍스트 유사도가 약 63%(nevada vs wyoming 비교)로 근접 중복 콘텐츠에 가까웠던 것도 확인 — 색인 지연의 개연성 있는 원인으로 판단, 우선 고노출/미색인 의심 4곳부터 차별화 콘텐츠 보강.
    - **전체 사이트 최종 검증**: ld+json 463개 블록 전수 파싱 통과, div open/close 불일치 0건으로 마무리.
12. **(7/15 후반) 신규 콘텐츠 재개 — 고혈압 생명보험 시리즈 3번째 글 작성**: `blog/life-insurance-with-high-blood-pressure.html` 신규 작성(당뇨병/심장질환과 동일 템플릿, FAQ 5개+스키마 포함). 웹 검색으로 실제 언더라이팅 기준 조사(Stage 1: 130-139/80-89, Stage 2: 140+/90+, table rating 2-4 등). 당뇨병/심장질환 페이지에 양방향 크로스링크 추가(본문+사이드바), `blog/index.html`·`index.html`(홈페이지 최신글 3개 갱신, mesothelioma를 밀어내고 신규 추가)·`sitemap.xml`(XML 유효성 검증 완료)·`llms.txt` 전부 반영.
13. **(7/16) 공격적 확장 모드 실행 — 신규 3건 + 보강 18페이지**:
    - **신규 블로그 2건**: `life-insurance-with-sleep-apnea.html`(조건별 시리즈 4번째, 웹 검색으로 AHI 등급·CPAP 순응도·table rating 기준 조사 반영, 당뇨병/심장질환/고혈압과 양방향 크로스링크), `how-does-uber-insurance-work.html`(GSC에서 발견한 실제 키워드 갭 — "how does uber insurance work" 114회 노출·순위 90.7인데 기존 gig-workers 글이 안 맞음 확인 → Period 1/2/3 비교표 중심의 전용 글로 분리, gig-workers 글과 상호링크).
    - **신규 툴 1건**: `tools/condo-insurance.html`(HO-6 콘도보험 계산기) — bare-walls vs all-in 마스터 정책 차이, loss assessment 갭 등 실제 조사 반영. 계산 로직은 Insure.com 전국 평균($795/yr, $60K 개인재산, $1000 공제금) 기준으로 노드로 보정·검증 완료.
    - **보강 18페이지**: workers-comp 10개 주(nebraska/indiana/kansas/south-carolina/kentucky/north-dakota/montana/tennessee/new-jersey/wisconsin — GSC 노출 상위인데 FAQ 없던 주들, 파이썬 스크립트로 주별 실제 데이터(임계값/요율/규제기관) 반영해 일괄 삽입) + business-insurance 8개 주(indiana/delaware/vermont/washington/wyoming/idaho/west-virginia/kentucky — 마찬가지로 GSC 노출 상위·FAQ 없음, washington/wyoming은 독점주라는 사실 반영해 FAQ 문구 분기 처리).
    - **검증**: 사이트 전체 ld+json 487개 블록 파싱 통과, div 밸런스 재검사 중 크로스링크 편집 과정에서 실수로 생긴 중복 `</div>` 2건(heart-disease, high-blood-pressure) 발견 즉시 수정 → 최종 div 불일치 0건.
    - **모든 신규 콘텐츠 체크리스트 완료**: blog/index.html·tools/index.html·index.html(홈페이지 최신글 3개+최신툴 New뱃지 이동)·sitemap.xml(428 URL, XML 검증)·llms.txt 전부 반영.
14. **(7/19) GSC 데이터 기반 대규모 FAQ 보강 + 신규 1건**:
    - **workers-comp 16개 주 FAQ+스키마 신규 삽입**: colorado, maine, alabama, virginia, pennsylvania, georgia, rhode-island, oregon, hawaii, massachusetts, idaho, wyoming, maryland, michigan, missouri, new-mexico. 각 주 페이지에 이미 존재하던 데이터박스 수치(threshold/rate/market type)와 본문 규제기관명을 파이썬으로 추출해 FAQ 4문항(의무여부/비용/규제기관/미가입 시 불이익)을 생성 — 새로운 사실을 지어내지 않고 기존 검증된 데이터만 재사용. wyoming은 독점주 문구 분기 처리. alabama 규제기관명(Department of Labor Workers' Compensation Division)은 웹서치로 확인 후 반영.
    - **business-insurance 12개 주 FAQ+스키마 신규 삽입**: north-carolina, alaska, kansas, new-hampshire, north-dakota, south-dakota, rhode-island, iowa, ohio, maryland, alabama, wisconsin. 동일 방식(기존 데이터박스 값 재사용)으로 FAQ 4문항(workers' comp 의무/비용/GL 의무여부/LLC 오너 처리) 생성. kansas는 급여 기준($20,000/년) threshold라 문구 별도 처리, north-dakota/ohio는 독점주 문구 반영.
    - **states/business-insurance/kentucky.html에 미용실 보험 FAQ 1문항 추가**: GSC에서 "kentucky hair salon insurance"(17회 노출) 쿼리 확인 → 웹서치로 실제 업계 관행(BOP+전문직배상책임+제품배상책임 3중 구조, workers' comp 1인 기준) 조사 후 반영. 볼륨이 작아(3개 주 합산 26회) 전용 페이지 대신 기존 페이지 보강으로 대응.
    - **신규 블로그 1건**: `blog/life-insurance-with-depression-anxiety.html` — 조건별 시리즈 5번째. 웹서치로 실제 언더라이팅 기준(진단 유형/중증도, 치료·투약 안정성, 입원 이력, 자살시도 이력, 일상기능 영향) 조사, FAQ 5개+스키마 포함, 시리즈 4개 기존 글(수면무호흡증/당뇨병/심장질환/고혈압)과 양방향 크로스링크(본문+사이드바 총 8개 삽입 지점).
    - **검증**: 사이트 전체 517개 ld+json 블록 전수 파싱 통과(실패 0), div open/close 밸런스 431개 파일 전체 불일치 0건, 신규/수정 파일 내부링크 전수 확인 결과 깨진 링크 0건.
    - **체크리스트 완료**: blog/index.html(신규 카드 추가)·index.html(홈페이지 최신글 3개 갱신, uber글을 밀어내고 신규 추가)·sitemap.xml(430 URL, XML 검증 완료)·llms.txt 전부 반영.
    - **변경 파일 총 38개** (workers-comp 16 + business-insurance 12 + kentucky 1 + 신규 블로그 1 + 크로스링크 4 + blog/index.html + index.html + sitemap.xml + llms.txt).
15. **(7/19 후반) 사용자 추가 지시 — 신규 블로그 1건 + 신규 툴 1건 ("롱테일 키워드 선점" 목적)**:
    - **신규 블로그**: `blog/life-insurance-with-obesity.html` — 조건별 시리즈 6번째이자 마지막 편. 웹서치로 BMI/carrier build chart 등급별 기준(25-29.9 과체중, 30+ 비만, 40+ 구간별 인수 가능성), GLP-1 계열 약물(오젬픽/위고비) 처방 목적에 따른 언더라이팅 분기(체중감량 단독 처방 vs 당뇨병 처방 시 규정 다름, 최근 12개월 이내 시작 시 체중 평균화 관행) 조사 반영. 기존 시리즈 5개 글(우울증불안/당뇨병/심장질환/고혈압/수면무호흡증) 전부와 양방향 크로스링크(총 10개 삽입 지점: 본문+사이드바 5쌍).
    - **신규 툴**: `tools/mobile-home-insurance.html` — 모바일/제조주택보험 계산기. 착수 전 웹서치로 경쟁강도 확인(insure.com/moneygeek/blakeinsurancegroup 등 기존 계산기 존재하는 중간 경쟁) 및 실제 차별화 데이터 확보(HUD 코드 1976.6.15 기준일, 이전/이후 구분에 따른 인수 가능성·ACV vs replacement cost, HUD 윈드존 I/II/III 등급, 앵커링/타이다운 시스템 상태가 요율에 미치는 영향, 파크 임대 부지 vs 자가 토지 구분). 계산 로직(연식/앵커링/윈드존/토지상태/공제금 6개 변수 승수 조합)을 node로 케이스별 검증 — 평균 케이스 $1,052/yr(전국 평균 $700-1,500 범위 내), 최악 케이스(구형·파크·구형앵커·고위험) $2,175/yr, 최선 케이스 $945/yr로 전부 합리적 범위 확인.
    - **체크리스트 완료**: blog/index.html·tools/index.html·index.html(홈페이지 최신글 3개 + 최신툴 New뱃지 콘도→모바일홈으로 이동)·sitemap.xml(432 URL, XML 검증)·llms.txt 전부 반영.
    - **검증**: 사이트 전체 522개 ld+json 블록 전수 파싱 통과(실패 0), div/ul 밸런스 433개 파일 전체 불일치 0건, 내부링크 전수 스캔 깨진 링크 0건.
    - **조건별 생명보험 시리즈 공식 완결**: 당뇨병→심장질환→고혈압→수면무호흡증→우울증/불안→비만, 총 6편 + 상호링크 그물망 완성. 다음 신규는 고위험 운전자 시리즈(DUI 패턴) 또는 니치 툴 잔여 4개 중에서 검토.
16. **(7/19 세션 3번째 라운드) 사용자 추가 지시 — "확인해보고 진행, 블로그도 경쟁 세면 롱테일로" — 신규 툴 2건 + 블로그 1건**:
    - **웹서치 경쟁강도 스캔 4건**: 모바일홈(이미 확인됨, 재확인 불필요) 외 결혼식보험/귀중품보험/소상공인 사이버보험/중대질병보험 4개 니치 툴 후보 전수 조사. 결과: 결혼식보험(중간 경쟁, 진행), 귀중품보험(대부분 stacker.com 저품질 신디케이션 기사라 실질 저경쟁, 진행), 사이버보험(Insureon/MoneyGeek/Zogby 등 대형 B2B 리드젠 업체 다수 — 고경쟁, 보류), 중대질병보험(RBC/Sun Life 등은 캐나다향이라 직접경쟁 아니지만 US향 경쟁자 일부 존재 — 중간 경쟁, 보류).
    - **블로그 쪽도 동일하게 경쟁 확인**: 원래 계획이던 "사고 후"/"과속딱지 후 자동차보험"은 Forbes Advisor·ValuePenguin·The Zebra·WalletHub·Experian 등 대형 금융미디어가 주별 정밀 데이터로 이미 장악한 고경쟁 헤드키워드로 확인 → 그대로 밀어붙이지 않고 "면허정지 후 재개(SR-22)" 롱테일 앵글로 전환 결정(경쟁이 DMV 공식페이지·로펌블로그·소형 대리점 위주라 훨씬 약함, 기존 SR-22 툴/DUI 블로그와 내부링크 시너지도 있음).
    - **신규 툴 A**: `tools/wedding-insurance.html` — 게스트수×장소유형(실내/야외/데스티네이션)×주류여부 배상책임 공식 + 예산×1.5% 취소보장 공식. node로 공개된 CalcBee 계산 예시와 교차검증(동일 조건 $748 vs $748 일치 확인).
    - **신규 툴 B**: `tools/valuables-insurance.html` — 감정가 기준 0.5~3%(중간값 1.5%) 연간요율, 품목유형(보석/미술품/전자제품/악기)·보관방식(착용 vs 금고)·커버리지타입(scheduled vs blanket) 승수 반영. node로 케이스 검증($10K 반지 착용 시 월 $13.75, 소스 데이터 $4~$25/월 범위 내).
    - **신규 블로그**: `blog/car-insurance-after-license-suspension.html` — SR-22 촉발 사유, 재개 절차 5단계, 논오너 SR-22, 주별 재개수수료 변동폭(예시로 텍사스 $100/미주리 $20/일리노이 최대 $500 등 실제 주정부 자료 조사 반영), SR-22 전환 시 커버리지 공백 주의사항. `tools/sr22-insurance.html`·`blog/life-insurance-after-dui.html` 양방향 크로스링크 추가.
    - **체크리스트 완료**: blog/index.html·tools/index.html·index.html(홈페이지 최신글/최신툴 New뱃지 이동)·sitemap.xml(435 URL, XML 검증)·llms.txt 전부 반영.
    - **검증**: 사이트 전체 530개 ld+json 블록 전수 파싱 통과(실패 0), div/ul 밸런스 436개 파일 전체 불일치 0건, 내부링크 전수 스캔 깨진 링크 0건.

## 작업 규칙 (변동 없음 + 추가)
- 블로그/툴 추가 시 체크리스트 필수: `blog/index.html` 또는 `tools/index.html` 카드 추가, 메인 `index.html`(최신글/최신툴 섹션 — "New" 배지는 최신 것 하나로 이동) 반영, `sitemap.xml` 추가(XML 유효성 `python3 -c "import xml.dom.minidom as m; m.parse('sitemap.xml')"`로 검증), `llms.txt` 반영
- 시리즈 콘텐츠는 기존 글 사이드바 + 허브 페이지 동시 업데이트 (상호링크)
- 파일 전달: **git commit + push 직접** (zip 아님). 커밋 메시지에 어떤 파일을 왜 수정했는지 남길 것
- 콘텐츠 800단어 이상, 수치는 estimated/typically 표현, 면책 조항 필수
- **품질 최우선 원칙 (사용자 명시)**: "가치없는 콘텐츠 절대 안 됨" — state 페이지 등 대량 생성 시 실제 조사한 차별화 데이터 필수, 단순 템플릿 복붙 금지
- 트래픽 판단 기준: Organic Search만 (Direct 무의미)
- state 페이지처럼 검증된 템플릿 복제 작업은 한 번에 몰아서 진행 가능
- **JSON-LD 스키마 수정/추가할 때마다 반드시 Python으로 파싱 검증**: `re.findall`로 스키마 블록 추출 후 `json.loads`로 유효성 확인
- **대량 자동화 스크립트 작업 후에는 div/script 태그 밸런스 카운트 확인** (`grep -o "<div" | wc -l` vs `</div>`)
- **화면 렌더링 확인은 Claude가 못 함 — 구조 변경(새 섹션, 스키마, CSS 클래스 등) 있는 파일은 반드시 실제 URL(`https://myinsurancecalc.com/...`)을 링크로 제공해서 사용자가 직접 확인하도록 할 것**. 단순 텍스트/문구 추가만 있는 파일은 태그 밸런스 검증으로 충분.

## 다음 확인 시점
- **다음 Coverage export 확인 시**: "발견됨-미색인" 22건 변화 여부(3번째 세션째 변화 없음 — 리포팅 지연이 예상보다 긴 편이라 다음에도 안 바뀌면 그러려니 할 것), 7/19에 FAQ 추가한 workers-comp 16곳/business-insurance 12곳 순위 변화, 신규 3건(depression-anxiety/obesity 블로그, mobile-home-insurance 툴)의 색인 여부, missouri workers-comp 클릭이 유지/증가하는지.
- **states/life-insurance 카테고리를 다음 세션 최우선으로 검토**: 노출은 작지만(24회) 순위가 이미 3~11위권으로 좋음 — FAQ 보강으로 확실히 밀어붙일지, 노출량이 자연 증가하는 걸 한 번 더 지켜볼지 다음 export 보고 판단.
- **state FAQ 보강 잔여분(workers-comp 21곳, business-insurance 29곳, renters-insurance 51곳 전부)을 계속 진행** — 노출량 순으로 우선순위 정해서(위 "state 후보" 섹션 목록 참고) 다음 세션에도 여러 개씩 배치 처리.
- 조건별 시리즈 마지막 하나(비만)와 니치 툴 후보(모바일홈보험 등) — 매번 웹서치로 경쟁강도 확인하고 바로 실행.
- GSC 데이터 받을 때마다 쿼리 전수 스캔해서 실제 키워드 갭 있는지 확인하는 루틴 유지 (우버보험/미용실보험 발견한 방식 — 노출은 있는데 대응하는 페이지가 없거나 순위가 유독 나쁜 쿼리를 찾는 게 핵심).
- **전체 사이트 div 태그 밸런스 + JSON-LD 파싱 스캔은 여러 파일을 동시에 만질 때마다 항상 마지막에 재확인할 것.**

## 이번 세션(7/16) 전달 자료 참고
- GSC Performance export(3개월 누적), Coverage export(색인 상태, **여전히 7/10까지만 반영** — 7/15와 데이터 동일, 리포팅 지연 지속) 분석 완료.
- **핵심 발견 1 (색인/순위 변화 신호)**: Coverage 데이터 자체는 안 바뀌었지만, 개별 페이지 순위 데이터에서 `nevada workers-comp`가 순위 69~70위대 → **11위**로 급등한 게 확인됨 (노출 1회뿐이라 표본은 작지만, 지난 세션에 고친 깨진 링크+FAQ 보강 효과일 가능성). `new-york home-insurance`는 아직 변화 없음(순위 88.78).
- **핵심 발견 2 (트래픽)**: 클릭 10→11, 노출 18,672→20,473. 순위 15위 안쪽 페이지에서 클릭 나오는 패턴 계속 확인.
- **핵심 발견 3 (실제 키워드 갭 발견)**: 쿼리 전수 스캔 중 "how does uber insurance work"(114회 노출, 순위 90.7)를 발견 — 기존 gig-workers 글이 이 쿼리를 제대로 못 잡고 있어서 전용 글로 분리해 대응. 나머지는 새로운 클러스터 없이 기존 페이지가 이미 커버 중.
- **이번 세션 실행 작업 총정리**: 신규 3건(수면무호흡증 블로그, 우버보험 블로그, 콘도 HO-6 계산기 툴) + 보강 18페이지(workers-comp 10주, business-insurance 8주 FAQ+스키마) + 사이트 전체 검증(487 ld+json 블록, div 밸런스 0건 불일치). 사용자 지시대로 "공격적" 기조 반영 — 매번 확인받지 않고 여러 건 동시 진행, 다만 품질 기준(웹서치 조사 데이터, node 검증, 800단어+, div/JSON 검증)은 유지.
- 원본 CSV는 재사용 안 해도 됨, 다음번엔 새로 받은 데이터로 분석.

## 이번 세션(7/19) 전달 자료 참고
- GSC Performance export(3개월 누적, ~7/16까지) + Coverage export 분석 완료. Coverage는 7/15부터 3번째 세션 연속 데이터 변화 없음(리포팅 지연).
- **작업 순서**: (1) Performance CSV 전수 로드 → 쿼리 1,000개/페이지 286개 노출·순위 분석 → (2) 카테고리별(blog/workers-comp/business-insurance/renters-insurance/car/health/home/life-insurance/tools) 노출·클릭 합산해서 기회 크기 비교 → (3) 각 카테고리 FAQ 보유 현황 스캔(`grep -L "Frequently Asked Questions"`) → (4) 노출량이 크고 FAQ 없는 페이지를 우선순위로 선정 → (5) 각 페이지에 이미 있는 데이터박스 수치를 파이썬으로 추출해 재사용(새 사실 창작 방지) → (6) 불확실한 사실(예: 알라바마 workers comp 규제기관명)만 웹서치로 개별 확인 → (7) 스크립트로 일괄 삽입 → (8) 사이트 전체 JSON-LD·div 밸런스·내부링크 검증.
- **키워드 리서치 관점**: 신규 콘텐츠(우울증/불안 시리즈)는 웹서치로 사전에 경쟁 강도를 확인함 — moneygeek/quickquote/riskquoter 등 전담 사이트가 이미 다수 존재하는 중간 경쟁 니치였지만, 우리 사이트는 헤드 키워드("life insurance depression")가 아니라 하위 롱테일(진단 유형별/치료이력별 세부 쿼리)을 노리는 전략이라 기존 시리즈(당뇨병 등)와 동일한 논리로 진행 결정. 미용실보험처럼 볼륨이 아직 작은 키워드는 전용 페이지 대신 기존 페이지에 FAQ로 흡수하는 방식으로 리소스 배분.
- **이번 세션 실행 총정리 (3라운드 합산)**: 신규 6건(우울증/불안·비만 블로그 2건 — 조건별 시리즈 완결, 면허정지 자동차보험 블로그 1건, 모바일홈·결혼식·귀중품보험 툴 3건) + 보강 29페이지(workers-comp 16, business-insurance 12, kentucky 미용실 FAQ 1문항) + 크로스링크 다수(9개+2개 파일) + 체크리스트(blog/index, tools/index, index, sitemap, llms.txt — 매 라운드마다) + 사이트 전체 검증(최종 530 ld+json 블록, 436파일 div/ul 밸런스, 내부링크 전수 확인). 변경/신규 파일 총 55개 이상.
- 다음 세션에서 참고할 만한 발견: states/life-insurance 다크호스 신호, workers-comp/business-insurance 잔여 FAQ 목록(위에 상세), renters-insurance는 아직 FAQ 전무하니 다음 우선순위 후보. 조건별 생명보험 시리즈는 6편으로 공식 완결. **경쟁강도 사전 확인 → 고경쟁이면 롱테일 앵글로 전환하는 워크플로우가 이번 세션에 확립됨 — 다음 신규 콘텐츠도 이 패턴 유지할 것.** 다음 신규 후보: 고위험 운전자 시리즈 잔여(신규 10대 운전자 등, 경쟁강도 미확인) + 니치 툴 잔여 3개(최종비용보험/사이버보험 고경쟁 후순위, 중대질병보험 중간경쟁 시도해볼만함).
