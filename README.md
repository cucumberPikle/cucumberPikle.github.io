# 오이피클 꿀템 모음 · 상품번호 검색 허브

유튜브 쇼츠(`@Cucumberpikle`)에 소개한 상품을 **상품번호**(예: `001`)나 상품명으로 바로 찾는 페이지입니다.
GitHub Pages로 배포되며, 페이지: https://ivern4461-source.github.io/

## 새 상품 추가하는 법

`products.json`의 `products` 배열에 항목 하나만 추가하고 `git push` 하면 페이지에 바로 반영됩니다.

```json
{
  "code": "002",
  "title": "상품명",
  "price": "12,900원 (2026.12.11 기준)",
  "summary": "특징1 · 특징2 · 특징3",
  "coupang_url": "https://link.coupang.com/a/...",
  "shorts_url": "https://youtube.com/shorts/...",
  "date": "2026-12-11"
}
```

- `code`: 쇼츠에서 안내하는 3자리 상품번호 (`001`, `002`, …)
- `summary`: 가운데 점(`·`)으로 구분하면 카드에 태그로 나뉘어 표시됩니다.
- `shorts_url`: 해당 상품 쇼츠 주소 (카드의 `▶ 쇼츠` 버튼)
- 딥링크: `https://ivern4461-source.github.io/?q=001` — 쇼츠 설명란·고정 댓글에 그대로 붙여 쓸 수 있습니다.

## 구성

- `index.html` — 검색 UI (외부 라이브러리 없음, 모바일 우선, 라이트/다크 자동)
- `products.json` — 상품 목록 데이터
- `.nojekyll` — GitHub Pages 빌드 단순화

## 고지

이 페이지의 링크는 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
