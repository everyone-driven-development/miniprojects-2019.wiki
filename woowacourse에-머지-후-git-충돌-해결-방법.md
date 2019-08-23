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

4. 진행중이던 branch들 rebase하기

- git log --online #변경할 branch 확인
- git rabase --onto FETCH_HEAD [부모]

5. 진행중이던 branch 다시 push하기

- git push -f [branch 이름]

- git fetch woowacourse EDD
- git checkout -b develop FETCH_EDD
- git push origin