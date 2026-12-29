# 도깨비판

![도깨비판](public/cover.jpg)

화투로 족보를 만들어 도깨비의 판돈을 넘기는 로그라이크 덱빌더입니다. 고를 외칠수록 배수가 커지고, 실패하면 판을 통째로 잃습니다. 족보 17종, 탈 28종, 주술 14종, 장신구 8종, 도깨비 12종이 있고 날마다 같은 판을 겨루는 오늘의 판이 있습니다.

## 실행

Node.js 24 기준입니다. 빌드 과정은 없습니다.

```sh
npm install
npm run dev      # http://localhost:8787
npm test
npm run deploy   # Cloudflare 로그인 필요, https://dokkaebi-hwatu.qlqlf2226.workers.dev/
```

그림과 소리는 코드로 만들고, 진행 상황은 브라우저의 `localStorage`에 저장합니다. 글꼴은 Google Fonts의 OFL 글꼴에서 쓰는 글자만 추려 `public/shared/fonts/`에 둡니다. 화면 문구를 바꾸면 `npm run fonts`로 다시 추립니다. 주소 끝에 `?debug`를 붙이면 콘솔에서 `window.__game`으로 상태를 볼 수 있습니다.

## 구조

- `public/engine.js`: 화면과 분리된 규칙. 시드가 같으면 같은 판이 나옵니다.
- `public/art.js`: 화투패, 탈, 도깨비 그림
- `public/main.js`: 화면과 조작
