# 🧮 사장님 계산소 (Sajang Calc)

소상공인·자영업 사장님이 매일 쓰는 **무료 실무 계산기 10종**.
회원가입 없이, 서버 없이, 브라우저에서 바로 계산합니다.

**라이브 데모 → https://sajang-calc.salesfather.workers.dev**

---

## 만든 이유

배달앱 정산서, 카드 수수료 명세서, 부가세 신고, 알바 급여 계산…
사장님들은 매달 같은 계산을 손으로 다시 합니다. 계산식은 어렵지 않지만
숫자 하나 잘못 넣으면 그달 마진이 틀어집니다.

사장님 계산소는 그 계산을 1분 안에 끝내려고 만들었습니다.
설치도, 로그인도, 개인정보 입력도 필요 없습니다.

## 계산기 10종

| 계산기 | 무엇을 알려주나 | 페이지 |
|---|---|---|
| 배달앱 수수료·실수령액 | 배민·쿠팡이츠·요기요 수수료와 정산 후 실수령액 | [`delivery-fee.html`](delivery-fee.html) |
| 카드 수수료 | 2026년 영세·중소·일반 가맹점 우대수수료 비교 | [`card-fee.html`](card-fee.html) |
| 음식점 원가율·마진율 | 재료비 기준 원가율과 적정 판매가 역산 | [`food-cost.html`](food-cost.html) |
| 손익분기점(BEP) | 월·일 최소 매출과 필요한 손님 수 | [`bep.html`](bep.html) |
| 주휴수당·알바 실수령액 | 2026년 최저임금 10,320원 기준 | [`juhyu.html`](juhyu.html) |
| 4대보험 사업자 부담금 | 2026년 요율, 산재 업종별 반영 | [`insurance.html`](insurance.html) |
| 퇴직금 | 평균임금·근속일수 자동 계산 | [`severance.html`](severance.html) |
| 연차수당 | 연차 발생일수와 미사용 연차수당 | [`annual-leave.html`](annual-leave.html) |
| 부가가치세 | 일반과세자 vs 간이과세자 비교 | [`vat.html`](vat.html) |
| 매출 대비 임대료 비중 | 적정 월세와 목표 매출 역산 | [`rent-ratio.html`](rent-ratio.html) |

그 밖에 소개([`about.html`](about.html)), 문의([`contact.html`](contact.html)),
개인정보처리방침([`privacy.html`](privacy.html)), 이용약관([`terms.html`](terms.html)) 페이지가 있습니다.

## 기술 스택

- **정적 HTML 15쪽** — 프레임워크·빌드 없음. 파일을 열면 그대로 동작합니다.
- **Tailwind CSS** (CDN) + **Pretendard** 웹폰트
- 계산 로직은 **전부 브라우저 JavaScript**. 입력값이 서버로 전송되지 않고,
  저장·수집하는 개인정보가 없습니다.
- 검색 노출용 `robots.txt`, `sitemap.xml`, 페이지별 메타태그·구조화 데이터 포함
- 배포: **Cloudflare Workers** 정적 자산

## 로컬에서 보기

```bash
# 저장소를 받은 뒤
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

`index.html` 파일을 직접 열어도 됩니다.

## 폴더 구조

```
sajang-calc/
├── index.html              # 홈 · 계산기 전체 목록
├── delivery-fee.html       # 배달앱 수수료·실수령액
├── card-fee.html           # 카드 수수료
├── food-cost.html          # 원가율·마진율
├── bep.html                # 손익분기점
├── juhyu.html              # 주휴수당·알바 실수령액
├── insurance.html          # 4대보험
├── severance.html          # 퇴직금
├── annual-leave.html       # 연차수당
├── vat.html                # 부가가치세
├── rent-ratio.html         # 임대료 비중
├── about.html · contact.html · privacy.html · terms.html
├── robots.txt · sitemap.xml
└── google9deef13336af8697.html   # Google Search Console 소유 확인 파일
```

## 참고

- 2026년 기준 요율(최저임금·4대보험·카드 우대수수료)을 계산식에 반영했습니다.
  제도가 바뀌면 숫자를 갱신해야 합니다.
- 계산 결과는 참고용입니다. 세무·노무 신고는 세무사·노무사와 확인하세요.

## 문의

- 만든 사람: 정성섭 (SalesFather) — KT 소상공인 컨설턴트
- 메일: salesfather@naver.com
- 라이브: https://sajang-calc.salesfather.workers.dev

---

## English summary

**Sajang Calc** is a free, no-signup calculator suite for small-business owners
in Korea — 10 tools covering delivery-app commissions, card fees, food cost
ratio, break-even point, weekly holiday pay, the four major insurances,
severance pay, annual leave allowance, VAT, and rent-to-revenue ratio.

It is plain static HTML with Tailwind CSS (CDN) and vanilla JavaScript.
Every calculation runs in the browser; there is no backend and no user data is
collected or transmitted. Deployed on Cloudflare Workers.

**Live demo → https://sajang-calc.salesfather.workers.dev**
