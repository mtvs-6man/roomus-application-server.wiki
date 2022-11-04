대부분의 작업은 feature -> develop -> release -> master 순으로 merge 시켜서 관리한다는 것만 알면 된다.

feature : 새로운 기능을 개발할 때는 feature 브랜치에서 기능별 브랜치를 만들어 작업한다.
develop : 기능 개발이 완료되면 해당 feature 브랜치를 develop 브랜치에 merge 시킨다.
release : release 준비가 완료되면 develop 브랜치를 release 브랜치로 merge 시키고, release cycle을 진행한다.
main : 최종 product를 release할 때는 release 브랜치를 main 브랜치로 merge 시키고, 해당 버전에 대해 Tag를 단다.
hotfix : product release 이후 중요한 버그가 발생하면 hotfix 브랜치로 작업하고, develop 및 master 브랜치로 merge 시킨다.

# git flow cheatsheet
https://danielkummer.github.io/git-flow-cheatsheet/index.ko_KR.html

## branch 네이밍 규칙

카멜케이스를 기본으로 작성한다.

### 1) main branch

main과 develop 브랜치는 본래 이름 그대로 사용하는 경우가 일반적이다.

### 2) feature branch

- 어떤 이름도 가능하다. 단, `main`, `develop`, `release-...`, `hotfix-...` 같은 이름은 사용할 수 없다.
- 어떤 기능을 추가할때 사용한다.
- `feature/기능요약`
형식 ex) feature/login
- `feature/{issue-number}-{feature-name}`
이슈추적을 사용한다면 이와 같은 형식을 따른다.
ex) feature/1-init-project/, feature/2-build-gradle-script-write/

### 3) release branch

- 배포하기 전에 마지막으로 테스트하기 위해서 사용하는 브랜치로 `release/vX.X.X`


### 4) hotfix branch

- 오류를 수정을 목적으로 생성
- `hotfix/버전명` 형식을 추천한다. ex)hotfix/