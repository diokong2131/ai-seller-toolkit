# AI Seller Toolkit

Two single-file, dependency-free web apps for small e-commerce sellers — built with vanilla JS, no framework, no build step, no server.

Both tools are zero-install: download one `.html` file, open it in a browser, and it works. Everything runs in the browser; pasted content never leaves the device unless the user explicitly connects their own AI API key.

> Built by [Dio](https://github.com/diokong2131). MIT licensed.

---

## 1. Detail Page Doctor — `apps/detail-page-doctor.html`

A diagnostic tool for product detail pages (Naver Smart Store, own-brand stores, etc.).

Paste the body copy of a product page and it returns a 0–100 score plus a prioritized fix list, so the seller can see where a shopper hesitates.

- **Rule engine (offline, free)** — 35 rules across readability, information completeness, required notices (storage / shipping / returns / contact), trust signals and claims-risk (Korean ad-law-adjacent exaggeration patterns). Runs with no network and no key.
- **AI deep review (optional)** — plug in a Gemini or OpenAI key and it reads context the rules cannot (who the buyer is, what is actually being sold) and drafts a new headline, rewritten body copy and a pre-purchase Q&A.
- **Outputs** — on-screen score by category, "fix this now" list, export as TXT / HTML report.
- **Key handling** — API keys live only in this browser's `localStorage`, are sent only to the chosen provider at run time, and there is a one-click "delete key" button. Nothing is stored in the file itself.

## 2. Review & Inquiry Reply Studio — `apps/review-reply-studio.html`

Batch reply drafting for customer reviews and inquiries, for sellers who answer dozens a day.

- **Smart templates (offline, free)** — tone-aware (friendly / formal / concise), rating-aware (1★ apology-and-fix vs. 5★ thank-you), option-aware, with emoji and length controls. No key needed.
- **AI polish (optional)** — with a Gemini or OpenAI key, replies are rewritten to sound like the shop's own voice instead of a template.
- **Batch workflow** — paste a block of reviews at once, generate all replies, edit inline, copy per reply or export the whole set as TXT.
- **Guardrails** — the prompt forbids inventing compensations, refund promises or shipping perks; the tool reminds the seller that the final wording is their responsibility.

---

## Run it

```bash
git clone https://github.com/diokong2131/ai-seller-toolkit.git
cd ai-seller-toolkit
open apps/detail-page-doctor.html      # macOS
# xdg-open apps/detail-page-doctor.html  # Linux
```

Or open `index.html` for the landing page. No npm, no build, no server. Works offline except for the optional AI calls.

## Tech

| | |
|---|---|
| Stack | HTML + CSS + vanilla JavaScript, one file per app |
| Size | ~90 KB each, no external assets or CDN |
| Storage | `localStorage` for the optional API key only |
| Network | Only `generativelanguage.googleapis.com` / `api.openai.com`, and only when the user runs an AI review with their own key |
| Browser support | Chrome, Edge, Safari, Firefox (current versions) |

## Privacy

- Pasted product copy, review text and customer replies stay in the browser. There is no backend, no analytics, no telemetry.
- No API key is bundled. Users bring their own.

## License

MIT — see [LICENSE](LICENSE).

---

## 한국어

### AI 셀러 툴킷

설치도 빌드도 서버도 없는, 파일 하나로 도는 판매자용 웹앱 2종입니다. 브라우저에서 열면 바로 동작하고, 붙여넣은 내용은 기기 밖으로 나가지 않습니다.

**1. 상세페이지 진찰기** (`apps/detail-page-doctor.html`)
상세페이지 본문을 붙여넣으면 가독성·정보 충실도·필수 안내(보관·배송·교환·문의)·신뢰 요소·표현 안전성을 100점으로 진단하고, 지금 고칠 것을 우선순위로 정리합니다. 35개 규칙 기반이라 API 키 없이 인터넷 없이도 동작하고, Gemini/OpenAI 키를 넣으면 맥락을 읽는 AI 심층 진찰(헤드라인·수정 카피·구매 전 Q&A)까지 받을 수 있습니다.

**2. 리뷰·문의 맞춤답글기** (`apps/review-reply-studio.html`)
리뷰와 문의를 한 번에 붙여넣으면 말투(친근·정중·간결), 별점, 선택옵션에 맞춰 답글 초안을 일괄 생성합니다. 스마트 템플릿은 무료·오프라인이고, 키를 넣으면 우리 가게 말투로 다듬습니다. 교환·환불 약속 같은 사실과 다른 문장은 만들지 않도록 막아 두었고, 최종 문장의 책임은 판매자에게 있습니다.

**실행**: 리포지토리를 받아 `apps/*.html` 중 하나를 브라우저로 열면 끝입니다. `index.html`은 두 도구를 모은 안내 페이지입니다.

**기술**: 파일당 HTML+CSS+바닐라 JS 단일 파일(약 90KB), 외부 CDN·폰트 없음, API 키는 브라우저 `localStorage`에만 저장되며 AI 호출 시 선택한 제공사로만 전송됩니다.

**라이선스**: MIT.
