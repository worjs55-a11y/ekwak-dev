# ekwak-dev 인수인계 개요

본 문서는 프로젝트 구조, 실행 방법, 페이지 맵, 기술 스택, 운영/배포, 코드 규칙을 요약합니다. 상세 세부는 각 하위 문서를 참고하세요.

## 프로젝트 개요
- **프레임워크**: Next.js 15 (App Router), React 19, TypeScript
- **스타일**: Tailwind CSS v4, next-themes
- **애니메이션**: Framer Motion
- **유효성 검증**: Zod

## 실행
- 개발: `npm run dev`
- 빌드: `npm run build`
- 시작: `npm run start`
- 품질: `npm run lint`, `npm run typecheck`, `npm run format`

## 페이지 맵
- `/` 홈
- `/about` 소개
- `/projects` 프로젝트
- `/contact` 연락

## 스크린샷
- 홈: ![home](./images/home.png)
- 소개: ![about](./images/about.png)
- 프로젝트: ![projects](./images/projects.png)
- 연락: ![contact](./images/contact.png)

## 기술 스택 참고
- Next.js App Router: 레이아웃/페이지, 메타데이터, 라우트 핸들러
- Tailwind v4: CSS-first 설정(`@import "tailwindcss"`, `@theme`), 유틸리티/레이어
- next-themes: App Router에서 `ThemeProvider`와 `attribute="class"`
- Zod: `z.infer`로 타입 추론, 입력/출력 분리 (`z.input`/`z.output`)

## 운영/보안
- `next.config.ts` 헤더: HSTS, X-Content-Type-Options, X-Frame-Options, X-XSS-Protection, Referrer-Policy, Permissions-Policy
- 이미지/정적 자산 캐시: Cache-Control immutable

## 코드 규칙
- App Router 디렉터리 구조 유지 (`src/app/...`)
- 서버 컴포넌트 기본, 클라이언트 전용 시 `"use client"`
- 접근성: landmark/aria, 키보드 포커스 고려
- 다크/라이트 테마 FOUC 방지: 마운트 후 렌더
