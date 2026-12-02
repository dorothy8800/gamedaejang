# 게임대장 — 배포·광고·게임 추가 안내

폴더 구성

```
index.html          메인 (3×3 칸: 3개 공개 + 6개 '준비 중')
about.html          소개
contact.html        문의
privacy.html        개인정보처리방침 (애드센스 쿠키 안내 포함)
404.html            없는 주소일 때 보이는 페이지
ads.txt             애드센스 소유권 확인 파일
robots.txt          검색 로봇 안내
sitemap.xml         검색엔진용 페이지 목록
assets/site.css     공통 디자인
assets/ads.js       광고 설정 (여기 한 곳만 고치면 전체 페이지에 광고가 켜져요)
games/star-runner/      별빛 러너 (index.html + thumb.jpg)
games/monggeul-ranch/   몽글 목장
games/wild-survival/    야생에서 살아남기
```

---

## 1. 배포하기 (무료, 둘 중 하나)

**Netlify (가장 쉬움)**
1. https://app.netlify.com/drop 에 접속해 가입·로그인
2. 압축을 푼 `site` 폴더를 화면에 끌어다 놓기
3. 몇 초 뒤 `무언가.netlify.app` 주소가 생겨요 → Site configuration에서 이름을 바꿀 수 있어요

**Cloudflare Pages**
1. https://dash.cloudflare.com 가입 → Workers & Pages → Create → Pages → Upload assets
2. 프로젝트 이름을 정하고 `site` 폴더를 올리기 → `이름.pages.dev` 주소가 생겨요

수정한 뒤에는 같은 프로젝트에 폴더를 다시 올리면 덮어써져요.

## 2. 도메인 연결 (애드센스 승인에 유리)

1. 가비아·카페24·Cloudflare 등에서 도메인 구입 (예: dinggames.com)
2. Netlify: Domain management → Add a domain / Cloudflare Pages: Custom domains → Set up
3. 안내에 나오는 DNS 값을 도메인 구입처에 입력
4. `robots.txt` 와 `sitemap.xml` 안의 `https://내도메인.com` 을 실제 주소로 바꾸고 다시 올리기

## 3. 애드센스 붙이기

1. https://adsense.google.com 가입 → 사이트 추가 (도메인 입력)
2. 게시자 ID(`pub-` 로 시작하는 숫자)를 확인
3. `ads.txt` 의 `pub-0000000000000000` 을 내 ID로 바꾸기
4. `assets/ads.js` 의 `CLIENT: ''` 를 `CLIENT: 'ca-pub-내숫자'` 로 바꾸기
5. 다시 배포 → 애드센스에서 "검토 요청"
6. 승인 후 광고 단위를 만들었다면 `ads.js` 의 `SLOTS` 에 광고 단위 ID를 넣기
   - `top`: 상단 바 아래 / `bottom`: 게임 아래·안내 글 위
   - 비워 두면 광고 자리는 화면에 보이지 않아요 (자동 광고만 쓰고 싶으면 비워 두면 돼요)

> 게임 화면 위나 게임 도중에 뜨는 전면 광고·보상형 광고는 일반 애드센스로는 안 되고,
> 별도 신청이 필요한 H5 Games Ads 를 승인받아야 해요.

## 4. 문의 이메일 넣기

`contact.html` 에서 `<!-- <p><b>이메일</b> your@email.com</p> -->` 줄의 `<!--` `-->` 를 지우고 주소를 넣으세요.

## 5. 새 게임 추가하기 (4번째 ~ 10번째)

1. `games/새게임이름/` 폴더를 만들고 게임 파일을 `index.html` 로, 대표 화면을 `thumb.jpg` (800×500) 로 넣기
2. 게임 파일에 기존 게임 페이지처럼 상단 바·안내 글·아래 바를 붙이기
   (`games/star-runner/index.html` 에서 `dg-nav`, `ad-slot`, `dg-guide`, `dg-foot` 부분을 복사)
3. `index.html` 에서 `새 게임 준비 중` 카드 하나를 지우고, 기존 게임 카드(`<a class="dg-card" ...>`) 하나를 복사해 이름·설명·주소를 바꾸기
4. 10번째 게임은 3×3 다음 줄에 이어서 붙어요. 카드를 하나 더 추가하면 돼요.
5. `about.html` 게임 목록과 `sitemap.xml` 에 새 주소 추가

Claude에게 "새 게임을 게임대장 사이트에 추가해줘"라고 하면 위 작업을 한 번에 해 드릴 수 있어요.

## 참고

- 게임 저장 기록은 사이트 주소마다 따로 저장돼요. 주소(도메인)를 바꾸면 기록은 새로 시작해요.
- 개인정보처리방침은 일반적인 내용으로 작성됐어요. 문의 방법이나 운영 방식이 바뀌면 함께 고쳐 주세요.
