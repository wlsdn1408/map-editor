# 맵 배경 편집기

Godot 4 게임 맵의 배경(바닥·벽 타일 + 도트 덧칠)과 이동칸, 문을 만드는 브라우저 편집기예요.
여러 명이 같은 링크로 들어와 실시간으로 같이 편집할 수 있어요 (Firebase Realtime Database, 익명 접속).

- `index.html`: 편집기 전체
- `fb.js`: Firebase SDK 13.4.0 (app, auth, database)을 한 파일로 묶은 것

타일 시트 그림과 맵 데이터는 이 저장소에 없고 Firebase에만 저장돼요.
처음 쓸 때 "게임 폴더 연결"로 new-game 폴더를 고르면 tiles_jp의 시트가 올라가요.
