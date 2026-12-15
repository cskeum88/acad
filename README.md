# ACAD-MCP 소개 페이지

**https://cskeum88.github.io/acad/**

AI 코딩 에이전트가 코드를 쓰기 전에 설계부터 하게 만드는 툴킷, ACAD-MCP의 소개 페이지 원본입니다.
도구 자체는 npm 패키지로 배포됩니다: https://www.npmjs.com/package/acad-mcp

```bash
npx -y acad-mcp@latest install
```

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 페이지 전체 (CSS · 스크립트 포함, 빌드 과정 없음) |
| `img/` | 적용 사례 문서의 첫 쪽, 저서 표지, 공유용 미리보기(`og.png`) |
| `favicon.svg` | 탭 아이콘 |
| `favicon.ico` | 탭 아이콘 — SVG를 지원하지 않는 브라우저용 (16 · 32 · 48px) |
| `apple-touch-icon.png` | iPhone · iPad 홈 화면 아이콘 (180px) |

적용 사례(캠퍼스 이동수단 공유 시스템)의 문서 · 코드 · 발표자료는 https://github.com/cskeum88/acad-exercise 에 있습니다.

## 고치기

`index.html` 을 고쳐 `main` 에 push 하면 GitHub Pages가 1분 안팎에 다시 게시합니다.
로컬에서는 파일을 브라우저로 열면 됩니다.
