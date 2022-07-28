# 로그 프레임워크
# 트러블슈팅

## SSL 접속오류

### 원인

- HTTP 접속시 → 에러메세지 
   
<img width="760" alt="스크린샷 2022-07-28 오후 5 49 18" src="https://user-images.githubusercontent.com/43205258/181468792-a267c4fa-70f9-4426-aeae-2598ea40fcfb.png"> 

    
- yml내의 ssl 설정으로 인해 https로만 접속할 수 있게 됨
- HTTPS 접속시 → 안전하지않음
    - 임시 인증서라 안전하지 않음이 뜨고 접속 안됨
    

### 해결

yml 내의 ssl 설정 주석처리 

- HTTP 연결시  로그인제외하고 정상작동
- HTTPS 연결시 인증서가 없어서 연결x
<img width="775" alt="스크린샷 2022-07-28 오후 5 50 53" src="https://user-images.githubusercontent.com/43205258/181468814-570d940e-84d2-4c3c-8364-842925dbc771.png">



## jenkins 내의 .gradle cache

- Spring 에서 기본으로 사용하는 로그프레임워크 logback
- 우리가 새로이 도입한건 log4j2
- build.gradle 내의 logback을 제외하도록(exclude springboot-starter-logger) 설정

```bash
configurations {
    asciidoctorExtensions
    compileOnly {
        extendsFrom annotationProcessor
    }
    all {
        exclude group: 'org.springframework.boot', module: 'spring-boot-starter-logging'
    }
}
```

- build.gradle 내의 log4j2 설치

```bash
dependency{
.
.
.
// logging
    implementation 'org.springframework.boot:spring-boot-starter-log4j2'

}
```

### 원인

- 그대로 젠킨스 빌드하면 동작 안됨...!
    
![이미지 2022  7  28  18 03](https://user-images.githubusercontent.com/43205258/181468881-396aeb61-0b12-437d-ba77-94e8105460a1.jpg)

    
- 잘 보면 Logback 설정이 안맞는다는 에러메세지
- ?? 우리는 logback 안쓰고 log4j2인데?
- log4j2를 안보고 logback를 보는건 젠킨스 내에 gradle로 받는 라이브러리 캐시가 남아있기 때문.

### 해결

- 젠킨스 캐시 날려주고 다시 빌드하면 성공!
```
// 젠킨스 계정으로 접속
sudo su jenkins

cd .gradle
rm caches 안 파일들 전체 삭제
```

# 참고자료
springboot starter web 에 있는 의존성 제거하고 log4j2 사용

[https://developjuns.tistory.com/30](https://developjuns.tistory.com/30)

log4j 파일로 만드는 법

[https://huisam.tistory.com/entry/log4j2](https://huisam.tistory.com/entry/log4j2)

로깅 설정

[https://theuphill.tistory.com/7](https://theuphill.tistory.com/7)

DefaultRolloverStrategy

[https://theuphill.tistory.com/7](https://theuphill.tistory.com/7)

sql

[https://codinglog.tistory.com/101](https://codinglog.tistory.com/101)

실행

[https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=jabel123&logNo=221166651781](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=jabel123&logNo=221166651781)

log4j2 yml로 설정하기

[https://twofootdog.tistory.com/52](https://twofootdog.tistory.com/52)
