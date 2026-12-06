# 배포 정보 (2026-12-07 갱신)

- 저장소: https://github.com/dlqudrjs123456-hub/nyang---tarot (public, main)
- 공개 주소: https://dlqudrjs123456-hub.github.io/nyang---tarot/
- 유튜브 유입용: https://dlqudrjs123456-hub.github.io/nyang---tarot/?source=youtube_shorts
- 공유 링크 유입: https://dlqudrjs123456-hub.github.io/nyang---tarot/?source=share
- Pages 설정: Source = Deploy from a branch, Branch = main, Path = / (root), HTTPS 강제 켜짐
- 배포 파일: `index.html`, `cat-avatar.png`
- 외부 요청: 구글 애드센스 스크립트 1개(아래 참고). GA4는 ID를 넣을 때만 붙습니다.

## 주의
- 저장소 이름이 `nyang---tarot`(하이픈 3개)입니다. Pickle의 GitHub 앱에는 저장소 이름 변경 권한이 없어
  사용자가 Settings > Repository name에서 직접 바꿔야 합니다. 이름을 `nyang-tarot`으로 바꾸면
  공개 주소도 `https://dlqudrjs123456-hub.github.io/nyang-tarot/`로 함께 바뀌고, 이전 주소는 리다이렉트됩니다.
  (이름을 바꾸면 `index.html`의 `CONFIG.SITE_URL`도 같이 고쳐 주세요.)
- Pickle의 GitHub 앱 권한: contents/issues/pull_requests/actions write. 저장소 생성·이름 변경·Pages 설정은 불가(403).
  따라서 새 저장소 생성, Pages 켜기, 워크플로 파일 push(.github/workflows)는 사용자만 할 수 있습니다.

## 3장 심화 리딩 = 전면 무료 (2026-12-07 변경)
- 결제·열람 코드·잠금 UI를 모두 걷어냈습니다. `3,900원 결제` 버튼, 열람 코드(`NYANG3900` 등),
  푸터의 테스트용 잠금 해제, 결제 모달이 페이지에서 사라졌습니다.
- `🐾 세 장 무료로 뽑기` 한 번이면 1·2·3장이 모두 열리고, 바로 아래에 3장 리포트가 나옵니다.
- 남은 수익 구조는 **애드센스 + 쿠팡 파트너스**입니다.

## 애드센스
- `<head>`의 `<title>` 바로 뒤에 두 줄이 들어 있습니다.
  - `<meta name="google-adsense-account" content="ca-pub-6994157936075128">`
  - `<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-6994157936075128" crossorigin="anonymous"></script>`
- 애드센스 사이트 승인·광고 단위 설정은 애드센스 계정에서 사용자가 직접 해야 합니다.
  (스크립트만 넣으면 자동 광고가 켜져 있는 계정에서는 바로 노출됩니다.)
- Pickle 미니앱 화면은 네트워크가 막혀 있어 이 스크립트는 앱 안에서 로드되지 않습니다. 웹페이지만 해당됩니다.

## 쿠팡 파트너스 추천템 — 실제 연결됨 (2026-12-07 02:30 KST)

| 키 | 상품 | 단축 URL |
|---|---|---|
| treat | 챠오츄르 이나바 버라이어티 짜먹는 간식 40p, 참치 (21,180원) | https://link.coupang.com/a/jgEbNoZRxA |
| toy | 펫츠몬 고양이 장거리 1.8m 4단 깃털 낚싯대, 블랙 (4,900원) | https://link.coupang.com/a/jgEdvGDGbk |
| bed | 딩동펫 고양이 공룡알 숨숨 하우스, 그레이 (15,420원) | https://link.coupang.com/a/jgEfjy9jLU |

- 커밋 `4d9b946`, 미니앱 `63f8bf78-10d2-410e-99c3-22d7294132ed` 갱신 완료. 세 칸 모두 `↗` 링크로 열립니다.

### 원래 구조
- 3장 리포트 아래 `🐾 오늘의 냥집사 추천템` 3칸: `CONFIG.COUPANG_LINKS`의 `treat`(츄르·동결건조),
  `toy`(낚시대 장난감), `bed`(숨숨집)에 파트너스 단축 링크를 넣으면 그 칸이 새 창 링크로 바뀝니다.
- 비어 있는 칸은 `🕐` 아이콘과 "지금 준비 중이에요" 토스트로 안내합니다.
- 하단에 쿠팡 파트너스 대가성 문구가 고정으로 들어 있습니다:
  "이 포스팅은 쿠팡 파트너스 활동의 일환으로, 이에 따른 일정액의 수수료를 제공받습니다."

## 측정 (GA4 · 로컬 통계)
- `index.html`의 `CONFIG.GA_MEASUREMENT_ID`가 비어 있으면 GA4 요청은 없습니다.
  GA4 측정 ID(`G-XXXXXXXXXX`)를 넣으면 그때만 gtag 스크립트를 불러옵니다.
- 퍼널 이벤트: `page_view` · `card_drawn` · `result_shared` · `deep_reading_clicked` · `deep_drawn`
- 로컬 집계는 `localStorage`의 `nyangtarot.v1.stats.*`에 쌓입니다(화면에는 표시하지 않음).
- 1장 결과의 `📤 결과 공유하기`는 `navigator.share`가 없거나 실패하면 페이지 안 복사 시트로 대체됩니다.

## 사이트 내용 수정 시
1. `apps/nyang-tarot/index.html` 수정 (미니앱도 `mini-app update`로 갱신)
2. `cp apps/nyang-tarot/index.html repos/nyang-tarot/index.html`
   (이미지 `cat-avatar.png`도 함께 복사)
3. `cd repos/nyang-tarot && git add -A && git commit -m "..." && git push`
4. 약 1분 뒤 Pages 자동 재빌드
