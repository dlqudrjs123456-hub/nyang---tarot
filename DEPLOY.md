# 배포 정보 (2026-12-06)

- 저장소: https://github.com/dlqudrjs123456-hub/nyang---tarot (public, main)
- 공개 주소: https://dlqudrjs123456-hub.github.io/nyang---tarot/
- 유튜브 유입용: https://dlqudrjs123456-hub.github.io/nyang---tarot/?source=youtube_shorts
- 공유 링크 유입: https://dlqudrjs123456-hub.github.io/nyang---tarot/?source=share
- Pages 설정: Source = Deploy from a branch, Branch = main, Path = / (root), HTTPS 강제 켜짐
- 배포 파일: `index.html`, `cat-avatar.png` (외부 CDN 참조 0개)

## 주의
- 저장소 이름이 `nyang---tarot`(하이픈 3개)입니다. Pickle의 GitHub 앱에는 저장소 이름 변경 권한이 없어
  사용자가 Settings > Repository name에서 직접 바꿔야 합니다. 이름을 `nyang-tarot`으로 바꾸면
  공개 주소도 `https://dlqudrjs123456-hub.github.io/nyang-tarot/`로 함께 바뀌고, 이전 주소는 리다이렉트됩니다.
  (이름을 바꾸면 `index.html`의 `CONFIG.SITE_URL`도 같이 고쳐 주세요.)
- Pickle의 GitHub 앱 권한: contents/issues/pull_requests/actions write. 저장소 생성·이름 변경·Pages 설정은 불가(403).
  따라서 새 저장소 생성, Pages 켜기, 워크플로 파일 push(.github/workflows)는 사용자만 할 수 있습니다.

## 즉시 결제·열람 (2026-12-06 변경)
- 3장 심화 리딩 모달은 이제 **신청서(닉네임·연락처) 없이** 결제/코드로 바로 열립니다.
  - `CONFIG.PAYMENT_URL`에 결제 링크(PG·토스·카카오페이 등)를 넣으면 `💳 3,900원 결제하고 바로 열기` 버튼이 그 주소로 열립니다.
  - 비어 있으면 모달 안에 “PG 연결 준비 중” 안내가 뜨고, 아래 **열람 코드** 입력이 강조됩니다.
  - 결제 후 돌아온 주소에 `?paid=1`(또는 `true`/`yes`)이 붙으면 자동으로 열리고, 파라미터는 주소에서 지워집니다.
- 열람 코드: `CONFIG.UNLOCK_CODES` (기본 `['NYANG3900', 'NYANG777']`, 대소문자·공백·하이픈 무시).
- 열린 상태는 세션 단위로 유지됩니다: `sessionStorage`의 `nyangtarot.v1.paid.unlock`(결제·코드),
  푸터 `🔓 미리보기`는 `nyangtarot.v1.test.unlock`으로 따로 저장돼 서로 영향을 주지 않습니다.

## 측정 (GA4 · 로컬 통계)
- `index.html`의 `CONFIG.GA_MEASUREMENT_ID`가 비어 있으면 외부 요청이 전혀 없습니다.
  GA4 측정 ID(`G-XXXXXXXXXX`)를 넣으면 그때만 gtag 스크립트를 불러옵니다.
- 퍼널 이벤트: `page_view` · `card_drawn` · `result_shared` · `deep_reading_clicked` ·
  `payment_modal_opened` · `payment_clicked` · `reading_unlocked` · `code_rejected`
- 로컬 집계는 `localStorage`의 `nyangtarot.v1.stats.*`에 쌓이고,
  푸터의 `🔓 미리보기(테스트용 잠금 해제)`를 켜면 푸터에 오늘/누적 숫자가 보입니다.
- 1장 결과의 `📤 결과 공유하기`는 `navigator.share`가 없거나 실패하면 페이지 안 복사 시트로 대체됩니다.

## 사이트 내용 수정 시
1. `apps/nyang-tarot/index.html` 수정 (미니앱도 `mini-app update`로 갱신)
2. `cp apps/nyang-tarot/index.html repos/nyang-tarot/index.html`
   (이미지 `cat-avatar.png`도 함께 복사)
3. `cd repos/nyang-tarot && git add -A && git commit -m "..." && git push`
4. 약 1분 뒤 Pages 자동 재빌드
