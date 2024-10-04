|    📃    | 스크럼 내용 |
| :---------: | ------ |
|   1    | **ERD 작성** |

## ✏ SCRUM 상세 내용

👉 **ERD** 작성

![image](https://github.com/user-attachments/assets/2d0414ec-4944-4617-b294-6e4709ec87c4)

### 1. User (회원 정보) : 회원의 기본 정보와 로그인 방식, 역할 등을 저장 
| 컬럼명       | 설명           | 타입       | 제약 조건     |
|--------------|----------------|------------|---------------|
| user_id      | 회원 식별자     | bigint     | Primary Key   |
| email        | 이메일         | varchar    | NOT NULL      |
| role         | 역할           | varchar    | NOT NULL      |
| social_type  | 소셜 로그인 유형 | varchar    |               |
| created_at   | 계정 생성일     | TIMESTAMP  | NOT NULL      |
| updated_at   | 계정 수정일     | TIMESTAMP  | NOT NULL      |

### 2. Roll (학급) : 학급 정보를 저장하며, 학급 이름과 코드, URL, 선생님 식별자 등을 포함
| 컬럼명       | 설명           | 타입       | 제약 조건     |
|--------------|----------------|------------|---------------|
| roll_id      | 학급 식별자     | bigint     | Primary Key   |
| roll_name    | 학급 이름       | varchar    | NOT NULL      |
| class_code   | 학급 코드       | int        | NOT NULL      |
| url          | URL           | varchar    |               |
| created_at   | 학급 생성일     | TIMESTAMP  | NOT NULL      |
| updated_at   | 학급 수정일     | TIMESTAMP  | NOT NULL      |
| user_id      | 선생님 식별자   | bigint     | Foreign Key   |

### 3. Paper (롤링페이퍼) : 특정 학급과 학생에 대한 롤링페이퍼 내용을 저장하며, 학급과 학생을 외래 키로 참조
| 컬럼명       | 설명           | 타입       | 제약 조건     |
|--------------|----------------|------------|---------------|
| paper_id     | 페이퍼 식별자   | bigint     | Primary Key   |
| content      | 페이퍼 내용     | varchar    | NULL          |
| sticker      | 스티커         | varchar    | NULL          |
| roll_id      | 학급 식별자     | bigint     | Foreign Key   |
| student_id   | 학생 식별자     | bigint     | Foreign Key   |
| created_at   | 작성일         | TIMESTAMP  | NOT NULL      |
| updated_at   | 수정일         | TIMESTAMP  | NOT NULL      |

### 4. Sticker (스티커) : 롤링페이퍼에 사용된 스티커 정보를 저장하며, 특정 페이퍼에 연결됨
| 컬럼명       | 설명           | 타입       | 제약 조건     |
|--------------|----------------|------------|---------------|
| sticker_id   | 스티커 식별자   | bigint     | Primary Key   |
| sticker_name | 스티커 이름     | varchar    | NULL          |
| paper_id     | 페이퍼 식별자   | bigint     | Foreign Key   |

