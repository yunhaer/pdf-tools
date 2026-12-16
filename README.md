# 📄 무료 PDF 보안 도구 — 합치기 · 분할 · 페이지 정리 · 압축 · 이미지↔PDF (웹도구 5호)

**배포 주소 (2026-12-17 배포·라이브 검증 완료): <https://yunhaer.github.io/pdf-tools/>** (GitHub Pages, `main` 브랜치 루트, Enforce HTTPS 켜짐)
`canonical`·`og:url`·`og:image`·`robots.txt`·`sitemap.xml`·JSON-LD가 모두 이 주소 기준으로 맞춰져 있습니다.

계약서·신분증 사본·이력서·세금 서류를 **외부 서버에 올리지 않고 100% 브라우저 안에서만** 처리하는 올인원 PDF 도구입니다.
PDF 조립·병합·분할은 **pdf-lib**, 페이지 미리보기·재렌더링은 **pdf.js**가 기기 안에서 직접 실행되며,
사이트에는 파일을 업로드받는 서버가 아예 없습니다. 인터넷으로 나가는 요청은 두 엔진 파일을 CDN에서 내려받는 GET 요청뿐입니다.

```
web-tools/pdf-tools/
├── index.html      ← 도구 본체 (HTML + CSS + JS 한 파일, 앱 스크립트 1개)
├── privacy.html    ← 개인정보처리방침 (애드센스 승인에 필요)
├── og-image.png    ← SNS 공유 썸네일 (1200×630)
├── robots.txt      ← 크롤링 허용 + sitemap 위치
├── sitemap.xml     ← 색인용 사이트맵 (index + privacy)
└── README.md       ← 이 문서

web-tools/pdf-tools-tests/
├── make_fixtures.py    ← 실제 PDF·이미지 픽스처 생성 (PyMuPDF + PIL)
├── make_og.py          ← og-image.png 생성
├── verify_cdn.py       ← ENGINE_CDN URL 실제 HTTP 200 + CORS * + 내용 검증 → cdn-report.json
├── check_static.py     ← 마크업/SEO/JSON-LD/ID 연결/CDN 상수/파일 구성 정적 검증
├── run_tests.js        ← index.html 의 CORE 구간을 그대로 실행하는 Node 단위 테스트
├── run_browser_test.py ← Playwright Chromium 실제 E2E (PDF 생성·병합·분할·압축·이미지 변환 검증)
├── run_all.sh          ← 전체 한 번에
├── fixtures/           ← 테스트 PDF·이미지·expected.json
└── artifacts/          ← 브라우저 테스트가 남기는 다운로드 결과·스크린샷·browser-report.json
```

## 1. 핵심 기능 5종 (탭 전환)

| 탭 | 하는 일 | 동작 방식 |
|---|---|---|
| **PDF 합치기** | 여러 PDF를 드래그 앤 드롭으로 올리고 **파일 순서**와 **페이지 순서**를 드래그 또는 ▲▼ 버튼으로 바꿔 1개 PDF로 병합 | pdf-lib `copyPages` 로 원본 페이지 객체를 그대로 복사 (재압축 없음) |
| **분할·추출** | 페이지 썸네일을 보고 클릭 선택하거나 범위(`1-3, 5, 7-9`) 입력으로 새 PDF 추출. **전체 낱장 PDF ZIP** 저장 | pdf.js 로 썸네일 렌더링, pdf-lib 으로 선택 페이지만 복사 · ZIP은 브라우저에서 직접 생성 |
| **페이지 정리** | 페이지별 90° 회전(4번이면 원위치), 삭제, 순서 이동 후 새 PDF 저장. 전체 90° 회전·초기화 지원 | 복사한 페이지에 `setRotation(원래 회전 + 회전각)` 적용해 저장 |
| **이미지 → PDF** | JPG·PNG·WebP 여러 장을 A4 세로 / A4 가로 / A4 자동(이미지 방향) / 원본 크기, 여백(0·10·15·25mm)으로 1개 PDF로 변환 | 캔버스에 다시 그려 JPEG(품질 0.92)/PNG로 재인코딩 → **EXIF·GPS 제거** 후 PDF에 삽입 |
| **압축 · PDF → 이미지** | 각 페이지를 지정 DPI(72·110·150·200)와 JPEG 품질(30~95%)로 재렌더링해 용량 압축. 또는 72·150·200·300dpi의 JPG/PNG 이미지로 추출해 ZIP 저장 | pdf.js 로 페이지를 캔버스에 다시 그려 JPEG·PNG로 만들고 pdf-lib 으로 새 PDF 조립 |

