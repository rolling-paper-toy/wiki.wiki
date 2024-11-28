|    📃    | 스크럼 내용 |
| :---------: | ------ |
|   1   | **Front-End에서 JWT 토큰을 이용하는 방법** |
|   2   | **Back-End 통해서 SWAGGER 확인하는 법** |

|    📃    | 어제 한 일 | 오늘 할 일 | 
| :---------: | ------ | ------ |
|   현수   | **리팩토링 및 dockerfile** | **리팩토링 및 paper test, ec2 학습** |
|   원지   | **Mui css 공부 및 login page mui css 구현** | **아버님 환갑 잔치 🎉** |
|   광우   | **user/info API 호출** | **roll/create 테스트 코드 구현** |
|   현우   | **social-login 코드 수정 및 mypage data fetching** | **social-login 코드 수정 및 mypage data fetching 마무리** |


## ✏ SCRUM (10.30 [수]) 상세 내용
- Front-End에서 JWT 토큰을 이용하는 방법
  - 소셜 로그인 이후 반환받은 토큰을 통해서 정보들을 받아오거나 API를 호출할 수 있음
  - 추후 프론트엔드에서 토큰 이용하는 법에 대한 조사 통해 소셜로그인 -> My Page 로직 완료할 예정

- Back-End 통해서 SWAGGER 확인하는 법
  - DOCKER로 SWAGGER 문서 열람 방법 공유
    1. 도커 실행 (터미널에서 docker compose up -d || docker-compose up)
    2. 스프링 서버 실행
    3. localhost:8080/login에서 소셜로그인하고 개발자도구 application -> cookie -> Authorization에서 토큰을 복사
    4. localhost:8080/swagger-ui/index.html로 가서 Auth(초록색 버튼)을 누르고 안에 토큰을 입력한다
    5. 테스트해보고 I/O보고 개발 진행



