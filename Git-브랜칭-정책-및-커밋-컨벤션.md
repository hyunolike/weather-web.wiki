## Git 브랜칭 정책
|브랜치명|설명|예시|
|-|-|-|
|develop|단일 브랜치. 삭제하지 않는다.||
|release|개발 브랜치에서 분기하는 배포 브랜치. 버전마다 생성된다. develop 브랜치와 개발 브랜치에 병합한다. 삭제하지 않는다.|release-1.1.0|
|develop-frontend|프론트엔드 개발 브랜치. 삭제하지 않는다.||
|develop-backend|백엔드 개발 브랜치. 삭제하지 않는다.||
|feature|기능별 브랜치. 기능 구현시 생성하고 구현 완료시 각 개발 브랜치에 병합 후 삭제한다.|feature/#34|
|hotfix|develop에서 분기하며, 버그가 수정될 시 develop 브랜치와 개발 브랜치에 병합한다. 병합 후 해당 브랜치는 삭제된다.|hotfix/#49|

## commit convention 
|커밋명|설명|
|-|-|
|feat|새로운 기능 추가|
|fix|버그 수정|
|docs|문서 수정|
|style|코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우|
|refactor|코드 리펙토링|
|test|테스트 코드, 리펙토링 테스트 코드 추가|
|chore|빌드 업무 수정, 패키지 매니저 수정|
|remove|파일을 삭제한 경우|

## commit issue convention
```
feat: 커밋 문구 (#12)
```