공통: 진행률 바 + 작업 취소, 결과 카드(용량·페이지·증감률), 결과 다운로드, 드래그 앤 드롭, 모바일·다크모드 대응, 한국어 안내.

### 동작 규칙 요약

- **파일 제한(안내용)**: 파일당 100MB, 합치기 최대 30개, 이미지 최대 60장. 서버가 아니라 기기 메모리가 실질 한도입니다.
- **페이지 범위 파서**: `1-3, 5, 7-9` → `[1,2,3,5,7,8,9]`. 쉼표·공백·세미콜론 구분, `~`·`–` 도 허용. `5-3`(역순), `0`, 페이지 수 초과, 문자는 줄별 오류 메시지.
- **이미지 배치**: A4는 여백 안에 비율을 유지해 가운데 정렬. 원본 크기는 96dpi 기준 `1px = 0.75pt`, 페이지 최대 14400pt를 넘으면 비율을 줄입니다.
- **렌더링 안전 상한**: 압축은 최대 변 5000px·2500만 화소, PDF→이미지는 최대 변 8000px·4000만 화소를 넘으면 자동으로 배율을 낮추고 결과 설명에 적습니다.
- **파일명 규칙**: `원본이름_병합.pdf`, `_추출.pdf`, `_정리.pdf`, `_이미지.pdf`, `_압축.pdf`, `_낱장.zip`, `_이미지.zip`, 낱장 `_p01.pdf`, 이미지 `_p01.jpg` (자릿수는 전체 페이지 수에 맞춰 2자리 이상).
- **암호 걸린 PDF**: 열 수 없으며 `암호로 보호된 PDF는 처리할 수 없습니다` 안내 후 거부합니다(암호 입력 기능 없음).
- **압축 경고**: 결과가 원본보다 커지면 증감률을 `+N%`(경고)로 표시하고 해상도·품질을 낮추라고 안내합니다. 압축 결과는 글자 선택이 안 되는 이미지 PDF입니다.

## 2. 엔진(CDN) — 실제 HTTP 200 + CORS `*` 검증 완료

`verify_cdn.py` 가 `index.html` 의 `ENGINE_CDN` 상수에 적힌 URL 을 그대로 읽어 검증합니다. 결과는 `web-tools/pdf-tools-tests/cdn-report.json`.

| 자산 | 버전 | URL (jsDelivr 본선 · unpkg 예비) |
|---|---|---|
| pdf-lib (UMD 스크립트) | `1.17.1` | `https://cdn.jsdelivr.net/npm/pdf-lib@1.17.1/dist/pdf-lib.min.js` · `https://unpkg.com/pdf-lib@1.17.1/dist/pdf-lib.min.js` |
| pdf.js 메인 모듈(ESM, 동적 `import()`) | `6.5.438` | `https://cdn.jsdelivr.net/npm/pdfjs-dist@6.5.438/build/pdf.min.mjs` · `https://unpkg.com/pdfjs-dist@6.5.438/build/pdf.min.mjs` |
| pdf.js 워커 | `6.5.438` | `https://cdn.jsdelivr.net/npm/pdfjs-dist@6.5.438/build/pdf.worker.min.mjs` · `https://unpkg.com/pdfjs-dist@6.5.438/build/pdf.worker.min.mjs` |
| pdf.js 문자맵(한글 CMap 포함) | `6.5.438` | `…/cmaps/` (예: `UniKS-UCS2-H.bcmap`, `Adobe-Korea1-UCS2.bcmap`) |
| pdf.js 표준 글꼴 | `6.5.438` | `…/standard_fonts/` (예: `LiberationSans-Regular.ttf`, `FoxitSerif.pfb`) |
| pdf.js WASM(JPEG2000·JBIG2 디코더) | `6.5.438` | `…/wasm/` (예: `openjpeg.wasm`, `jbig2.wasm`) |

