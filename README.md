# 전국 사찰·성당 순례길 & 템플스테이 가이드 (Korea Sacred Sites & Pilgrimage Guide)

무료 정적 웹 가이드 (KO 기본 / 상단 한국어·EN 전환, `?lang=en` 지원). GitHub Pages: https://spaceid-interior.github.io/korea-sacred-guide/

## 담긴 내용
- **30곳** — 사찰·템플스테이 14곳 (33관음성지 14곳 포함) · 천주교 성지 10곳 · 순례길 6개.
- 유형 필터(전체 · 사찰/템플스테이 · 천주교 성지 · 순례길), 지역 필터(서울·경기·인천·강원·충청·전라·경상·제주·전국), 한/영 검색.
- 카드마다 **한국어 원명·원 주소 복사**, **네이버 지도·카카오맵·구글 지도** 링크, 전화 문의, 공식 안내 링크, **핵심 예절·복장 팁**.
- **방문 스탬프** — 카드에서 스탬프 체크(localStorage `sg_stamp_*`, 초기 빈 상태), 진행률 바 (n / 30 · %), 2회 탭 초기화.
- 상단·하단 **차분한 기본 예절 안내** (사찰 합장·정숙, 성당 미사 중 촬영 금지, 순례길 준비).
- 푸터 상호 링크: 여행·맛집 가이드(https://spaceid-interior.github.io/korea-travel-food-guide/?lang=ko), 국토종주 자전거길 가이드(https://spaceid-interior.github.io/korea-bike-guide/).

## 데이터 출처 (2026-12-22 확인)
- 한국불교문화사업단 — 템플스테이 운영사찰 목록 (kbuddhism.com/templelist, templestay.com), 33관음성지 순례 안내·순례 사찰 33곳 주소 (jullo.k-buddhism.kr/themes/gwaneum33, kbuddhism.com/doc?pn=33temple).
- 한국천주교주교회의 — 「전국 성지·순교 사적지·순례지 안내」 (missa.cbck.or.kr/Shrines, 최종수정 2026-07-27).
- 천주교 서울 순례길 (martyrs.or.kr), 수원교구 디딤길 (가톨릭신문 2024·2026 보도), 전주순례길 (martyr.co.kr), 해미국제성지 순례길 (haemi.or.kr), 제주교구 '거룩한 여행' (가톨릭신문 2025-09-21, santoviaggio.com).
- 가짜 사찰·성당·주소·전화번호 없음. 확인되지 않은 곳은 수록하지 않음.

## 파일
- `index.html` — 단일 정적 페이지 (인라인 CSS·JS, 외부 요청 없음)
- `favicon.svg`, `og-image.png`, `robots.txt`, `sitemap.xml`, `.nojekyll`

## 개인정보
- 개인정보(이름·전화번호·이메일·계정) 0건. 방문 스탬프는 방문자 브라우저 localStorage에만 저장.
- 광고·제휴 링크·가격 없음.

## 빌드
```
cd work/korea_sacred_web_tools && python3 build_site.py && python3 make_og.py
```
