## 생활

- 공동 작업은 10 to 6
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


### 브랜치 전략
- 매주 수요일 오후 6시까지 팀 `develop` 브랜치에 PR 보내기
- 목요일날 오전 전체 팀원 리뷰, 오후 6시까지 변경
- 금요일 리뷰어에게 PR 보내기



[commit-convention]: https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716