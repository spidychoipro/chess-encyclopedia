**한국어** · [English](README.en.md)

# 체스 백과사전

한국어와 영어로 체스 용어, 전술, 메이트 패턴, 오프닝, 엔드게임, 전략·폰 구조, 규칙, 인물·사건을 찾아보는 사전형 웹사이트입니다.

**사이트:** https://spidychoipro.github.io/chess-encyclopedia/

## 특징

- 본문 항목 721개, 8개 분류(용어·개념, 전술, 메이트 패턴, 오프닝, 엔드게임, 전략·폰 구조, 규칙·특수 수, 인물·사건)
- ECO 오프닝 3,865개를 이름·ECO 코드(예: `B90`)·수순(예: `e4 c5`)으로 검색 가능
- 한국어·영어 검색 모두 지원. 초성 검색(예: `ㅋㅅㄹ`), 별명·동의어 검색(예: 네 수 메이트)도 됩니다
- 한국어/영어 전환과 다크 모드, 목차·색인 사이드바, 오늘의 항목, 최근 찾아본 항목·저장한 항목 전체 보기(`#saved`, 브라우저에만 저장)
- 보드 다이어그램 70개, 인물 사진 31장
- 추적기·외부 폰트가 없습니다. 인물 사진만 Wikimedia Commons에서 불러옵니다

## 로컬에서 보기

빌드 과정이 없는 단일 `index.html`입니다. 브라우저로 바로 열거나, 로컬 서버로 띄울 수 있습니다.

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 구조

- `index.html` — 사이트 전체(마크업, 스타일, 데이터, 검색 로직)가 들어 있는 단일 파일
- `.nojekyll` — GitHub Pages가 파일을 그대로 서빙하게 하는 표시 파일
- `README.md` / `README.en.md` — 이 문서의 한국어판과 영어판

## 수정할 때 주의

보안 정책(CSP)은 인라인 스크립트·스타일의 SHA-256 해시만 허용합니다(`unsafe-inline` 없음). `index.html`의 `<script>`나 `<style>` 내용을 수정하면, 파일 위쪽 CSP 메타 태그의 해시도 다시 계산해야 합니다. 해시가 맞지 않으면 브라우저가 스크립트·스타일 실행을 막습니다.

## 데이터 출처

- ECO 오프닝 목록(코드·이름·수순)은 Lichess [chess-openings](https://github.com/lichess-org/chess-openings) 데이터(CC0)를 사용합니다.
- 인물 사진은 Wikimedia Commons의 자유 라이선스(CC0·CC BY·CC BY-SA·퍼블릭 도메인) 이미지를 사용하며, 각 사진 아래에 촬영자·라이선스·원본 링크를 표시합니다.
- 규칙 설명은 [FIDE 체스 규정](https://handbook.fide.com/chapter/E012023)을 따릅니다.
