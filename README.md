# kids-reading-list

6~7세·초등 권장도서 400권을 교보문고·예스24에서 책 제목으로 바로 검색할 수 있는 정적 바로가기 페이지입니다.

- 주소: https://rachelk523rnd.github.io/kids_reading_list/
- 구성: `index.html` 단일 파일 (외부 스크립트 없음). 제목용 세리프 웹폰트 **Noto Serif KR**(Google Fonts, `display=swap`)만 불러오고, 못 불러오면 로컬 명조(AppleMyungjo·Batang·Nanum Myeongjo 등)로 폴백합니다. 책 표지는 교보문고 공개 이미지(`contents.kyobobook.co.kr`)를 카드별로 불러오며, 이미지를 못 불러오면 준비된 CSS 북커버가 대신 보입니다.
- 디자인: Claude 에디토리얼 테마 — 웜 페이퍼(`#FAF9F5`) 바탕 · 테라코타(`#C6613F`) 포인트 · 세리프 제목 + 산세리프 본문, 다크 모드(`#1A1918`, `#D97757`) 지원
- 책 카드: `#b01` ~ `#b400` (연령 4구간 × 100권)
- 각 카드에 교보문고 검색 링크(`search.kyobobook.co.kr`)와 예스24 검색 링크(`yes24.com`)가 책 제목으로 연결됩니다.
- 연령 탭, 주제 필터, 제목·저자·출판사 검색을 지원합니다.
- 상단 **책장 / 가이드** 2탭: `가이드` 탭에 연령별 독서 지도 방법과 무료 eBook & 전자도서관 9곳을 담았습니다.
  - 가입 없이 바로 보기(영어 eBook 7곳): Storyline Online · Unite for Literacy · Bay Readers(뉴질랜드) · Better Start Literacy Approach(뉴질랜드) · Book Dash · Starfall · ICDL
  - 무료 가입 후 이용 2곳: Oxford Owl(영어 eBook) · 온책방(교보문고 국내 전자도서관)
  - 뉴질랜드 교육부 공식 Ready to Read Phonics Plus 자료실(Tāhūrangi)은 연말연시 보안 조치로 2027-01-05까지 접속이 제한됩니다.
- 읽음 체크는 피클 미니앱 ‘우리 아이 독서노트’에 저장되며, 이 페이지에는 개인정보나 저장 기능이 없습니다.
- 표지 이미지 출처: 교보문고 (개인·가족용 비영리 책장)
