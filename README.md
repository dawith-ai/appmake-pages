# appmake-pages — docu · palette 라이브 데모와 법적 페이지

`appmake`로 만든 두 앱(docu, palette)의 웹 데모와 스토어 심사용 법적 페이지를 GitHub Pages로 호스팅하는 정적 레포.

## 주요 기능

- docu 라이브 데모 — `/docu` 에 PDF 처리 웹앱 빌드 산출물 배포 (`pdf.worker` 동봉)
- palette 라이브 데모 — `/palette` 에 색상 팔레트 앱 배포
- 앱별 법적 페이지 — 각 앱 폴더의 `privacy.md`·`terms.md` (앱 스토어 심사 제출용 링크)
- PWA 설치 지원 — 앱별 `manifest.webmanifest`
- 빌드 산출물 그대로 서빙 — `.nojekyll`로 Jekyll 처리를 끈다
