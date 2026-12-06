# TRAY0328.github.io

[English (README.md)](README.md) · **한국어**

TRAY 작업 허브. **19개 라이브 제품·데모**와 영상·SNS 채널을 한 페이지에 모은 정적 포트폴리오입니다.

- **라이브**: <https://tray0328.github.io>
- **주력 제품**: [TRAY Control Deck](https://tray-control-deck.pages.dev) — Windows PC를 Android 스트림덱으로 (MIT)
- **릴리스**: <https://github.com/traydev0328/tray-control-deck/releases>
- **영상**: [YouTube @tray-t1j](https://www.youtube.com/@tray-t1j) · [@tray-u7e](https://www.youtube.com/@tray-u7e)

## 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 허브 페이지 (대표 제품 4, 카드 20 — 라이브 제품 19 + GitHub 카드, 영상 4, 채널 6) |
| `assets/site.css` | 페이지 스타일. 색·타이포·간격 토큰은 `assets/tokens.css`를 `@import` |
| `assets/tokens.css` | TRAY 디자인 시스템 토큰 (TRAY Office·TRAY Play와 같은 파일) |
| `assets/fonts/*.woff2` | Pretendard · Mona Sans · Sometype Mono, 페이지 글리프로 서브셋해 자체 호스팅 |
| `assets/*.webp` | 쇼케이스 카드용 제품 스크린샷 (1280×800) |
| `TRAY_VOCAL_ZERO_OFFLINE_25MB.html` | 오프라인 데모 (TRAY VOCAL ZERO) |

외부에서 불러오는 것은 유튜브 썸네일(i.ytimg.com)뿐입니다. 폰트는 자체 호스팅이라 CDN 의존이 없습니다.
GitHub Pages `main` 브랜치 루트에서 그대로 서빙합니다. 빌드 단계는 없습니다.

## 링크 유지 규칙

카드는 모두 실제 배포 주소를 가리킵니다. 카드를 고치기 전에 링크를 열어 응답을 확인하고, 제품 수치는
페이지 본문·`<meta name="description">`·이 README를 함께 갱신합니다.

## 라이선스

MIT · Copyright (c) 2026 TRAY. [`LICENSE`](LICENSE)
