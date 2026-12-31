# 체스 백과사전 · Chess Encyclopedia

한국어와 영어로 체스 용어, 전술, 메이트 패턴, 오프닝, 엔드게임, 전략, 규칙을 찾아보는 정적 웹사이트입니다.
A static Korean–English encyclopedia of chess terms, tactics, mate patterns, openings, endgames, strategy, and rules.

- 목차·색인 사이드바와 항목 기사 구조입니다. Sidebar contents/index with full article pages.
- 검색은 한국어·영어 모두 됩니다. Search works in both languages.
- 언어 전환과 다크 모드를 지원합니다. Language toggle and dark mode included.
- 빌드 과정이 없는 단일 `index.html`입니다. A single `index.html`, no build step.
- 추적기·외부 폰트가 없습니다. 인물 사진만 Wikimedia Commons에서 불러옵니다. No trackers or external fonts; only person photos load from Wikimedia Commons.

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
- 인물 사진은 Wikimedia Commons의 자유 라이선스(CC0·CC BY·CC BY-SA·퍼블릭 도메인) 이미지를 사용하며, 각 사진 아래에 촬영자·라이선스·원본 링크를 표시합니다. Person photos are freely licensed Wikimedia Commons images (CC0, CC BY, CC BY-SA, public domain), credited under each photo with author, license, and source link.
