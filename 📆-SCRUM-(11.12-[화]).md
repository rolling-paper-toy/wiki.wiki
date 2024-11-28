|    📃    | 스크럼 내용 |
| :---------: | ------ |
|   1   | **어제 한 일, 오늘 할 일 공유** |

|    📃    | 어제 한 일 | 오늘 할 일 | 
| :---------: | ------ | ------ |
|   현수   | **Exception ErrorCode 수정** | **Student token 처리 개선** |
|   원지   | **여행 이슈 🧳** | **11.11 ~ 11.13** |
|   광우   | **docker 설정 파일 수정** | **메소드, 테스트 코드 변경** |
|   현우   | **알바 이슈 👨‍💼** | **11.12 ~ 11.13** |

## ✏ SCRUM (11.12 [화]) 상세 내용
&nbsp;&nbsp;&nbsp;&nbsp;<details>
&nbsp;&nbsp;&nbsp;&nbsp;<summary>배포 구조 설명</summary>

&nbsp;&nbsp;&nbsp;&nbsp;### 배포 환경

&nbsp;&nbsp;&nbsp;&nbsp;- AWS EC2 서버 하나를 사용
&nbsp;&nbsp;&nbsp;&nbsp;- 그 안에 Docker를 설치
&nbsp;&nbsp;&nbsp;&nbsp;- Docker 안에 프론트엔드와 백엔드를 각각 컨테이너로 실행

&nbsp;&nbsp;&nbsp;&nbsp;### 구조

    ```
    AWS EC2 서버
    └── Docker
        ├── Frontend Container (React + Nginx)
        │   └── 포트: 80
        └── Backend Container (Spring Boot)
            └── 포트: 8080
    ```

    ### 작동 방식

    - 사용자가 우리 서비스 도메인 접속
    - Frontend Container에서 웹 페이지 제공
    - API 요청은 Backend Container가 처리

    간단히 말해서, 하나의 컴퓨터(EC2)에 도커로 프론트엔드와 백엔드를 깔끔하게 분리해서 실행하는 구조입니다.

    </details>