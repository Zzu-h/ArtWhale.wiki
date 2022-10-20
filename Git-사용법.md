# Git branch 전략
### 1. Git Rule

- 특정 작업에 대해 issue 생성하기
- feature 브랜치를 만들기
- add, commit, push, pull request, merge 순으로 진행

### 2. 개발 규칙

- main, dev 브랜치에서의 개발은 금지한다.
- commit 메시지를 상세하게 작성한다.

### 3. 브랜치 관리

- main : 최종 산출물 저장공간
- dev : feature 기능들이 모여 있는 전체 공간
- feature : 기능 개발 브랜치
- fix : 버그를 수정하는 브랜치

### 4. 커밋 메시지 규칙

- fix: 버그, 오류 해결
- feat: 새로운 기능 구현
- docs: 문서(readme) 등을 수정
- chore: 빌드 코드 수정 등
- style: 코드 정렬
- ui: xml 파일 및 레이아웃 화면 구현
   
- 커밋 예제
```
feat: 로그인 기능 구현

- 이메일 입력 구문 구현
```

### 5. 이슈 규칙

- 템플릿 형식을 따른다.

### 6. Pull Request 규칙

- 템플릿 형식을 따른다.