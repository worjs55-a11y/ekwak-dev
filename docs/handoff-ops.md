# 운영 & 개발 가이드

## 요구사항
- Node.js 20+, npm 10+

## 개발
- 설치: `npm ci`
- 실행: `npm run dev` (Turbopack)
- 타입: `npm run typecheck`
- 린트/포맷: `npm run lint`, `npm run format`

## 빌드/배포
- 빌드: `npm run build`
- 시작: `npm run start`
- 정적/이미지 캐시 정책은 `next.config.ts` 참고

## SEO/웹앱
- `src/app/sitemap.ts`, `src/app/robots.ts`, `src/app/manifest.ts` 유지관리

## 접근성/성능 체크리스트
- landmark/heading 구조, 포커스 순서 확인
- 이미지 `alt` 텍스트 제공
- CLS<0.1, FCP<1s 목표

## 문제 해결
- PowerShell 정책으로 `npm.ps1` 실행 실패 시: `npm.cmd` 사용
- 로컬 캡처(문서화) 필요 시: Playwright MCP로 `docs/images`에 전체 페이지 스크린샷 저장
