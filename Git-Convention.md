# 📌 Issues, PR
이슈와 PR은 다음과 같이 작성하며, Keyword는 Issues(혹은 PR)의 Labels를 기준으로 **소문자** 작성합니다.
```
👉 [keyword] 이슈(혹은 PR) 제목
예) [feature] OO 기능 구현
```

# 📌 Branch
브랜치는 다음과 같이 생성합니다.
```
👉 keyword/브랜치이름-#이슈번호
예) feature/login-page-#35
```

# 📌 Commit
커밋 메시지는 다음과 같이 작성합니다.
```
👉 keyword: 설명 #이슈번호
예) feature: 로그인 페이지 UI 구현 #35
```
```
◼️ Commit Keyword
feature : 새로운 기능 추가
fix : 버그 수정
docs : 문서 수정
settings : 프로젝트 세팅 관련
style : 코드 formatting, 세미콜론 누락 등 코드 자체의 변경이 없는 경우
refactor : 코드 리팩토링
test : 테스트 코드, 리팩토링 테스트 코드 추가
chore : 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
design : CSS 등 사용자 UI 디자인 변경
comment : 필요한 주석 추가 및 변경
rename : 파일 또는 폴더 명을 수정하거나 옮기는 작업만 한 경우
remove : 파일을 삭제하는 작업만 한 경우
!BREAKING CHANGE : 커다란 API 변경사항이 있는 경우
!HOTFIX : 치명적인 버그를 급하게 고쳐야 하는 경우
```