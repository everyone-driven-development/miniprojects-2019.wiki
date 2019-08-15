### video
|      | 필드 이름  | 데이터 타입 | 설명               |
| ---- | ---------- | ----------- | ------------------ |
| 1    | id         |             | 고유 번호          |
| 2    | youtubeId  |   string    | 유투브 동영상 번호 |
| 3    | title      |   string    | 제목               |
| 4    | contents   |   string    | 내용               |
| 5    | createDate |   string    | 생성 날짜 (2019081317)          |

### Error
|      | 필드 이름 | 데이터 타입 | 설명          |
| ---- | --------- | ----------- | ------------- |
| 1    | result    | string      | error or fail |
| 2    | message   | string      | 오류 메세지   |

### api
|      | metnod type | url            | param  |             | default | body      | return                  | 설명                    |
| ---- | ----------- | -------------- | ------ | ----------- | ------- | --------- | ----------------------- | ----------------------- |
| 1    | GET         | /videos        | filter | date / view | date    |           |                         | 목록조회                |
|      |             |                | page   | int         | 1       |           |                         |                         |
|      |             |                | limit  | int         | 5       |           |                         |                         |
| 2    | GET         | /videos/create |        |             |         |           |                         | 동영상 생성 페이지 이동 |
| 3    | POST        | /videos        |        |             |         | youtubeId | redirect : /videos/{id} | 동영상 생성             |
|      |             |                |        |             |         | title     |                         |                         |
|      |             |                |        |             |         | contents  |                         |                         |
| 4    | GET         | /videos        | id     |             | 필수    |           |                         | 동영상 상세페이지       |
