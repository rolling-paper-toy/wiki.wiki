|    📃    | 스크럼 내용 |
| :---------: | ------ |
|   1   | **DOCKER 이용한 SWAGGER 활용 방법 공유** |

|    📃    | 어제 한 일 | 오늘 할 일 | 
| :---------: | ------ | ------ |
|   현수   | **우테코 1주차 과제 제출** | **학생 입장 기능 구현, SWAGGER 띄우끼, DOCKER 블로그 정리** |
|   원지   | **REACT 학습** | **REACT 학습 및 기존 코드 리뷰** |
|   광우   | **백 오피스 기본 설정** | **프로메테우스랑 그라파나 완성시키기** |
|   현우   | **Social-Login 기능 관련 프론트 설정** | **Social-Login 관련 설정 추가 진행** |


## ✏ SCRUM (10.22 [화]) 상세 내용
- DOCKER로 SWAGGER 문서 열람 방법 공유
 1. 도커 실행 (터미널에서 docker compose up -d || docker-compose up)
 2. 스프링 서버 실행
 3. localhost:8080/login에서 소셜로그인하고 개발자도구 application -> cookie -> Authorization에서 토큰을 복사
 4. localhost:8080/swagger-ui/index.html로 가서 Auth(초록색 버튼)을 누르고 안에 토큰을 입력한다
 5. 테스트해보고 I/O보고 개발 진행