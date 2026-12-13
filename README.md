# GPS Link (lte-gps-map)

> LTE GPS 단말의 위치를 HTTPS로 받아 지도에 보여주는 웹앱 + 수신 API
> A web app and receiver API that shows LTE GPS tracker positions on a live map

**🔗 Demo:** https://lte-gps-map.vercel.app

## 소개 / Overview

GPS 단말이 LTE로 보내는 좌표를 Vercel 서버리스 API가 받아 Upstash Redis에 저장하고, 모바일·PC 브라우저의 지도에서 최신 위치를 보여줍니다.
A Vercel serverless API receives coordinates sent over LTE, stores them in Upstash Redis, and the browser map displays the latest position.

```
GPS 단말 ─LTE/HTTPS→ /api/location ─→ Upstash Redis ←─ 지도 화면 (5초 폴링)
GPS device            Vercel Function                    Leaflet map (5s polling)
```

## 주요 기능 / Features

- 내 위치 표시, URL 좌표(`?lat=&lng=`) 표시, 공유 URL 복사 / My location, URL coordinates, share link
- 장치별 최신 좌표 저장·조회 API, 전송 키 검증, 좌표 범위 검증 / Per-device latest-position API with key and range validation
- 고도·배터리 선택 수신 / Optional altitude & battery
- TM800 단말 수신 경로 (`/radlot/data`) / TM800 tracker endpoint
- 회원 로그인(scrypt 해시, HttpOnly 쿠키 세션) / Member login with scrypt hashing and HttpOnly cookies
- 동의 기반 방문자 위치 공유 + 관리자 화면 / Consent-based visitor sharing with an admin view
- 단위 테스트 (`npm test`) / Unit tests

## 기술 스택 / Tech Stack

JavaScript (ESM) · Vercel Functions & Routing Middleware · Upstash Redis · Leaflet + OpenStreetMap

## 실행·배포 / Run & Deploy

```bash
npm test                 # 단위 테스트 / unit tests
npx vercel dev           # 로컬 실행 / local dev
```

환경 변수, API 사용법, 운영 방법은 **[docs/GUIDE.md](docs/GUIDE.md)** 를 참고하세요.
Environment variables, API usage, and operations are documented in [docs/GUIDE.md](docs/GUIDE.md).

## 문서 / Docs

- [운영 가이드 / Operations guide](docs/GUIDE.md)
- [TM800 단말 설정 / TM800 setup](TM800.md)
- [개발 일지 / Dev log](docs/dev-log)
