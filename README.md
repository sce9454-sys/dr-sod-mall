# 닥터SOD 멤버스 몰

닥터SOD 멤버스 몰 — 회원 전용 프라이빗 스토어입니다.

- 회원 전용으로 운영되는 폐쇄형 스토어 페이지입니다.
- 검색엔진에 노출되지 않도록 `robots.txt`와 `noindex` 메타 태그를 적용했습니다.
- GitHub Pages 배포 주소: https://sce9454-sys.github.io/dr-sod-mall/
- 홈 화면에 설치해 앱처럼 쓰는 **PWA**(웹앱)로 동작합니다. (Android Chrome / iPhone Safari에서 "홈 화면에 추가")

## 파일 구성

- `index.html` — 몰 페이지 (단일 파일)
- `manifest.json` — PWA 매니페스트 (앱 이름·색상·아이콘)
- `sw.js` — 서비스 워커 (network-first, 오프라인 시 캐시 폴백, 캐시 `dr-sod-mall-v1`)
- `icon-192.png`, `icon-512.png` — 앱 아이콘
- `icon-512-maskable.png` — 안전 여백을 둔 마스커블 아이콘
- `apple-touch-icon.png` — 아이폰 홈 화면용 아이콘 (180×180)
- `robots.txt` — 검색엔진 크롤링 차단
