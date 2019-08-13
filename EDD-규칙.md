### 생활

- 10 to 6 근무시간
- 주마다 페어 정하고 진행
- 서기는 돌아가면서
- 회의는 매일매일 20분
- 주간회의는 월요일
- 욕하면 맘모스 커피사기
- 지각하면 맘모스 커피사기

### 컨벤션
- 커밋은 https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716 따르기
- [] 내용
- tdd, atdd 지키기
- Dao (앞에만 대문자로)
- domainRequestDto, domainResponse
- convertor 사용 (dto <-> entity)
- dto로 만들땐 toDto, entity로 만들땐 toEntity
- RequestDto에선 null 확인, vaildation은 VO에서 확인
- 예외는 exception handler 사용
- 예외 응답일 땐 예외 객체 vo 리턴 (result, message)
- 정상 응답일 땐 domainResponse 리턴

### 브랜치 전략
- 수요일 오후 6시까지 팀 develop 브랜치에 pr 보내기
- 목요일날 오전 전체 팀원 리뷰, 오후 6시까지 변경
- 금요일 리뷰어에게 pr 보내기