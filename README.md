# 술자리 MBTI 논쟁 (mbti-debate)

앱팩(AppPack) 스낵 시리즈 — MBTI 성향 축(F vs T, J vs P, E vs I, N vs S)에 따라 입장이 갈리는
술자리 토론 주제 60개를 카드로 넘겨 보는 모바일 퍼스트 웹앱입니다.

- 배포: https://mbti-debate.pages.dev (Cloudflare Pages, 앱팩 공용 계정)
- 포탈: https://apppack.pages.dev
- 자매 앱: https://love-debate.pages.dev

## 기능
- Fisher-Yates 셔플 큐 + `localStorage` 방문 기록 → 한 바퀴(전체 60개) 완주 전 같은 질문이 다시 나오지 않음
- 이전 / 다음 이동, 스와이프, 키보드(←/→)
- 진행률 표시(`12 / 60`)와 진행 바
- 성향 축 필터(전체 / F vs T / J vs P / E vs I / N vs S) — 축별로 진행률과 중복 기록을 따로 관리
- 한 바퀴 완주 시 "한 바퀴 완주! 새로 섞기"
- 질문별 양쪽 투표(로컬 카운트), 질문 공유(딥링크 `?q=FT-01`)

## 구조
```
index.html        화면 + SEO 메타 + JSON-LD + 애드센스 슬롯
styles.css        스타일(라이트/다크 자동)
app.js            카드 엔진(셔플·중복방지·이동·투표·공유)
data.js           생성 파일 — tools/content.py 원본에서 build.py가 생성
privacy/ terms/   개인정보처리방침 / 이용약관
tools/content.py  콘텐츠 원본(질문·양측 입장·토론 팁)
tools/build.py    data.js 생성 + index.html의 주제 목록/개수 갱신
robots.txt sitemap.xml ads.txt
```

## 수정 방법
```bash
python3 tools/build.py     # 콘텐츠 수정 후 실행 → data.js, 주제 목록 갱신
```
정적 사이트라 빌드 서버가 필요 없습니다. 수정 후 커밋·푸시하고 Cloudflare Pages에 배포하면
저장소와 배포본이 같아집니다.

## 수익화·검색
- Google AdSense 게시자 ID `ca-pub-4000901278017603` (앱팩 공용)
- `ads.txt`, `robots.txt`, `sitemap.xml`, Open Graph, canonical, JSON-LD(WebApplication·BreadcrumbList·FAQPage)

## 콘텐츠 기준
답이 뻔한 질문은 넣지 않습니다. 각 항목은 (성향축, 질문, A측 라벨, A측 한 줄 입장, B측 라벨, B측 한 줄 입장, 토론 팁)으로
`tools/content.py`에 들어 있고, 축마다 15개씩 60개를 유지합니다. MBTI는 재미로 쓰는 도구이며
성격 진단이 아니라는 문구를 화면과 약관에 함께 표기합니다.
