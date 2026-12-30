# 환승인생 v3 웹 화면 (개인 고도화)

로그인 토큰을 Access 토큰과 Refresh 토큰으로 나누면서 화면 쪽을 함께 고친 저장소입니다. 서버 설명은 [lifeproject-backend-v3](https://github.com/msjbkim03-svg/lifeproject-backend-v3)에 있습니다. 환승인생은 게임 '80억분의 1'에서 영감을 받아 만든 팀 프로젝트입니다.

- **배포 주소**: https://www.nextlife.now
- **기술**: React 19, Vite, Axios, STOMP

> **커밋 작성자 안내**: 팀 코드(2026.12.03까지)에 제 작업 커밋 `1be7819`(2026.12.11)를 더한 저장소입니다. 이 저장소의 `김민승` 커밋은 2차 저장소의 `재영` 커밋과 같은 작업입니다.

## 바꾼 것

| 부분 | 내용 | 코드 |
|---|---|---|
| 토큰 재발급 | 서버가 401을 주면 토큰을 새로 받아 원래 요청을 한 번만 다시 보냄 | `src/api/api.js` |
| 동시 요청 | 여러 요청이 한꺼번에 만료돼도 재발급은 한 번만 | `src/api/api.js` |
| 탭 여러 개 | Web Locks API로 탭끼리 차례를 지켜 같은 쿠키를 두 번 쓰지 않음 | `src/api/api.js` |
| 채팅 | 연결하기 전에 만료된 토큰을 새로 받음 | `src/pages/chat/useChat.js` |

## 실행 방법

```bash
npm install
npm run dev      # http://localhost:5173
```

로컬 서버를 쓰려면 `.env.development.local`에 `VITE_API_URL=http://localhost:8080`을 적습니다.
