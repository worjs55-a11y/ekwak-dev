# 아키텍처 & 라우팅

## 디렉터리 구조
- `src/app/layout.tsx`: 루트 레이아웃, `ThemeProvider`, `Header`, `Footer`
- `src/app/page.tsx`: 홈
- `src/app/about/page.tsx`: 소개
- `src/app/projects/page.tsx`: 프로젝트 목록
- `src/app/contact/page.tsx`: 연락
- `src/app/robots.ts`, `src/app/sitemap.ts`, `src/app/manifest.ts`: SEO/웹앱 메타

## 메타데이터
```ts
export const metadata: Metadata = {
  title: "Ekwak Dev - Portfolio",
  description: "포트폴리오 사이트",
  robots: { index: true, follow: true, googleBot: { index: true, follow: true, 'max-image-preview': 'large', 'max-snippet': -1, 'max-video-preview': -1 } }
};
```

## 라우팅 규칙 (App Router)
- 폴더 = 세그먼트, `page.tsx` = 라우트 엔트리
- 동적 세그먼트: `[slug]`, 정적 파라미터 생성은 `generateStaticParams`
- 라우트 핸들러: `route.ts`에서 `export async function GET()`

## 보안/헤더 (`next.config.ts`)
- 공통 시큐리티 헤더 및 정적 자산 캐시 설정 적용

## 테마
- `next-themes`로 시스템/수동 전환, `attribute="class"`
- 초기 FOUC 방지: 마운트 후 렌더링

## 애니메이션
- `framer-motion` 기반 섹션 인터랙션. 레이아웃/섹션 컴포넌트에서 모션 props 사용
