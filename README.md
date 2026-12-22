# 꿀템픽 | 살림·IT 꿀템 — 링크 허브

번호나 키워드로 살림·IT 꿀템의 구매 기준을 확인하고 쿠팡에서 보는 무료 링크 허브입니다.

- **Live**: https://glpglp-star.github.io/ggultem-pick24/
- **Instagram**: https://www.instagram.com/ggultem.pick24
- **Threads**: https://www.threads.com/@ggultem.pick24
- **쿠팡 파트너스 ID**: `AF7002670`

## 구조

- `index.html` — 단일 페이지 (스타일·스크립트 포함)
- `assets/profile.jpg` — 꿀템픽 프로필 이미지
- `assets/s01.jpg` ~ `assets/s03.jpg` — 카드 썸네일 (300×300)

## 새 링크(04~18) 추가하기

`index.html` 안 `LINKS` 배열 끝에 항목을 하나 추가합니다.

```js
{
  num: "04",
  keyword: "키워드",
  title: "상품명",
  desc: "한 줄 기준",
  thumb: "assets/s04.jpg",
  alt: "상품명 썸네일",
  url: "https://link.coupang.com/a/확정단축링크"
}
```

`assets/s04.jpg`(300×300 정사각형)를 넣고 `main` 브랜치에 커밋한 뒤 **`gh-pages` 브랜치에도 함께 푸시**하면 GitHub Pages에 자동 반영됩니다.

```bash
git push origin main
git push origin main:gh-pages   # GitHub Pages 게시 브랜치
```

> GitHub Pages 게시 소스는 `gh-pages` 브랜치(`/`)이며, `main`과 항상 같은 커밋으로 맞춰 둡니다.
가격·할인율은 넣지 않고 `실시간 가격 확인 →` 표기를 유지합니다.

> 이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다.
