|    📃    | 스크럼 내용 |
| :---------: | ------ |
|   1    | **ERD 작성** |

## ✏ SCRUM 상세 내용

👉 **ERD** 작성

![image](https://github.com/user-attachments/assets/2d0414ec-4944-4617-b294-6e4709ec87c4)

### 1. User (회원 정보) : 회원의 기본 정보와 로그인 방식, 역할 등을 저장 
- user_id: 회원 식별자 (Primary Key)
- email: 회원의 이메일 주소
- role: 회원의 역할 (예: 선생님, 학생)
- social_type: 소셜 로그인 유형 (네이버, 카카오 등)
- created_at: 계정 생성일
- updated_at: 계정 수정일

### 2. Roll (학급) : 학급 정보를 저장하며, 학급 이름과 코드, URL, 선생님 식별자 등을 포함
- roll_id: 학급 식별자 (Primary Key)
- roll_name: 학급 이름
- class_code: 학급 코드 (integer)
- url: 학급과 관련된 URL
- created_at: 학급 생성일
- updated_at: 학급 수정일
- user_id: 해당 학급의 선생님 식별자 (User 테이블과의 외래 키)

### 3. Paper (롤링페이퍼) : 특정 학급과 학생에 대한 롤링페이퍼 내용을 저장하며, 학급과 학생을 외래 키로 참조
- paper_id: 페이퍼 식별자 (Primary Key)
- content: 페이퍼 내용
- sticker: 페이퍼에 사용된 스티커
- roll_id: 학급 식별자 (Roll 테이블과의 외래 키)
- student_id: 학생 식별자 (User 테이블과의 외래 키)
- created_at: 페이퍼 작성일
- updated_at: 페이퍼 수정일

### 4. Sticker (스티커) : 롤링페이퍼에 사용된 스티커 정보를 저장하며, 특정 페이퍼에 연결됨
- sticker_id: 스티커 식별자 (Primary Key)
- sticker_name: 스티커 이름
- paper_id: 페이퍼 식별자 (Paper 테이블과의 외래 키)

