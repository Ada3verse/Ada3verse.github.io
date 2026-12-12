# 3lights · AI 신호등 투표

2026 제3회 교사 개발자의 날(12/15) 「구해줘요, 교사 개발자!」 방송용 실시간 투표 앱.

- `index.html` 하나로 동작 (진행자 `#host`, 시청자 `#viewer`, 둘 다 보기 `#lab`)
- 방 이름은 주소 끝 `?room=이름` (기본 `dev1215`)
- `FIREBASE_CONFIG`가 비어 있으면 연습 모드(같은 브라우저 탭끼리만), 채우면 Firebase Realtime Database로 실시간 연결
- `database.rules.json`: Firebase 콘솔 → Realtime Database → 규칙에 붙여 넣는 보안 규칙

## Firebase 준비
1. Realtime Database 만들기, 위 규칙 게시
2. Authentication에서 익명 · 이메일/비밀번호 로그인 켜기
3. 진행자 계정을 만들고 Realtime Database `hosts/<UID>` 에 `true` 넣기
4. 웹 앱 설정값을 `index.html`의 `FIREBASE_CONFIG`에 넣기
