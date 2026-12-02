# 은우의 독서 통장 — 로고 & PWA 아이콘 키트 (Concept A: Sticker Book)

<p align="center">
  <img src="assets/kit/eunubook-app-icon-512.png" alt="은우의 독서 통장 앱 아이콘" width="180" />
</p>

`eunubook.netlify.app`의 따뜻한 크림·허니 앰버 테마에 맞춰 제작된 공식 로고 및 웹/PWA 아이콘 세트입니다.

## 색상 팔레트
| 역할 | HEX |
|---|---|
| 배경 / 앱 아이콘 타일 (Warm Cream) | `#FFFAF0` |
| 좌측 페이지 & 칭찬 별 (Honey Amber) | `#F59E0B` |
| 우측 페이지 & 모노 포인트 (Deep Amber) | `#D97706` |
| 책등 하단 베이스 (Deep Cocoa) | `#78350F` |

## 폴더 구성
- `public/` — 앱 프로젝트의 `public/` 폴더에 바로 덮어쓸 수 있는 웹·PWA 아이콘 + `logo.svg` + `app-icon.svg`
- `assets/kit/` — 컬러/블랙/화이트/모노(`#D97706`)/정사각/파비콘/앱아이콘 원본 SVG 및 512px PNG 전체 세트

## 앱 적용 방법

### 1. 파일 복사
`public/` 폴더 안의 모든 파일을 앱 프로젝트의 `public/`(또는 정적 루트)으로 복사합니다.

### 2. `index.html` `<head>` 태그 추가
```html
<link rel="icon" href="/favicon.ico" sizes="any" />
<link rel="icon" href="/favicon.svg" type="image/svg+xml" />
<link rel="apple-touch-icon" href="/apple-touch-icon.png" />
<link rel="manifest" href="/site.webmanifest" />
<meta name="theme-color" content="#FFFAF0" />
```

### 3. 헤더 아이콘 교체 (기존 📘 이모지 대체)
```tsx
<img
  src="/app-icon.svg"
  alt="은우의 독서 통장"
  className="w-12 h-12 rounded-2xl shadow-sm border border-amber-200"
/>
```