- 모든 URL은 **버전 고정**이며 `https://` 입니다. 추측 URL 을 쓰지 않았고, `verify_cdn.py` 가 상태 코드·`access-control-allow-origin: *`·Content-Type·식별 문자열(`PDFDocument`, `getDocument`, `workerVersion`)·보조 파일까지 확인합니다.
- 로딩 순서: jsDelivr 먼저 → 실패(네트워크 오류·타임아웃 25초)하면 unpkg 자동 폴백. 첫 사용 때만 내려받고 브라우저 HTTP 캐시에 남아 **그 뒤에는 오프라인에서도 동작**합니다(브라우저 테스트에서 `offline` 전환 후 동작 확인).
- `pdf.js` 에 `cMapUrl`·`standardFontDataUrl`·`wasmUrl` 을 넘겨 한글 PDF·JBIG2/JPEG2000 스캔 문서도 렌더링되게 했습니다.
- 앱 코드에는 `fetch(`·`XMLHttpRequest`·`FormData` 가 **한 줄도 없습니다.** 문서 바이트·파일 이름은 어떤 요청에도 담기지 않습니다.

## 3. 보안·개인정보 설계

- **서버 없음**: 업로드 엔드포인트가 없고, 문서는 `File.arrayBuffer()` → 메모리에서만 처리 → `Blob` → `a[download]` 로 저장됩니다.
- **진짜 오프라인**: 엔진 파일을 한 번 받은 뒤에는 네트워크 없이 동작합니다. 브라우저 테스트가 `context.set_offline(True)` 상태에서 PDF 열기·썸네일·추출·다운로드까지 확인합니다.
- **EXIF 제거(이미지 → PDF)**: 사진을 캔버스에 다시 그려 새 JPEG/PNG로 인코딩하므로 제조사·모델·GPS 등 EXIF가 결과 PDF에서 빠집니다(픽스처 `photo1.jpg` 의 `TestMaker` 가 결과에서 사라지는지 테스트).
- **정직한 한계 표기**: 합치기·분할·정리는 원본 페이지 객체를 그대로 복사하므로 문서 메타데이터(제목·작성자)도 보존됩니다. 압축은 글자 선택·검색이 안 되는 이미지 PDF가 됩니다. 이런 내용을 화면 안내·FAQ·privacy.html 에 모두 적었습니다.
- **원본 미수정**: 입력 파일은 읽기만 합니다.

## 4. UI / SEO / 수익화 자리

- 라이트·다크 모드(`prefers-color-scheme`), 모바일 브레이크포인트 760px·560px, 인쇄 스타일, `:focus-visible`, 탭 키보드 이동(←/→).
- 히어로의 신뢰 배지: **"내 문서가 서버로 전송되지 않습니다 (오프라인 처리 가능)"**.
- 5개 탭(`role="tablist"`/`tab`/`tabpanel`), 진행률 바(`role="progressbar"`), 결과 카드, 안내 가이드(기능 표·원리·주의사항·체크리스트).
- **FAQ 7문항** 아코디언(`<details class="faq">`)과 **JSON-LD `WebApplication` + `FAQPage`** — 화면 질문/답변과 JSON-LD 텍스트가 글자까지 같습니다(정적 검증).
- **애드센스 자리 3곳**: `class="ad-slot"` ① 상단 배너 ② 본문 중간(250px) ③ FAQ 아래. 승인 전이므로 광고 스크립트는 넣지 않았습니다.
- 푸터 상호 링크: 1호 `stock-calc` · 2호 `dilution-sim` · 3호 `image-tools` · 4호 `ai-upscaler` · 6호 `thumb-maker`.
- `robots.txt` · `sitemap.xml`(index + privacy) · `og-image.png`(1200×630) · `privacy.html` 완비.

### 애드센스 넣는 위치

```html
<!-- class="ad-slot" 자리 표시를 아래로 교체 -->
<div class="ad-slot" style="min-height:auto;border:0;background:transparent;">
  <ins class="adsbygoogle"
       style="display:block"
       data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
       data-ad-slot="1234567890"
       data-ad-format="auto"
       data-full-width-responsive="true"></ins>
  <script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
</div>
```

## 5. 로컬에서 확인하기

```bash
cd web-tools/pdf-tools
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/index.html
```

`file://` 로 열어도 엔진 로딩·다운로드는 동작하지만, 로컬 서버(127.0.0.1)로 여는 편이 일관됩니다. 엔진은 첫 사용 시 인터넷에서 내려받습니다.

## 6. 검증

```bash
# 전체 한 번에 (Node 로직 → 정적 → CDN → 실제 브라우저)
sh web-tools/pdf-tools-tests/run_all.sh

# 개별 실행
node web-tools/pdf-tools-tests/run_tests.js            # CORE 단위 테스트 (외부 패키지 없음, Node 22+)
python3 web-tools/pdf-tools-tests/check_static.py      # 정적 검증
python3 web-tools/pdf-tools-tests/verify_cdn.py        # CDN HTTP 200 · CORS · 내용 검증
python3 web-tools/pdf-tools-tests/run_browser_test.py  # Playwright Chromium 실제 E2E

# 픽스처·썸네일 재생성 (PyMuPDF·PIL 필요)
python3 web-tools/pdf-tools-tests/make_fixtures.py
python3 web-tools/pdf-tools-tests/make_og.py
```

