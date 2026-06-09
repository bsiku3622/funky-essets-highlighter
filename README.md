# Highlighter

코드 스니펫을 macOS 스타일 코드 창으로 시각화하고 PNG로 내보냅니다. 발표 슬라이드·문서에 바로 붙일 수 있는 코드 이미지를 만듭니다.

## 기능

- Python · Markdown · Plain Text 지원 (Prism.js)
- Light / Dark 테마
- 고정 너비 · 자동 줄바꿈 · 종횡비 설정 · 크롭 후 휠 스크롤로 보일 영역 선택
- 파일명 직접 편집 가능
- 2× 픽셀 레이티오 PNG 저장 / 클립보드 복사
- 마지막 설정 `localStorage`에 자동 저장

## 시작하기

```bash
npm install
npm run dev
```

`http://localhost:5173`에서 열립니다.

## 스크립트

| 명령 | 설명 |
| --- | --- |
| `npm run dev` | 개발 서버 실행 |
| `npm run build` | 타입 체크 후 프로덕션 빌드 |
| `npm run preview` | 빌드 결과 미리보기 |
| `npm run lint` | ESLint 검사 |

## 기술 스택

React 19 · TypeScript · Vite · [`@studio-baeks/funky-ui`](https://www.npmjs.com/package/@studio-baeks/funky-ui) · Prism.js · html-to-image

## 배포 (Vercel)

저장소를 Vercel에 연결하면 `vercel.json` 설정대로 자동 배포됩니다. CLI로 배포하려면:

```bash
npm i -g vercel
vercel        # 프리뷰
vercel --prod # 프로덕션
```

## 라이선스

[MIT](./LICENSE)
