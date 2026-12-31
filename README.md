# 체스 백과사전 · Chess Encyclopedia

한국어와 영어로 체스 용어, 전술, 메이트 패턴, 오프닝, 엔드게임, 전략, 규칙을 찾아보는 정적 웹사이트입니다.
A static Korean–English encyclopedia of chess terms, tactics, mate patterns, openings, endgames, strategy, and rules.

- 목차·색인 사이드바와 항목 기사 구조입니다. Sidebar contents/index with full article pages.
- 검색은 한국어·영어 모두 됩니다. Search works in both languages.
- 언어 전환과 다크 모드를 지원합니다. Language toggle and dark mode included.
- 빌드 과정이 없는 단일 `index.html`입니다. A single `index.html`, no build step.
- 외부 요청이 없습니다. No external requests, trackers, or fonts.

## 로컬에서 보기 · Local preview

```bash
python3 -m http.server 8000
# http://localhost:8000
```

또는 `index.html`을 브라우저로 바로 열어도 됩니다. Or just open `index.html` in a browser.

## 사이트 · Site

https://spidychoipro.github.io/chess-encyclopedia/
- ECO 오프닝 목록(코드·이름·수순)은 Lichess chess-openings 데이터(CC0)를 사용합니다. ECO opening list (codes, names, moves) from the Lichess chess-openings dataset (CC0).
- 보안: CSP는 인라인 스크립트·스타일의 SHA-256 해시만 허용합니다(`unsafe-inline` 없음). `index.html`의 스크립트나 스타일을 수정하면 CSP 해시도 다시 계산해야 합니다. Security: CSP allows only the SHA-256 hashes of the inline script/style (no `unsafe-inline`); recompute the hashes after editing them.