- `run_tests.js` 는 `index.html` 의 `CORE:START`~`CORE:END` 구간을 그대로 꺼내 Node `vm` 에서 실행합니다(같은 코드를 검증).
- `run_browser_test.py` 는 로컬 정적 서버로 `web-tools/pdf-tools/` 를 띄우고 실제 Chromium(headless shell)에서 **실제 CDN 엔진을 내려받아** 다섯 기능을 끝까지 실행한 뒤, 다운로드된 PDF·ZIP을 `pypdf`·`PyMuPDF`·`PIL`·`zipfile` 로 열어 페이지 수·순서·회전·페이지 크기·이미지 배치·압축률·이미지 픽셀 크기·EXIF 제거를 대조합니다. 스크린샷·다운로드 파일·`browser-report.json` 은 `web-tools/pdf-tools-tests/artifacts/` 에 남습니다.

최근 실행 결과(2026-12-17): `RUN PASS 183 / FAIL 0` · `STATIC PASS 159 / FAIL 0` · `CDN CHECK 24 / 24 OK, FAIL 0` · `BROWSER PASS 150 / FAIL 0`

### 검증 결과 (2026-12-17)

- **CORE 단위 테스트** — 페이지 범위 파서(정상/역순/범위 초과/문자/중복/물결표), 목록 표기, 이동 함수 불변성, 파일 블록 이동, 회전 정규화, A4/원본 배치 계산·여백·상한, 렌더링 배율·안전 상한, 파일명 규칙, CRC32·ZIP 구조, PDF 시그니처, CDN 상수.
- **정적 검증** — 태그 짝·id 연결·CDN 상수·기능 흔적·JSON-LD/FAQ 일치·SEO·애드센스 자리 3곳·CSS·privacy/robots/sitemap/og-image/README.
- **실제 브라우저** — 아래 항목을 끝까지 실행(상세는 `artifacts/browser-report.json`).

| 기능 | 실행 내용 | 확인한 결과 |
|---|---|---|
| 합치기 | `doc3.pdf` + `doc4.pdf` → 파일 ▼ 이동 → 페이지 ▼ → 페이지 드래그 → 병합 | 다운로드 `doc4_병합.pdf` 7페이지, pypdf 텍스트 순서 `DOC4-2, DOC4-1, DOC4-3, DOC4-4, DOC3-3, DOC3-1, DOC3-2` |
| 분할·추출 | `doc9.pdf` 9페이지 · 썸네일 9장 렌더링 · 클릭 선택 2장 → 범위 `1-3, 5, 7-9` → 추출 | `doc9_추출.pdf` 7페이지, 텍스트 `DOC9-1,2,3,5,7,8,9`, 잘못된 범위 `1-3, 12`·역순 `5-3` 은 오류 안내 |
| 낱장 ZIP | 전체 낱장 PDF ZIP 저장 | `doc9_낱장.zip` 9개, `doc9_p01.pdf`~`doc9_p09.pdf`, CRC 정상, 각 1페이지 |
| 페이지 정리 | `doc3.pdf` 회전 4회 순환(→0) 후 1회(90°), 원본 2쪽 삭제, 원본 3쪽 앞으로 이동 | `doc3_정리.pdf` 2페이지 · 순서 `DOC3-3, DOC3-1` · 2번째 페이지 `/Rotate 90` |
| 이미지 → PDF | `photo1.jpg`(EXIF 포함) + `photo2.png`(알파) + `photo3.webp` · A4/15mm, A4 자동/0mm, 원본 크기/10mm | A4 595.28×841.89pt, 여백 안 가운데 배치, 결과에는 `TestMaker`(EXIF) 없음, 방향별 A4 자동 회전 |
| 압축 | `heavy.pdf` 1.95MB · 110dpi · 품질 70% | 3페이지 유지, 133KB(−93%), 페이지 크기 595×842 유지, 페이지당 JPEG 1장 |
| PDF → 이미지 | `heavy.pdf` 150dpi JPG · `one.pdf` 72dpi PNG | ZIP 3장 `heavy_p01.jpg` 1240×1754, `one_p01.png` 595×842, CRC 정상 |
| 오류 처리 | `notpdf.txt`, `protected.pdf`(암호) | 안내 문구 표시 후 추가되지 않음 |
| 보안 | 전 과정 네트워크 요청 기록 | POST 0건 · 요청 도메인은 로컬 서버·jsdelivr·unpkg 뿐, 문서 내용 전송 없음 |
| 오프라인 | 엔진 캐시 후 `offline` 전환 → PDF 열기·썸네일·추출 | 정상 동작 |
| 폴백 | jsDelivr 차단 → unpkg | pdf-lib·pdf.js 모두 unpkg 에서 로드·동작 |

