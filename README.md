# 해외여행 카드 수수료 비교 — GitHub Pages 배포 가이드

2026-12-30 기준 해외여행 카드 6종(하나 트래블로그 체크 · 트래블월렛 · 토스뱅크 외화통장+체크 · 신한 SOL트래블 체크 · KB국민 트래블러스 체크 · 카카오뱅크 트래블 체크)의 수수료 비교 정적 사이트입니다. 외부 CDN·빌드 도구 없이 파일만 올리면 바로 동작합니다.

## 폴더 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 메인 페이지. 모바일 우선, 라이트/다크 모드, **여행 카드 실부담 계산기** 내장 (계산기용 `cards.json` 내장 사본 + `fetch('./cards.json')` 로드, `file://`에서도 동작) |
| `index.md` | AI 에이전트·검색엔진용 마크다운 원본 (비교표, FAQ, 계산 공식, 여행 준비 제휴 링크) |
| `cards.json` | 구조화 데이터. `as_of`, 카드별 약관 필드, 카드별 지원 통화 목록, 현지 ATM 메모, 변경 이력, 면책 문구 |
| `llms.txt` | AI 크롤러용 문서 인덱스 |
| `README.md` | 이 문서 |

## GitHub Pages 배포 (약 3분, 무료)

1. GitHub에 새 저장소(repository)를 만듭니다. 예: `travel-card-guide` (Public).
2. 이 폴더의 파일 5개(`index.html`, `index.md`, `cards.json`, `llms.txt`, `README.md`)를 저장소 루트에 올립니다.
   - 웹에서: 저장소 → **Add file → Upload files** → 파일 선택 → **Commit changes**
   - 또는 터미널에서:
     ```bash
     cd site
     git init
     git add .
     git commit -m "init: travel card fee comparison site"
     git branch -M main
     git remote add origin https://github.com/munzizilog/travel-card-guide.git
     git push -u origin main
     ```
3. 저장소 → **Settings → Pages** → **Build and deployment**에서
   - Source: **Deploy from a branch**
   - Branch: **main** / **/(root)** → **Save**
4. 1~2분 뒤 `https://munzizilog.github.io/travel-card-guide/` 에서 열립니다.
   - `index.html`이 기본 페이지, `index.md`·`cards.json`·`llms.txt`도 같은 주소 뒤에 붙여 접근 가능합니다.
5. (선택) `cards.json`의 `source_url`과 `llms.txt`에 실제 주소를 적어 두면 인용 시 도움이 됩니다.
6. (선택) 구글 서치 콘솔 / 네이버 서치어드바이저에 사이트맵 대신 페이지 URL을 제출하세요.

### 로컬 미리보기

```bash
cd site
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기
```

`index.html`을 더블클릭(`file://`)해 열어도 내장 데이터로 계산기가 동작합니다. 단, 이 경우 `cards.json` 실시간 로드는 되지 않으므로 상단에 "내장 데이터 사용" 표시가 뜹니다.

## 월간 데이터 갱신 체크리스트 (`cards.json`)

매월 첫째 주, 최소 1회 아래를 확인하고 갱신하세요. (특히 **2026-12-31 만료 이벤트** 직후와 **2027-12-31 카카오뱅크 프로모션 종료** 직후 필수)

- [ ] 6개 카드사 앱/공식 페이지에서 **환전(충전) 수수료** 변경 여부 확인
  - [ ] 트래블로그: 상시 무료 4종(USD·JPY·EUR·GBP) / 54종 이벤트 무료 기한 (2026-12-31 만료 여부)
  - [ ] 트래블월렛: USD·JPY·EUR 무료 / 그 외 통화 0.5~2.5% 구간
  - [ ] 토스뱅크: 17개 통화 목록과 0% 우대 유지 여부
  - [ ] 신한 SOL트래블: 42개 통화 100% 우대 기한 (2026-12-31 만료 여부)
  - [ ] KB 트래블러스: KB Pay 외화머니 56개 통화 100% 우대(상시 행사) 유지 여부·통화 목록
  - [ ] 카카오뱅크 트래블: 외화통장 18개 통화·외화 사기 100% / 팔기 70% 유지 여부, 프로모션 시즌 1(2027-12-31 종료 예정)
