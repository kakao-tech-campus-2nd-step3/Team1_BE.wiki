![KakaoTalk_20241112_183947117](https://github.com/user-attachments/assets/fcac1f9b-2f0f-4276-9481-47748648e7bf)

---

### **1. 테이블 설명**

#### 1.1 `user` 테이블
- **목적**: 팀장인 사용자 정보를 관리한다.
- **주요 컬럼**:
  - `id`: 사용자 고유 ID (Primary Key).
  - `email`: 사용자 이메일 주소.
  - `name`: 사용자 이름.
  - `role`: 사용자의 역할
  - `picture_url`: 사용자의 프로필 사진 URL.
  - `is_delete`: 사용자가 삭제되었는지 여부를 나타내는 플래그.
- **연관 관계**:
  - 사용자와 프로젝트는 연결 관계에 있으며, 한 사용자가 여러 프로젝트를 생성하거나 참여할 수 있다.(프로젝트와 1:N 연관관계가 있다.)

---

#### 1.2 `project` 테이블
- **목적**: 프로젝트 정보를 관리한다.
- **주요 컬럼**:
  - `project_id`: 프로젝트 고유 ID (Primary Key).
  - `user_id`: 프로젝트 생성자의 사용자 ID (`user` 테이블과 연결).
  - `name`: 프로젝트 이름.
  - `description`: 프로젝트 설명.
  - `start_date` & `end_date`: 프로젝트 시작 및 종료일.
  - `image_url`: 프로젝트와 연관된 이미지 URL.
  - `is_delete`: 프로젝트 삭제 여부를 나타내는 플래그.
- **연관 관계**:
  - `user` 테이블과 1:N 관계이다. (한 사용자가 여러 프로젝트를 생성 가능).
  - `member` 테이블과도 1:N 관계이다. 

---

#### 1.3 `member` 테이블
- **목적**: 프로젝트에 참여하는 멤버 정보를 관리한다.
- **주요 컬럼**:
  - `project_id`: 프로젝트 ID (`project` 테이블과 연결).
  - `email`: 멤버의 이메일 주소.
  - `name`: 멤버 이름.
  - `role`: 멤버의 역할 (예: 관리자, 팀원 등).
  - `is_delete`: 멤버 삭제 여부.
- **연관 관계**:
  - 각 멤버는 특정 프로젝트에 속하며, `project` 테이블과 N:1 관계이다.
  - `task` 테이블과는 1:N 관계이다.

---

#### 1.4 `task` 테이블
- **목적**: 프로젝트 내에서 수행되는 작업(태스크)을 관리한다.
- **주요 컬럼**:
  - `task_id`: 태스크 고유 ID (Primary Key).
  - `project_id`: 작업이 속한 프로젝트 ID (`project` 테이블과 연결).
  - `member_id`: 작업을 담당하는 멤버 ID (`member` 테이블과 연결).
  - `name`: 작업 이름.
  - `description`: 작업 설명.
  - `start_date` & `end_date`: 작업 시작 및 마감일.
  - `progress`: 작업 진행률.
  - `priority`: 작업의 우선순위 (ENUM 값으로 설정됨).
  - `status`: 작업 상태 (ENUM 값으로 설정됨, 예: 완료, 진행 중 등).
- **연관 관계**:
  - `project`와 N:1 관계.
  - `member`와 N:1 관계.

---

#### 1.5 `project_option` 및 `option` 테이블
- **목적**: 프로젝트와 연관된 추가 옵션(설정)을 관리한다.
- **`project_option` 테이블**:
  - `project_id`: 프로젝트 ID (`project` 테이블과 연결).
  - `option_id`: 옵션 ID (`option` 테이블과 연결).
- **`option` 테이블**:
  - `option_id`: 옵션 고유 ID.
  - `name`: 옵션 이름.
  - `option_type`: 옵션의 타입.
- **연관 관계**:
  - `project`와 N:M 관계를 가짐 (다대다 관계를 `project_option`을 통해 관리).
