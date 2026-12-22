# 제69회 경남지방SFC 겨울중고생대회 웹사이트

정적 사이트 한 장(`index.html`, CSS/JS 인라인)과 `img/`, `files/` 자산으로 이루어져 있어요. 빌드 도구는 필요 없어요.

## 로컬에서 보기

```sh
python3 -m http.server 8000
# http://localhost:8000 접속
```

## 자주 고치는 곳

| 무엇 | 어디 |
| --- | --- |
| 선택특강 구글폼 링크 | `index.html` 맨 아래 `<script>` 첫 줄 `ELECTIVE_FORM_URL` (현재 설정됨, `/viewform` 주소). 2027-01-25 08:00(KST)이 되면 버튼이 자동으로 열려요(열어 둔 페이지도 30초 안에 반영). |
| 선택특강 오픈 시각 | 바로 아래 `ELECTIVE_OPEN_AT` |
| D-day 기준 날짜 | 스크립트의 `PRE_START`, `PRE_END`, `EV_START`, `EV_END` |
| 시간표 | `#tt-board` 안 날짜별 `<div class="day">` 목록 (팜플렛 기준). 각 `<li>`의 `--s`/`--e`(시작·끝 시각, 소수 시간)가 블록 위치·높이를 정해요. 각 블록의 `a.more`는 프로그램·강사 섹션 카드(`#p-open`, `#p-evening`, `#p-lecture`, `#p-pg`, `#p-elective`, `#p-group`, `#p-assembly`, `#p-church`, `#p-close`)로 이동 |
| 오시는 길 동선 | `#smap` SVG(viewBox 780×1053, `img/map-site.webp` 픽셀 좌표). 위성사진 출처 표기(Esri, Maxar, Earthstar Geographics)는 지우지 마세요. |
| 연락처·계좌 | `#join`, `#contact` 섹션 (문자 버튼 번호는 `data-num` 속성) |
| 입회원서 | `files/apply-form.xlsx`, `files/apply-form.hwp` 를 같은 이름으로 교체 |

## 날짜 테스트용 쿼리

- `?now=2027-01-25T08:01:00%2B09:00` : 그 시각부터 시간이 흐르는 것처럼 동작(D-day·시간표 오늘 열·현재 시각 선·선택특강 버튼 모두 적용)
- `?today=2027-01-20` : 그 날짜(KST)의 지금 시각으로 흉내(D-day·시간표 오늘 열·선택특강 남은 기간 모두 적용)
- 둘 다 있으면 `?now=` 가 우선이에요.

## 이미지 메모

- 시작 모션의 글자 조각은 `img/title-pieces.webp`(조각만 모은 이미지)와 `index.html` 제목(`#ttl`) 안의 좌표로 그려요. `title.webp` 를 바꾸면 조각 이미지와 좌표도 다시 만들어야 해요. 모션 없이 보려면 `?nointro` 를 붙이세요.
- 시작 모션 속도는 `index.html` 의 CSS 변수 `--intro-speed` 한 곳에서 바꿔요(1 = 기본 약 4초, 0.5 = 두 배 빠르게, 1.5 = 더 느리게). 모든 지연·길이와 JS 종료 시점이 이 배율을 따라가요.
- `img/church-660.webp` 는 모바일용 작은 사본이에요(`church.webp` 를 바꾸면 같이 다시 만들어 주세요).
- 배경은 `img/bg.webp` 를 쓰고, WebP를 못 쓰는 브라우저는 `img/bg.jpg` 를 써요.

## GitHub Pages 배포

- 저장소: https://github.com/7s2np8ftgt-maker/gnsfc-winter (공개)
- 사이트 주소: https://7s2np8ftgt-maker.github.io/gnsfc-winter/
- `main` 브랜치의 `/ (root)` 를 배포해요. `main` 에 푸시하면 1~2분 뒤 반영돼요.
- `og:url`·`og:image`·`twitter:image` 는 위 주소의 절대경로로 들어가 있어요. 주소가 바뀌면 이것도 같이 고치세요.
- 공유 썸네일을 바꾼 뒤 카카오톡 미리보기가 안 바뀌면 카카오 공유 디버거(developers.kakao.com/tool/debugger/sharing)에서 캐시를 지워 주세요.