- [ ] **해외 ATM** 무료 한도·초과 수수료·인출 한도 변경 확인 (트래블로그 1일 $6,000·월 $10,000 / 트래블월렛 월 $500·건당 $400·1일 $1,000·월 $2,000 / 토스뱅크 월 5회 또는 $700 / 신한 1일·월 $10,000 / KB 트래블러스 월 10회 → 초과 건당 1% + $3 / 카카오뱅크 트래블 월 5회 → 6회차부터 $3)
- [ ] **재환전(환급)** 수수료 변경 확인 (트래블로그 1%·0.99% 스프레드 통화 / 트래블월렛 0% / 토스뱅크 0% / 신한 50% 우대 / KB 트래블러스 100% 우대 2026-12-31 기한 / 카카오뱅크 70% 우대 ≈ 0.3% 추정)
- [ ] **신규 변경 공지**(캐시백 종료, 정책 개편일, 신규 카드 출시 등) 확인 → `changes_2026`에 날짜·카드·내용 추가
- [ ] **현지 ATM 수수료** 변동 확인 → `local_atm_notes` 갱신 (일본 AEON Bank 2026-12-16부터 880엔)
- [ ] `as_of`를 확인한 기준일로, `generated_at`을 갱신일로 수정
- [ ] `index.md`의 기준일·변경사항·FAQ를 `cards.json`과 맞춤
- [ ] `index.html`의 내장 데이터(`<script id="cards-data">`)를 `cards.json`과 동기화
  ```bash
  python3 - <<'PY'
  import json, re, pathlib
  p = pathlib.Path("index.html"); data = pathlib.Path("cards.json").read_text(encoding="utf-8").strip()
  html = p.read_text(encoding="utf-8")
  html = re.sub(r'(<script id="cards-data" type="application/json">).*?(</script>)',
                lambda m: m.group(1) + "\n" + data + "\n" + m.group(2), html, flags=re.S)
  p.write_text(html, encoding="utf-8")
  print("embedded data synced")
  PY
  ```
- [ ] `python3 -m json.tool cards.json > /dev/null`로 JSON 유효성 확인
- [ ] `llms.txt`의 기준일·핵심 사실 한 줄 갱신
- [ ] 커밋 & 푸시 → 1~2분 후 GitHub Pages 반영 확인

## 제휴 링크 넣는 곳 (비금융 여행 준비만)

- `cards.json`의 카드별 `affiliate_link`와 `affiliate_links`는 **6종 모두 `null` 유지**입니다(사용 안 함). 카드·은행·보험 상품은 여신전문금융업법·금융소비자보호법상 개인이 제휴 링크(수수료)를 붙일 수 없습니다.
- 비금융 여행 제휴(유심사 eSIM·마이리얼트립 투어/티켓/픽업)만 `cards.json`의 `travel_partners`에 URL·상태를 기록하고, `index.html`의 `#travel-prep` 섹션과 `index.md`의 "여행 준비 (비금융 제휴)" 절에 같은 링크를 둡니다.
  - 유심사: `https://usimsa.com/affiliate/5353` (eSIM·유심)
  - 마이리얼트립: `https://myrealt.rip/1MgE31e` (투어·티켓·공항픽업·호텔)
- 제휴 링크는 `target="_blank" rel="sponsored noopener noreferrer"`로 넣고, 링크 바로 위에 대가성 고지 문구("이 안내의 일부 링크(유심사·마이리얼트립)를 통해 구매·예약 시 운영자가 소정의 수수료를 지급받습니다. 구매 가격은 동일합니다.")를 둡니다.
- 페이지 첫 부분의 "수수료 고지"(`.affiliate-notice`)와 푸터 문구를 빼지 마세요.
- 제휴 링크가 있는 동안에는 광고·대가가 없다는 식의 표현을 쓰지 않습니다(수수료 고지로 대체).
- 제휴 링크를 추가·변경하면 `cards.json`의 내장 사본(`<script id="cards-data">`)도 위 동기화 스니펫으로 함께 갱신합니다.

## 주의

- 수수료·한도는 2026-12-30 기준 공개 약관을 정리한 추정치입니다. 페이지 하단 면책 문구를 지우지 마세요.
- 개인정보(실명·직장명·항공편 등)를 넣지 않도록 유지하세요.
