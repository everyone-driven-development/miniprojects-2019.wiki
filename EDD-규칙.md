## 생활

- ~~공동 작업은 10 to 6~~
- 야근은 최대 PM 10:00 까지 (장애가 터져도 퇴근!)
- 점심은 11시 15분, 저녁은 6시 15분
- 1시간 일하고 10분 쉬기
- 주마다 페어 정하고 진행
- 서기는 돌아가면서
- 회의는 매일매일 20분
- 주간회의는 월요일
- 욕설 or 지각시 맘모스 커피사기

## 컨벤션

### Git
- 커밋 메시지는 [규칙][commit-convention] 따르기

### Java

- TDD, ATDD 지키기
- Dao (앞에만 대문자로)
- 요청과 응답 처리를 위한 Application 계층 클래스 네이밍은 `domainRequestDto`, `domainResponse` 형태로
- dto <-> entity 변환에 converter 사용
- dto로 만들땐 `toDto`, entity로 만들땐 `toEntity`
- RequestDto에선 `null` 확인, vaildation은 VO에서 확인
- 예외는 controller advice의 exception handler에서 처리
- 예외 응답일 땐 예외 객체 vo 리턴 (result, message)
- 정상 응답일 땐 `domainResponse` 리턴
- Wildcard import 사용하지 않기
https://reiphiel.tistory.com/entry/Intellij-java-prevent-wildcard-import (방법)
- Service는 InternalService, Service로 분리



### HttpStatus

* 정상 로그인 시 :  Ok(200)
* 정상 로그아웃 시 : Ok(200) 
* 정상 비디오, 유저 생성 : Created(201)
* 정상 비디오, 유저 수정 : Ok(200)
* 정상 비디오, 유저 조회  : OK(200)
* 정상적인 비디오, 삭제 : NoContent(204)
* 비디오, 유저 찾기 실패 : NotFound(404)
* 유튜브 아이디를 입력하지 않을 때: BadRequest(400)
* 비디오 게시글 제목, 내용등을 적지 않았을 때 : BadRequest(400)
* 가입된 유저가 다른 유저의 수정,삭제를 시도할 때 :  Forbbiden(403)
* 비 로그인 유저가 다른 유저의 정보를 조회 할 때 : Unauthorized(401)
* 가입되지 않은 유저가 가입되지 않은 유저 수정, 삭제를 시도할 때 : Unauthorized(401)
* 가입되지 않은 유저가 가입된 유저 수정, 삭제를 시도할 때 : Unauthorized(401)

### 브랜치 전략
- 매주 수요일 오후 6시까지 팀 `develop` 브랜치에 PR 보내기
- 기능구현은 `feaure/[기능 이름]` 브랜치로 생성
- issue해결은 `issue/[이슈 번호]` 브랜치로 생성
- feedback은 `feedback/ [피드백 이슈 번호]/피드백 반영하는 크루 닉네임]` 브랜치로 생성
- 주차별로 merge가 되면 주차별 history 브랜치 생성 `history/Nth-week`로 한다.
- 목요일날 오전 전체 팀원 리뷰, 오후 6시까지 변경
- `feature` branch 가 `develop`에 merge할 때에는 squash merge로 한다.
- squash merge를 진행할 떄에는 내용을 한글로 feature기능을 설명한다.
- 금요일 리뷰어에게 PR 보내기




[commit-convention]: https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716