## 7. 배포 상태 (2026-12-17 배포 완료) / 다시 배포하는 방법

- 배포 상태: **2026-12-17 배포 완료** — 공개 저장소 `yunhaer/pdf-tools`, `main` / `/ (root)`, Enforce HTTPS 켜짐.
- 라이브 확인: `/`·`privacy.html`·`robots.txt`·`sitemap.xml`·`og-image.png` 모두 HTTP 200, 로컬 파일과 MD5 동일.
- 라이브 브라우저 검증(Playwright Chromium, 실제 URL): 합치기·분할·이미지→PDF 실행 + 콘솔 오류·페이지 오류·실패 요청 0건 (`web-tools/pdf-tools-tests/live_check.py`, 결과 `web-tools/pdf-tools-live-2026-12-17/live-report.json`, LIVE RUN PASS 30 / FAIL 0).
- 다시 올릴 때:

1. `yunhaer` 계정에 `pdf-tools` 저장소를 만들고 이 폴더의 파일을 `main` 루트에 올립니다.
   ```bash
   git clone https://github.com/yunhaer/pdf-tools.git
   cp web-tools/pdf-tools/{index.html,privacy.html,og-image.png,robots.txt,sitemap.xml,README.md} pdf-tools/
   cd pdf-tools && git add . && git commit -m "feat: 서버 전송 없는 PDF 합치기·분할·압축·이미지 도구" && git push origin main
   ```
2. 저장소 **Settings → Pages** → Source: `Deploy from a branch` / `main` / `/ (root)` → Save
   (또는 `gh api -X POST repos/yunhaer/pdf-tools/pages -f source[branch]=main -f source[path]=/`)
3. 1~2분 뒤 <https://yunhaer.github.io/pdf-tools/> 접속 확인. 4호(`ai-upscaler`)·6호(`thumb-maker`) 푸터에 5호 링크가 이미 준비되어 있는지 배포 후 확인합니다.
4. 저장소 이름을 `pdf-tools`가 아닌 다른 이름으로 만들면 주소 5곳(`index.html` 의 `canonical`·`og:url`·`og:image`·`twitter:image`, JSON-LD의 `url`, `privacy.html` 의 `canonical`, `robots.txt` 의 `Sitemap`, `sitemap.xml` 의 `loc` 2개)을 함께 바꿔야 합니다.

## 8. 주의

- **대용량·수백 페이지**: 브라우저 메모리를 많이 씁니다. 페이지가 많으면 썸네일 그리기와 압축·이미지 변환에 시간이 걸리고, 기기에 따라 브라우저가 느려질 수 있습니다. 진행률을 보며 취소 버튼으로 멈출 수 있습니다.
- **암호 걸린 PDF**: 지원하지 않습니다.
- **압축**: 글자 선택·검색이 불가능한 이미지 PDF가 됩니다. 원본이 이미 가벼우면 결과가 커질 수 있습니다.
- **EXIF**: 이미지 → PDF만 제거합니다. 합치기·분할·정리는 원본 문서 정보를 보존합니다.
- **pdf.js 버전**: 6.x ESM 전용(`pdf.min.mjs`)이라 모던 브라우저가 필요합니다(Chrome·Edge·Firefox·Safari 최신). 구형 브라우저는 안내 없이 엔진 로딩이 실패할 수 있으며, 엔진 상태 배지가 오류를 표시합니다.
- **결과 확인**: 저장 전에 결과 PDF·ZIP을 열어 페이지 수·순서·회전 방향을 확인하도록 안내 문구를 유지해 주세요.

## 9. 라이선스 / 출처

- [pdf-lib](https://github.com/Hopding/pdf-lib) 1.17.1 — MIT
- [pdf.js (pdfjs-dist)](https://github.com/mozilla/pdf.js) 6.5.438 — Apache-2.0
- 두 라이브러리 모두 CDN에서 원본 그대로 내려받으며, 이 저장소에는 번들하지 않았습니다.
