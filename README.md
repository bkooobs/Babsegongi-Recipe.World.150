# 밥세공기 | 집밥레시피 — 세계요리 편 150선

두오 · 루코 · 판미와 함께하는 모바일 레시피북 《밥세공기 집밥레시피 · 세계요리 편》 전 3권 150선입니다.

- 제1권 양식 50선 · 제2권 일식 50선 · 제3권 중식 50선
- 카테고리 탭(`전체 150 · 양식 50 · 일식 50 · 중식 50 · ♥ 찜`)과 세부 카테고리 칩
- 메뉴명 · 재료명 · 소개글 검색
- 레시피 상세: 요리 사진, 재료 체크리스트, 조리 순서(불 세기 · 시간 강조), 실패 방지 꿀팁(불 세기·시간 / 맛의 원리 / 실패 복구 / 보관·재가열), 이전·다음 레시피 이동
- 찜 목록 (`localStorage` 키 `babsegongi_world_150_favs`)

## 구성

```
index.html            단일 페이지 앱 (레시피 150선 데이터 내장)
.nojekyll             GitHub Pages Jekyll 비활성화
assets/
  cover_v1.png        제1권 양식 50선 표지 (600×848)
  cover_v2.png        제2권 일식 50선 표지 (600×848)
  cover_v3.png        제3권 중식 50선 표지 (600×848)
  og_cover.png        공유 이미지 (1200×630)
  icon-512.png        앱 아이콘 (512×512)
  group_clean.png     공식 목조 주방 삼총사 단체컷
  trio_official.png   공식 두오 · 루코 · 판미 삼총사 컷
  duo_front.png       두오
  ruko_front.png      루코
  panmi_front.png     판미
images/
  sheet-v1-1.jpg ~ sheet-v3-2.jpg   권별 요리 사진 스프라이트 (5×5, 25칸씩)
```

모든 이미지 경로는 GitHub Pages 상대 경로(`./assets/...`, `images/...`)입니다.

## 로컬에서 보기

```bash
cd work/babsegongi_recipe_world_150
python3 -m http.server 8000
# 브라우저에서 http://127.0.0.1:8000/ 열기
```

## 배포 (GitHub Pages)

- 저장소: `https://github.com/bkooobs/Babsegongi-Recipe.World.150` (`main` 브랜치 루트)
- 저장소 **Settings → Pages → Build and deployment**: Source `Deploy from a branch`, Branch `main` / `/ (root)` → Save
- 공개 주소: `https://bkooobs.github.io/Babsegongi-Recipe.World.150/`

## 안내

- 브랜드 톤: 아이보리 `#F8F2E7` × 에스프레소 `#2B211A` × 버밀리온 `#C0412E`
- 수록 요리 사진은 AI 생성 이미지입니다 · 무단 배포 금지
- 문의 · 인스타그램: [@bab.segongi](https://www.instagram.com/bab.segongi/)
