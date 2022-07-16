### PR

### 1️⃣ GitHub에 정의된 템플릿(?)을 활용해 PR을 등록합니다.
- PR 등록 전에 다음 항목들을 **반드시** 체크합니다.
    - Reviewers
    - Assignees (작성자)
    - Labels
    - Linked issues
### 2️⃣ 제목은 관련 직무를 명시한다.
    - ex) `[FE] README 기술 스택 및 서비스 설명을 추가`
### 3️⃣ 내용에는 issue와 구현사항을 명시한다.
    
    ```kotlin
    ### Issue 
    - #2 
    
    ### 논의 사항
    없음
    
    close #2
    ```
    
### 4️⃣ close 에 #이슈 번호를 명시한다.
    - ex) `feat/backend/reservation-#3`
- PR이 `Merge되면 관련 Issue는 자동으로 Closed`되며, 해당 Branch 또한 자동으로 삭제됩니다.

### 참고
- [Github PR->merge 시 issue 자동 close 방법](https://yeoonjae.tistory.com/entry/Project-Github-PR-merge-%EC%8B%9C-issue-%EC%9E%90%EB%8F%99-close-%EB%B0%A9%EB%B2%95?category=1023285)