# 체스 백과사전 · Chess Encyclopedia

한국어와 영어로 체스 용어, 전술, 메이트 패턴, 오프닝, 엔드게임, 전략, 규칙을 찾아보는 정적 웹사이트입니다.
A static Korean–English dictionary of chess terms, tactics, mate patterns, openings, endgames, strategy, and rules.

- 검색은 한국어·영어 모두 됩니다. Search works in both languages.
- 언어 전환 버튼으로 전체 UI와 항목 설명이 바뀝니다. The language toggle switches the whole UI and every entry.
- 빌드 과정이 없는 단일 `index.html`입니다. A single `index.html`, no build step.

## 로컬에서 보기 · Local preview

```bash
python3 -m http.server 8000
# http://localhost:8000
```

또는 `index.html`을 브라우저로 바로 열어도 됩니다. Or just open `index.html` in a browser.

## GitHub Pages 배포 · Deploy to GitHub Pages

1. GitHub에서 새 저장소 `chess-encyclopedia`를 만듭니다. Create a new repository named `chess-encyclopedia`.
2. 이 폴더의 파일을 푸시합니다. Push the files in this folder.

```bash
git init
git add .
git commit -m "Chess encyclopedia"
git branch -M main
git remote add origin https://github.com/spidychoipro/chess-encyclopedia.git
git push -u origin main
```

3. 저장소 **Settings → Pages → Build and deployment**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)**로 고릅니다.
   In **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/(root)**.
4. 잠시 뒤 `https://spidychoipro.github.io/chess-encyclopedia/` 에서 열립니다.
   The site appears at `https://spidychoipro.github.io/chess-encyclopedia/`.
