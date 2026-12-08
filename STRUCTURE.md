# STRUCTURE · blanc-de-jini-sample (v0.1 · 원페이지 · Mauve Atelier)

```
blanc-de-jini-sample/
├─ index.html                 단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml              name = blanc-de-jini-sample → blanc-de-jini-sample.lgt3232.workers.dev
├─ .assetsignore              img/ · _old/ · 문서 · wrangler 배포 제외 (레포에 꼭 있어야 함 · R-86)
├─ bj-marcellus-v01.woff2     영문 제목 · 워드마크(Marcellus 400 · 라틴만)
├─ bj-pretendard-v01.woff2    본문 · 한글(Pretendard 300–700 · 페이지 글자 서브셋)
├─ bj-hero.webp               헤드스파 물줄기(880×1050)
├─ bj-desk.webp               안내 데스크(720×711)
├─ bj-space.webp              식물 공간(720×589)
├─ bj-bubble.webp             버블 헤드스파(720×845)
├─ bj-gift.webp               선물 상자(900×900)
├─ bj-bowl.webp               팩 그릇(800×1033)
├─ og-bj-v01.jpg · favicon-v01.png
├─ img/                       인스타 원본 126장(손님 얼굴 · 전후 사진 포함 · 레포에 올리지 말 것) + _원문.md(네이버 · 인스타 · 인포크 · 블로그)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(워드마크 · About · Care · Head spa · Wedding · Academy · Visit · 카카오톡 상담 / 900 미만 `.snav`) → 히어로(글 / 사진 2열 · 900 미만 세로) → 01 `#about` → 02 `#care`(탭 3개) → 03 `#headspa` → 04 `#wedding` → 05 `#academy`(짙은 플럼) → `.shop` 띠 → 06 `#visit` → 마무리 → 푸터 + `.quick`(900 미만).

## 탭 가격표
- `.tabs` `role=tablist` + 버튼 `role=tab`(aria-selected · 좌우 화살표 · Home/End) · `.panel` `role=tabpanel`(JS가 `hidden`). JS 없으면 세 표 모두 보임 · 인쇄 때도 전부.
- `.panel[hidden]{display:none}` 필수(`.panel{display:grid}`가 hidden을 덮음).
- `.plist li` = 이름 `.n`(+괄호 `small`) / 가격 `.p` · 600 미만은 가격이 이름 아래로.

## 규칙
- 색: 바탕 #FAF7F6 · 블러시 #F2EAEC · 잉크 #2B1E25 · 본문 #4A3B43 · 보조 #6E5E66 · 모브 #855966 · 선 #E3D7DB · 플럼 #3A2631. 모서리 2px.
- 제목 Marcellus 400(굵기 지정 필수 · R-58) · 번호는 Pretendard(0이 O처럼 보임).
- 시간 범위 `.nw`(R-74) · 앵커 이동 JS(R-25) · 리빌 안전망 1.6s.

## 링크
- 카카오톡 채널 pf.kakao.com/_ZBlMn(메인) · 전화 0507-1332-8094 · 네이버 지도 place 1031856719 · 블로그 misokj1102 · 인스타 @blanc_de_jini · 헤드스파 @blancdejini_headspa · 스마트스토어 blancdejini
