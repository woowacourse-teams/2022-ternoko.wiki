# CI/CD 자료

# 현재 전체 플로우
<img width="755" alt="스크린샷 2022-07-25 오후 5 50 52" src="https://user-images.githubusercontent.com/43205258/180737468-5c42ca7b-47e2-4831-8c88-97a80eba2c68.png">


# 자바 설치

```bash
sudo apt update
sudo apt upgrade
sudo apt install openjdk-11-jdk
```

# 젠킨스 설치

```bash
wget -q -O - https://pkg.jenkins.io/debian/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt update
sudo apt install jenkins
```

# 젠킨스 실행 및 확인

```bash
sudo service jenkins restart
sudo service jenkins status
```

****http://{인스턴스 public ip}:8080 접속****

# 젠킨스 설정

- 대시보드에서 “새 아이템 추가하기” 로 들어간다.
    - 이름을 작성하고 FreeStyle project 를 선택한다.
<img width="796" alt="스크린샷 2022-07-17 오후 6 06 56" src="https://user-images.githubusercontent.com/43205258/180737957-75fcc879-8ab7-463c-b07d-93c8f3ec3499.png">


## 깃허브 관련 설정
<img width="779" alt="스크린샷 2022-07-17 오후 5 32 30" src="https://user-images.githubusercontent.com/43205258/180738538-f960e9a4-353f-4e55-b89a-31f0b3a80750.png">

<img width="761" alt="스크린샷 2022-07-17 오후 5 32 37" src="https://user-images.githubusercontent.com/43205258/180738589-8ea19b4d-3249-49fc-ad3f-7dfd4db0e96b.png">


- Credentials 설정한다.
    - +Add 버튼 누르면 다음과 같은 창이 나온다.
     
<img width="898" alt="스크린샷 2022-07-17 오후 5 49 19" src="https://user-images.githubusercontent.com/43205258/180739589-51e506f1-36f7-4977-b0e3-04da587a8190.png">   

        
    - Username에는 깃허브 이름
    - Password에는 AccessToken
    - AccessToken은 해당 레포 관리자중 한명이 발급하면 된다. 발급방법은
        1. Admin계정중 한명 계정의 settings로 접근
        2. Developer settings > Personal access token > generate new Token
        3.  접근범위 repo로 지정 후 완료
        4. 발급된 AccessToken 복사
    

- Pull받을 브랜치 설정한다.
<img width="756" alt="스크린샷 2022-07-17 오후 5 33 56" src="https://user-images.githubusercontent.com/43205258/180773650-e60f48fc-50fd-447b-a203-edec43b921f0.png">


## 빌드 설정

- Task에 clean build를 써서 Gradle로 돌때 디렉토리 전체삭제 후 빌드하게끔 설정한다.
<img width="780" alt="스크린샷 2022-07-17 오후 5 34 31" src="https://user-images.githubusercontent.com/43205258/180772396-c1bf94e1-b3e1-4f4b-9662-7a800038200d.png">


- 특정 디렉토리를 지정하고싶을땐 Advanced에 다음과 같이 작성한다.
<img width="746" alt="스크린샷 2022-07-17 오후 5 35 57" src="https://user-images.githubusercontent.com/43205258/180772856-88c5e3d7-4e22-4d69-993f-d2f5f0587ff7.png">


- 빌드 후에 쉘 실행시켜서 명령어 수행
    - 해당 서버는 CI 서버이므로 빌드까지만 수행한 뒤 SSH를 통해 빌드 파일을 어플리케이션 서버에 전송하고, 어플리케이션 내의 deploy.sh를 실행하는 것 까지만 한다.

<img width="746" alt="스크린샷 2022-07-17 오후 5 36 54" src="https://user-images.githubusercontent.com/43205258/180772809-8d09ce22-98d6-45bc-adf5-9d54aa14e518.png">


### 관련 트러블 슈팅

1. **Warning: Identity file key-ternoko.pem not accessible: Permission denied.**
    
    **원인:** ssh 에 접속할때 필요한 팸키 권한이 닫혀있어서 발생하는 에러이다.
    
    **해결 :** 젠킨스 서버 내에서 `chmod 400 ./[pem키이름].pem` 명령어로 권한을 열어준다.
    

1. **SSH로 들어간 원격서버(예제 내에선 어플리케이션 서버)에서 쉘에 적어둔 명령어 실행 안됨.**
    
    **원인:**  별도의 처리없이 명령어를 그대로 실행하면 원격 서버가 아닌  젠킨스 서버 내에서 해당 명령어가 수행된다.
    
    **해결 :** ssh -i {pem key} [[ubuntu@](mailto:ubuntu@192.168.4.236)](mailto:ubuntu@192.168.4.236){서버IP} 를 앞에 붙인 뒤에 명령어를 작성한다.
    

1. **원격 서버내에서 실행시킨 SpringApplication 이 돌아가는 로그가 젠킨스 콘솔에 표시됨.**
    
    **원인:**  ./deploy.sh를 실행시킬때 백그라운드 설정을 해주지 않았기 때문이다.
    
    **해결 :** ./deploy.sh 뒤에 &을 붙여주자..^^
    

# 빌드

- 대시보드 >  내가 등록한 아이템 >  왼쪽 사이드바 내에 지금 빌드를 누르면 빌드가 시작된다.
<img width="277" alt="스크린샷 2022-07-17 오후 5 57 00" src="https://user-images.githubusercontent.com/43205258/180771524-5fb6f5f3-090f-49c5-aa26-7458373b5948.png">


- 이렇게 지금 진행중인 빌드 히스토리도 보여준다.
- 해당 숫자를 누른 뒤 Console Output을 누르면 다음과 같이 현재 실행상태를 확인할 수 있다.

<img width="491" alt="스크린샷 2022-07-17 오후 5 58 24" src="https://user-images.githubusercontent.com/43205258/180771646-9519a6ee-9c64-4050-9a30-0105c315e655.png">

<img width="705" alt="스크린샷 2022-07-19 오후 4 29 45" src="https://user-images.githubusercontent.com/43205258/180773191-179f87df-d060-4640-b2e8-993ba7aa9896.png">


… 아래내용 이하생략

### 관련 트러블 슈팅

1. **jenkins pending—waiting for next available executor**

<img width="268" alt="스크린샷 2022-07-17 오후 6 02 21" src="https://user-images.githubusercontent.com/43205258/180771689-a56bedbc-ff6a-4906-ba99-8b61042bdbbe.png">


(사진이 없는데.. 빌드 돌리면 에러 메세지가 딱 이렇게 나온다. )

**원인:** 빌드 갯수가 너무 많아서 Jenkins 관리 폴더 메모리가 부족하기 때문이다.

**해결 :** jenkins 서버 접속 →  /jobs/ternoko/builds 내의 빌드 폴더들을 삭제한다.  + build 설정에서 오래된 빌드 삭제로 젠킨스 서버에서 들고 있을 빌드 갯수 제한을 둔다. 아이템 > 구성 > general 옵션으로 오래된 빌드 삭제를 누른 뒤 기간과 갯수를 지정해주면 된다.

<img width="751" alt="스크린샷 2022-07-17 오후 6 03 54" src="https://user-images.githubusercontent.com/43205258/180773569-537e0667-806b-4da9-9435-27444ced5180.png">