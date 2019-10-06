## 트리거 실행 과정

본 트리거는 클라이언트로 부터 영상 제작 요청을 위한 이미지 정보들을 모두 `Firebase-Realtime-Database` 에 작성했다는 것을 감지하고
해당 정보를 `AWS` 영상 제작 서버에 전송하는 작업

![database](https://github.com/OpenSW-Team-CONO/Gemsung-Firebase/blob/master/src/database.png?raw=true)

이미지 정보를 위와 같이 작성해 주면

![functions](https://github.com/OpenSW-Team-CONO/Gemsung-Firebase/blob/master/src/functions.png?raw=true)

트리거가 이벤트를 감지하여 `AWS` 에 영상 제작 요청을 보냄