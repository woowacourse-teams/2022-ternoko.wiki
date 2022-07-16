## Ternoko Java Convention

 ### 1️⃣ 기본적으로 `우테코의 자바컨벤션` 을 따른다. 그 외에 내용은 Java Code Convention을 따른다. 

- [우테코 컨벤션](https://google.github.io/styleguide/javaguide.html)

- [Java Code Convention](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html)

 ### 2️⃣ 불변 변수에는 `final`을 붙여 불변을 보장한다.
    - entity의 생성자의 파라미터에는 final을 붙이지 않는다.
    - 그 외에는 생성자의 파라미터 또한 final을 붙인다.
  
 ### 3️⃣ 클래스의 `첫 필드 혹은 첫 메서드에는 개행`을 추가한다.
    
    ```java
    public User {
    	
        private final String name;
    	  ...
    }
    ```
    
### 4️⃣ 매개변수 개행
    1. 우테코 `가로 글자수 컨벤션을 넘어가는 순간부터` 한줄에 변수 한줄 씩 작성한다.

### 5️⃣ static이 붙은 변수와 static이 붙지 않은 변수 사이에 개행을 추가한다.

### 6️⃣  `서비스에서는 DTO을 반환`한다.
   -> 불가피할 경우만 domain 을 반환한다.
### 7️⃣ DTO를 변환할때는 `롬복의 빌더`를 사용한다.

### 8️⃣ 테스트 메서드명
    1. 카멜케이스로 통일한다.
    2. 인수테스트 fixture는 한글로 적는다.
    3. DisplayName
        1. 동사로 통일(ex. ~를 반환한다. / 예외가 발생한다.)
### 9️⃣ 커밋 메세지의 내용은 한글로 작성한다.
    1. ex) `feat: 면담 예약 기능 개발`
### 🔟 컨트롤러에서 반환값이 없을때는 `ResponseEntity<Void>`를 반환한다.

### 1️⃣1️⃣ 문서화 방식은 Spring RestDocs를 사용한다.

### 1️⃣2️⃣ 메서드 순서

    1. 사용순서로 정렬한다.
    2. CRUD 순서로 정렬한다.
### 1️⃣3️⃣  에러처리

    1. 에러메세지
        1. 기본적으로 사용 클래스 내에서 상수화한다.
        2. 제어자는 protected 로 선언한다.
    2. 에러처리
        1. 추후 논의 - 지금은 필요한 상황에! 리뷰하면서 정하자 

### 1️⃣4️⃣  어노테이션 위치 

    1. 길이가 우선이다.
    2. 그 다음은 중요도 순으로 정렬한다. (Spring 관련 설정이 중요하다.)
