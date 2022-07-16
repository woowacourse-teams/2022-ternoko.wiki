## Issue

터놓고 팀은 `Issue를 기반으로 작업을 수행` 한 뒤 PR을 보냅니다.

<br>

### 1️⃣ GitHub에 정의된 템플릿을 활용해 Issue를 등록합니다.
- Issue 등록 전에 다음 항목들을 **반드시** 체크해 게시합니다.
    - (마크다운 형식 H2) as-is : 현재의 상태 분석(수정 전 상태)
    - (마크다운 형식 H2) to-be : 미래에 원하는 상태 분석(수정 후 개선되었을때의 상태)
        
        ```kotlin
        ## As-is
        - 프로젝트 진행을 위해, 프론트엔드 개발 환경을 세팅한다. 
        
        ## To-be
        - [x] eslint, prettier 설정
        - [x] webpack 환경 설정
        - [x] tsconfig.json 설정
        - [x] 각종 라이브러리 설치(styled-components, storybook)
        ```
        
### 2️⃣ Issue 등록 시에 다음의 항목들을 체크합니다.
    - Assignees
    - Labels
    - Project


- 제목에는 `[직무]`를 포함한다.
    - ex) `[FE] docs: README 기술 스택 및 서비스 설명을 추가한다.`
    - ex) `[BE] feat: 면담예약 기능을 추가한다.`
- 전체 직무에 관한 이슈가 생겼을때는
    - `[TEAM]` 팀 컨벤션에 대해 논의한다.