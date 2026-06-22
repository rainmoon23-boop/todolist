# TodoList 앱 ERD

## 1. Mermaid erDiagram 코드

```mermaid
erDiagram
    USERS ||--o{ TODOS : owns

    USERS {
        UUID id PK
        CITEXT email UK
        TEXT password_hash
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    TODOS {
        UUID id PK
        UUID user_id FK
        VARCHAR title
        BOOLEAN is_completed
        TIMESTAMPTZ completed_at
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }
```

## 2. 각 테이블의 역할 설명

- `users`: 회원가입과 로그인을 위한 사용자 계정 정보를 저장하는 테이블
- `todos`: 각 사용자가 생성한 할 일 항목과 완료 상태를 저장하는 테이블

## 3. 각 컬럼의 타입·제약조건·역할 설명

### 3.1 `users`

| 컬럼명 | 타입 | 제약조건 | 역할 설명 |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `NOT NULL`, `DEFAULT gen_random_uuid()` | 사용자를 고유하게 식별하는 기본 키 |
| `email` | `CITEXT` | `NOT NULL`, `UNIQUE` | 대소문자를 구분하지 않고 중복을 방지하는 로그인 ID 이메일 주소 |
| `password_hash` | `TEXT` | `NOT NULL` | 사용자의 비밀번호 해시 값 저장 |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT now()` | 사용자 계정 생성 시각 저장 |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT now()` | 사용자 정보 최종 수정 시각 저장 |

추가 설명:
- `email`은 PRD의 회원가입/로그인 요구사항을 만족하기 위해 반드시 유니크해야 하며, `CITEXT`를 사용해 `Test@example.com`과 `test@example.com`을 동일한 값으로 취급한다.
- `password_hash`는 평문 비밀번호 저장 금지 요구사항을 반영한 컬럼이다.
- `updated_at`은 사용자 정보 변경 시 애플리케이션 또는 DB 트리거를 통해 항상 최신 시각으로 갱신되어야 한다.

### 3.2 `todos`

| 컬럼명 | 타입 | 제약조건 | 역할 설명 |
| --- | --- | --- | --- |
| `id` | `UUID` | `PK`, `NOT NULL`, `DEFAULT gen_random_uuid()` | 할 일 항목을 고유하게 식별하는 기본 키 |
| `user_id` | `UUID` | `NOT NULL`, `FK -> users.id`, `ON DELETE CASCADE` | 해당 할 일의 소유 사용자 식별 |
| `title` | `VARCHAR(255)` | `NOT NULL`, `CHECK (char_length(trim(title)) > 0)` | 사용자가 입력하는 할 일 제목 |
| `is_completed` | `BOOLEAN` | `NOT NULL`, `DEFAULT false` | 할 일 완료 여부 저장 |
| `completed_at` | `TIMESTAMPTZ` | `NULL`, `CHECK ((is_completed = true AND completed_at IS NOT NULL) OR (is_completed = false AND completed_at IS NULL))` | 완료 처리된 시각 저장 |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT now()` | 할 일 생성 시각 저장 |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL`, `DEFAULT now()` | 할 일 최종 수정 시각 저장 |

추가 설명:
- `title`은 PRD에서 "최소한 제목을 입력해 새 할 일을 생성"해야 한다는 요구사항을 반영한다.
- `is_completed`는 완료 체크 기능을 직접 표현하는 핵심 컬럼이다.
- `completed_at`은 완료 시점을 기록하며, 완료 여부와의 정합성은 `CHECK` 제약으로 강제한다.
- `updated_at`은 완료 상태 변경, 제목 수정 등 갱신 시마다 최신 시각으로 업데이트되어야 한다.
- 권장 인덱스는 `INDEX (user_id, created_at DESC, id DESC)`이며, 사용자별 목록 조회와 최신순 정렬 성능을 안정적으로 확보한다.

## 4. 테이블 간 관계 설명

### 4.1 `users` 1 : N `todos`

관계 설명:
- 한 명의 사용자는 여러 개의 할 일을 가질 수 있다.
- 하나의 할 일은 반드시 한 명의 사용자에게만 속한다.

왜 이 관계가 필요한가:
- PRD에서 "모든 Todo 데이터는 생성한 사용자 계정에 귀속"되어야 한다고 명시되어 있다.
- 로그인한 사용자는 본인 데이터만 조회, 생성, 수정, 삭제할 수 있어야 하므로 `todos.user_id`를 통해 소유권을 강제해야 한다.
- 이 관계가 있어야 백엔드에서 `WHERE user_id = 로그인한 사용자 ID` 조건으로 사용자별 데이터 분리가 가능하다.

삭제 정책:
- `users`가 삭제되면 해당 사용자의 `todos`도 함께 삭제되도록 `ON DELETE CASCADE`를 권장한다.
- 이렇게 하면 고아 데이터가 남지 않고, 사용자 계정 삭제 시 관련 Todo 정리가 일관되게 처리된다.

## 5. 설계 메모

- MVP 범위만 반영하여 테이블은 `users`, `todos` 두 개로 제한했다.
- 별도의 `sessions`, `refresh_tokens`, `tags`, `projects` 테이블은 PRD 범위 밖이므로 포함하지 않았다.
- 로그아웃은 PRD상 클라이언트 토큰 제거 중심이므로, 현재 단계에서는 세션 저장용 테이블이 필수는 아니다.
- PostgreSQL에서는 `email`의 대소문자 비구분 중복 방지를 위해 `citext` 확장 또는 `lower(email)` 유니크 인덱스 중 하나를 반드시 적용해야 한다.
- `updated_at` 자동 갱신은 애플리케이션 레벨 처리 또는 DB 트리거 중 하나로 구현 정책을 고정하는 것이 바람직하다.
