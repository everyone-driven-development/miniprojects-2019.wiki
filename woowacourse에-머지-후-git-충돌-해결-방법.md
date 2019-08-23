<참고> 
origin : everyone-driven-development
woowacourse : woowacourse

1. jm 계정으로 develop에서 히스토리 브랜치 만들기

- git checkout origin develop
- git pull origin develop
- git checkout -b history/nth-week

2. 기존의 develop 브랜치 지우기

- git push origin :develop
- git branch -b develop

3. woowacourse에 있는 EDD 브랜치에서 새로운 develop 브랜치 만들기

- git fetch woowacourse EDD
- git checkout -b develop FETCH_EDD
- git push origin