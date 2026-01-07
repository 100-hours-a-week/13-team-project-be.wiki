<img width="3320" height="2312" alt="Mat-chimban (2)" src="https://github.com/user-attachments/assets/a28b78c2-b312-4e11-822f-fff8176ce255" />
ERDCLOUD 주소: https://www.erdcloud.com/d/zKdcqvAJPnzSPJ3cg

<h2>사용자/인증/약관 도메인</h2>
<h3>1. users(사용자)</h3>
<ul>
<li><strong>설명</strong>: 사용자의 기본 프로필/상태를 저장하는 기준 테이블</li>
<li><strong>컬럼</strong></li>
</ul>

컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항
-- | -- | -- | -- | --
id | BIGINT | N | AUTO_INCREMENT | PK
nickname | VARCHAR(30) | N |   | 닉네임
profile_image_url | VARCHAR(500) | Y | NULL | oauth 프로필 이미지 URL
email | VARCHAR(255) | Y | NULL | oauth 이메일 정보
status | ENUM('PENDING','ACTIVE','DELETED') | N | 'PENDING' | 가입 진행/활성/탈퇴 상태
terms_version | VARCHAR(10) | Y | NULL | 동의한 이용약관 버전
privacy_version | VARCHAR(10) | Y | NULL | 동의한 개인정보처리방침 버전
created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시
updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시
is_guest | BOOLEAN | N |   | 게스트 여부
guest_uuid | Binary16 type | Y |   | 게스트 uuid


<ul>
<li><strong>테이블 특이사항</strong>
<ul>
<li>현재 쿠폰종류는 슈퍼라이크 쿠폰 1종류로 고정인 상태</li>
<li>비즈니스 로직에서 ENUM으로 관리 예정</li>
</ul>
</li>
</ul>
<!-- notionvc: 3e41fe9d-10ca-4431-9ff1-75bec411cf82 -->## 사용자/인증/약관 도메인

### 1. users(사용자)

- **설명**: 사용자의 기본 프로필/상태를 저장하는 기준 테이블
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| nickname | VARCHAR(30) | N |  | 닉네임 |
| profile_image_url | VARCHAR(500) | Y | NULL | oauth 프로필 이미지 URL |
| email | VARCHAR(255) | Y | NULL | oauth 이메일 정보 |
| status | ENUM('PENDING','ACTIVE','DELETED') | N | 'PENDING' | 가입 진행/활성/탈퇴 상태 |
| terms_version | VARCHAR(10) | Y | NULL | 동의한 이용약관 버전 |
| privacy_version | VARCHAR(10) | Y | NULL | 동의한 개인정보처리방침 버전 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |
| is_guest | BOOLEAN | N |  | 게스트 여부 |
| guest_uuid | Binary16 type | Y |  | 게스트 uuid |
- **테이블 특이사항**
    - nickname, profile_image_url, email을 oauth_accounts 테이블이 아닌 users 테이블에 저장한 이유는 화면에 표시되는 정보이기 때문
    - 게스트일 경우 닉네임 "GUEST"
    - 고정 guest_uuid에 UNIQUE 제약
    - geuest일 경우 uuid->not null
    - uuid를 PK에 두는 것이 아닌 별도 필드로 생성함으로 성능개선
        - 사용자 식별자는 내부 조인/인덱스 효율을 위해 **BIGINT(자동 증가) PK**를 사용한다. UUID는 게스트 식별용으로 별도 컬럼(`guest_uuid`)에 저장하고 UNIQUE로 보장한다.
        - PK를 랜덤 UUID로 사용하면 B-Tree에서 랜덤 삽입이 발생해 페이지 split/단편화가 증가할 수 있고, 또한 PK가 모든 보조 인덱스에 포함(포인터로 저장)되어 인덱스 크기와 I/O가 증가할 수 있어, 내부 식별자는 BIGINT를 사용한다.
        - InnoDB는 **PK가 클러스터 인덱스이기에 더더욱 체감이 심하다 (mysql)**

### 2. oauth_accounts(OAuth 계정)

- **설명**: 외부 OAuth 계정과 내부 `users`를 매핑. 멀티 OAuth 확장 대비.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| user_id | BIGINT | N |  | FK |
| provider | VARCHAR(10) | N | 'KAKAO' | 제공자 |
| provider_user_id | VARCHAR(32) | N |  | 제공자 고유 사용자 ID |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |
- **테이블 특이사항**
    - UNIQUE(provider_user_id,provider)
    같은 OAuth 제공자에서 같은 계정이 중복 연동되는 것 방지
    - UNIQUE(provider, user_id)
    한 사용자(users)가 같은 제공자에 연동을 2번 이상 하는 것 방지
    - 현재는 Kakao만 사용하지만, OAuth 계정 정보를 `users`에서 분리해 `oauth_accounts`로 관리. 이를 통해 동일 사용자에 대해 Google/Apple 등 다른 OAuth 제공자 연동이 필요해질 때 스키마 변경 없이 provider 행만 추가해 확장 가능

### 3. user_agreements(회원 약관 동의)

- **설명**: 회원별 약관/개인정보처리방침 동의 “버전 + 동의 시각”을 저장(증빙/감사 목적).
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N |  | PK |
| user_id | BIGINT | N |  |  FK → [users.id](http://users.id/) |
| policy_id | BIGINT | N |  | FK → [policy.id](http://policy.id/) |
| accepted_at | DATETIME | N | CURRENT_TIMESTAMP | 동의 시각 |
- **테이블 특이사항**

### 4. policy(정책)

- **설명**: 이용약관 버전별 본문 저장.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N |  | PK |
| terms_content | TEXT | N |  | 약관 본문 |
| terms_version | VARCHAR(10) | N |  |  |
| is_required | BOOLEAN | N |  | 동의 필수 여부 |
- **테이블 특이사항**

---

## 취향/카테고리 도메인

### 1. food_category(음식 카테고리)

- **설명**: 음식 카테고리 마스터(한식/중식/…).
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| category_name | VARCHAR(30) | N |  | 카테고리명 |

### 2. member_category_mapping(회원-카테고리 매핑)

- **설명**: 회원의 선호/비선호/알레르기를 “하나의 테이블”로 관리(관계 타입으로 구분).
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N |  | PK |
| user_id | BIGINT | N |  | FK → [users.id](http://users.id/) |
| category_id | BIGINT | N |  | FK → food_category.id |
| type | ENUM('ALLERGY','PREFERENCE','DISLIKE') | N |  | 관계 종류 |
- **테이블 특이사항**
    - UNIQUE(member, category id): 한 유저가 같은 카테고리를 선호 + 비선호로 동시에 못 넣는 제약을 위하여

---

## 모임/참여 도메인

### 1. meetings(모임)

- **설명**: 정식 모임(약속 정보/추천/투표/정산/채팅의 중심).
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| host_user_id | BIGINT | N |  | FK → [users.id](http://users.id/) (모임장) |
| title | VARCHAR(50) | N |  | 모임명 |
| scheduled_at | DATETIME | N |  | 약속 시간 |
| vote_deadline_at | DATETIME | Y | NULL | 투표 마감(없으면 즉시 종료형 가능) |
| location_address | VARCHAR(255) | N |  | 약속 장소 주소 |
| location_lat | DECIMAL(10,7) | N |  | 위도 |
| location_lng | DECIMAL(10,7) | N |  | 경도 |
| search_radius_m | INT | N | 1000 | 추천 탐색 반경(m) |
| target_headcount | INT | N | 2 | 목표 인원 |
| is_delete | BOOLEAN | N | FALSE | 소프트 삭제 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |
| last_chat_id | BIGINT | Y |  | 마지막(최신) 채팅 ID |
- **테이블 특이사항**
    - FK 관계: host_user_id → users
    - 좌표는 거리 계산/지도 표시를 위해 DECIMAL 권장
    - meetings.last_message_id 컬럼은 채팅방의 최신 메시지 ID를 빠르게 조회하기 위한 캐시로 추가하였다.
    기존에는 입장/동기화 시점에 chat_messages에서 MAX(id)를 조회해야 했지만,
    메시지 저장 시 last_chat_id를 함께 갱신하도록 설계하면 입장 시 meetings.last_chat_id를
    단순 조회하는 것만으로 최신 메시지 ID를 얻을 수 있어 성능적으로 유리하다.
    - INDEX(host_user_id, is_delete, created_at) → 내가 만든 모임 볼때 필요

퀵모임 규칙

1. 퀵 모임은 목록에 뜬다. (모임장만)
2. 방장을 제외한 게스트 참여자는 uuid로 관리 되며 해당 아이디는 로컬스토리지에 저장한다.
3. 3.회원가입을 한 사용자만 퀵 모임을 생성할 수 있다.
UNIQUE(id, host_user_id)

### 2. meeting_participants(모임 참여자)

- **설명**: 모임-회원 N:M 해소 + 역할/상태/읽음 기준 관리.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N |  | PK |
| meeting_id | BIGINT | N |  | FK → [meetings.id](http://meetings.id/) |
| user_id | BIGINT | N |  | FK → [users.id](http://users.id/) |
| role | ENUM('HOST','MEMBER') | N | 'MEMBER' | 역할 |
| status | ENUM('ACTIVE','INACTIVE','LEFT') | N | 'ACTIVE' | 참여 상태 |
| joined_at | DATETIME | N | CURRENT_TIMESTAMP | 참여 시각 |
| last_read_at | DATETIME | Y | NULL | 채팅 읽음 기준(마지막 읽은 메시지 id로 읽지 않은 사용자 수 계산) |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |
- **테이블 특이사항**
    - FK 관계: meeting_id → meetings, user_id → users
    - 핵심 제약
        - UNIQUE KEY (meeting_id, user_id) 한 유저가 같은 모임에 중복 참여 방지

## 채팅 도메인

### 1. chat_messages(채팅 메시지)

- **설명**: 모임 채팅 메시지 영구 저장. Redis는 “최근 메시지 캐시/실시간 성능”에 사용하고, RDB는 원본 저장소로 둔다.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| meeting_id | BIGINT | N |  | FK → [meetings.id](http://meetings.id/) |
| participant_id | BIGINT | N |  | FK → meeting_participants.id |
| type | ENUM('TEXT','IMAGE') | N | 'TEXT' | 메시지 타입 |
| message | TEXT | N |  | 본문(IMAGE면 URL/메타를 넣거나 별도 컬럼 추천) |
| is_delete | BOOLEAN | N | FALSE | 소프트 삭제 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
- **테이블 특이사항**
    - INDEX(meeting_id, id) → 방 기준으로 인덱스 범위를 좁힌 뒤 시간순으로 정렬(id가 시간에 따라 증가하기 때문)

---

## 알림 도메인

### 1. notifications(알림)

- **설명**: 사용자 알림을 통합 저장(초대/결과/쿠폰/정산/리뷰 요청 등). 알림의 읽음 처리는 개별처리됨
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| user_id | BIGINT | N |  | FK → [users.id](http://users.id/) (수신자) |
| noti_type | ENUM(...) | N |  | 알림 타입(예: MEETING_INVITE, VOTE_RESULT, COUPON_GRANTED, SETTLEMENT_REQUEST, REVIEW_REQUEST) |
| title | VARCHAR(50) | N |  | 제목 |
| content | TEXT | N |  | 내용 |
| target_id | BIGINT | Y | NULL | 관련 엔티티 id(모임/정산/쿠폰 등) |
| read_at | DATETIME | Y | NULL | 읽음 처리 시각 |
| is_delete | BOOLEAN | N | FALSE | 소프트 삭제 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
- **테이블 특이사항**
    - INDEX (`user_id`, `read_at`, `created_at`)

---

## 식당/추천/투표/리뷰 도메인

### 1. restaurants(식당)

- **설명**: AI와 공유하는 “식당 기본정보 마스터”. 중복 저장을 줄이고 모든 후보/리뷰가 참조하는 기준 테이블.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| category_id | BIGINT | N |  | FK→food_category.id |
| name | VARCHAR(100) | N |  | 식당명 |
| lat | DECIMAL(10,7) | N |  | 위도 |
| lng | DECIMAL(10,7) | N |  | 경도 |
| phone | VARCHAR(30) | Y | NULL | 전화번호(선택) |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |

### 2. meeting_restaurant_candidates(모임 후보 식당)

- **설명**: “특정 모임에서 추천/스와이프 대상으로 선정된 후보” 스냅샷. 모임별로 달라지는 거리/1차순위/버전 정보를 저장.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N |  | PK |
| meeting_id | BIGINT | N |  | FK → [meetings.id](http://meetings.id/) |
| restaurant_id | BIGINT | N |  | FK → [restaurants.id](http://restaurants.id/) |
| distance | INT | N |  | 약속 장소와 거리(m) |
| base_rank | INT | N |  | AI 1차 순위 |
| swipe_version | INT | N | 1 | 스와이프/추천 버전 |
- **테이블 특이사항**
    - 스와이프 재투표는 한 번만 가능하기 때문에 스와이프 버전은 1 또는 2
    - 추천 결과는 모임/시간/조건(반경, 인원, 선호) 등에 따라 달라지는 “스냅샷 데이터”이므로 `restaurants` 마스터와 분리
    - `swipe_version`을 두어 동일 모임에서도 재추천/재투표 라운드를 구분 가능

### 3. votes(투표)

- **설명**: 모임 후보 식당에 대한 사용자 반응(좋아요/싫어요/중립 + 슈퍼라이크) 기록.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| participant_id | BIGINT | N |  | FK → meeting_participants.id |
| candidate_restaurant_id | BIGINT | N |  | FK → meeting_restaurant_candidates.id |
| choice | ENUM('LIKE','DISLIKE','NEUTRAL') | N |  | 선택
•LIKE: 좋아요
•DISLIKE: 싫어요
•NEUTRAL: 중립 |
| is_super_like | BOOLEAN | N | FALSE | 슈퍼라이크 여부 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
- **테이블 특이사항**
    - “1인 1후보 1투표” 제약: UNIQUE(`candidate_restaurant_id`, `participant_id`)
    - is_uper_like: TRUE 면 최종 결과에서 LIKE 두 개로 계산

### 4. meeting_final_selections(모임 최종 선택)

- **설명**: 모임에서 최종 선택된 식당을 “사실”로 기록(AI 분석/히스토리 목적).
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N |  | PK |
| meeting_id | BIGINT | N |  |  FK → [meetings.id](http://meetings.id/) |
| restaurant_id | BIGINT | N |  | FK → [restaurants.id](http://restaurants.id/) |
| selected_at | DATETIME | Y | NULL | 최종 선택 시각 |

### 5. reviews(리뷰)

- **설명**: 식당에 대한 사용자 리뷰/별점 저장. 랭킹은 리뷰 집계로 산출.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| participant_id | BIGINT | N |  | FK→meeting_paritipants.id |
| restaurant_id | BIGINT | N |  | FK → [restaurants.id](http://restaurants.id/) |
| rating | TINYINT | N |  | 1~5 (서비스 로직/체크로 제한) |
| content | TEXT | Y | NULL | 리뷰 본문 |
| is_delete | BOOLEAN | N | FALSE | 소프트 삭제 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |
- **테이블 특이사항**
    - UNIQUE(`participant_id`,`restaurant_id`): 참여(모임,유저)당 식당 리뷰를 한 개만 작성 가능
    - rating 타입은 우선 MySQL 기준으로 작성(DB를 Postgres로 한다면 SMALLINT로 변경)

### 6. TAGS(태그)

- **설명**: 주차/예약/단체석/콜키지 등 태그 마스터.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| tag_name | VARCHAR(30) | N |  | 태그명 |

### 7. restaurant_tag_mapping(식당-태그 매핑)

- **설명**: 식당과 태그의 N:M 연결.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N |  | PK |
| restaurant_id | BIGINT | N |  | FK → [restaurant.id](http://restaurant.id/) |
| tag_id | BIGINT | N |  | FK → [tag.id](http://tag.id/) |
- **테이블 특이사항**
    - 대체키 사용 이유: 필드 추가 고려

---

## 정산(OCR) 도메인

### 1. meeting_settlements(모임 정산)

- **설명**: 모임당 1개의 정산 세션(영수증 1장)
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| meeting_id | BIGINT | N |  | FK → [meetings.id](http://meetings.id/) |
| settlement_status | ENUM('BEFORE_UPLOAD','UPLOADED_REVIEW’,’ASSIGNING','CALC_READY','CALCULATING','CALCULATED','COMPLETED') | N | BEFORE_UPLOAD | 정산 상태
• BEFORE_UPLOAD: 이미지 업로드 전
• UPLOADED_REVIEW: 업로드 후/추출 결과 확인(모임장이 확인중)
• ASSIGNING: 메뉴 배정 진행중(모임원 선택중)
• CALC_READY: 전원 배정 완료(계산 요청 가능)
• CALCULATED: 금액 계산 완료(송금 진행 단계)
• COMPLETED: 전원 송금 완료 → 정산 완료 |
| receipt_image_url | VARCHAR(500) | Y |  | 영수증 이미지 URL |
| total_amount | BIGINT | Y |  | 영수증 총액(원). OCR 완료 후 채움 |
| discount_amount | BIGINT | Y |  | 할인 금액 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |
- **테이블 특이사항**
    - UNIQUE(`meeting_id`) : 모임당 영수증 1장 정책 강제
    - settlement_status: 정산 상태 관리 및 상테에 따른 모임장 접근 페이지 관리를 위해 저장
    - total_amount: 할인 적용 전 총액
    

### 2. receipt_items(영수증 항목)

- **설명**: AI(OCR) 결과로 받은 메뉴 라인(이름/가격/개수/라인 총액)을 저장.
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| settlement_id | BIGINT | N |  | FK → meeting_settlements.id |
| item_name | VARCHAR(120) | N |  | 메뉴명 |
| unit_price | BIGINT | Y |  | 단가(원) |
| quantity | INT | N | 1 | 수량 |
| total_price | BIGINT | N |  | 메뉴별 총액(원) |

### 3. settlement_item_selections(항목 선택)

- **설명**: “누가 어떤 메뉴를 먹었는지” 저장(메뉴-사용자 매핑).
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BITINT | N | AUTO_INCREMENT | PK |
| item_id | BIGINT | N |  | FK → receipt_items.id |
| settlement_participant_id | BIGINT | N |  | FK →settlement_participants.id |

### 4. settlement_participants

- **설명**: 참여자별 정산 정보
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| settlement_id | BIGINT | N |  | FK → meeting_settlements.id |
| meeting_participant_id | BIGINT | N |  | FK → meetings_participants.id |
| selection_status | ENUM('IN_PROGRESS','SUBMITTED') | Y |  | 메뉴 배정 상태
• IN_PROGRESS: 메뉴 배정 중
• SUBMITTED: 메뉴 배정 완료 |
| amount_due | BIGINT | Y | NULL | 계산 후 확정 부담액(원) |
| payment_status | ENUM('UNPAID','REQUESTED','DONE') | N | 'UNPAID' | 송금 상태
• UNPAID: 미송금 상태
• REQUESTED: 송금 확인 요청 상태
• DONE: 송금 완료 상태 |
| payment_requested_at | DATETIME | Y | NULL | 송금 요청 시각 |
| payment_confirmed_at | DATETIME | Y | NULL | 완료 처리 시각 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| updated_at | DATETIME | N | CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 수정일시 |
- **테이블 특이사항**
    - selection_status: 모임원들의 메뉴 배정 상태에 따라 정산 과정을 파악하기 위해 저장
        - 모든 모임원들의 상태가 SUBMITTED 면 정산 계산 시작
    - payment_requested_at, payment_confirmed_at: 기록 및 알림을 위해 저장

---

## 이벤트/쿠폰 도메인

### 1. event(이벤트)

- **설명**: 기본적인 이벤트 정보
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| title | VARCHAR(50) | N |  | 이벤트 제목 |
| content | TEXT | N |  | 이벤트 내용 |
| start_at | DATETIME | N |  | 시작 일시 |
| end_at | DATETIME | N |  | 종료 일시 |
| event_image | VARCHAR(500) | Y |  | 이벤트 이미지 |
| capacity | BIGINT | Y |  | 최대 쿠폰 발급 가능 개수 |
| issued_count | BIGINT | N | 0 | 발급된 쿠폰 개수 |
| reward_qty | BIGINT | N | 1 | 보상 수량 |

### 2. event_participants(이벤트 참여자)

- **설명**: 이벤트 참여/보상 수령 이력
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| event_id | BIGINT | N |  | FK → [event.id](http://event.id/) |
| user_id | BIGINT | N |  | FK → [users.id](http://users.id/) |
| claimed_at | DATETIME | N | CURRENT_TIMESTAMP | 수령/참여 시각 |
- **테이블 특이사항**
    - UNIQUE(이벤트ID, 참여자 ID)
    - event 테이블과 1:N 관계 → 하나의 이벤트로 여러개의 쿠폰을 얻을 수 있음
    - 한번 참여한 이벤트는 취소가 불가능
    

### 3. event_coupon(쿠폰)

- **설명**: 사용자에게 지급되는 쿠폰 정보
- **컬럼**

| 컬럼명 | 타입 | 널 허용 | default value | 설명 및 특이사항 |
| --- | --- | --- | --- | --- |
| id | BIGINT | N | AUTO_INCREMENT | PK |
| event_participants_id | BIGINT | N |  | FK → event_participants.id |
| title | VARCHAR(50) | N |  | 쿠폰명 |
| content | TEXT | N |  | 설명 |
| expiration_period | DATETIME | N |  | 유효기간 |
| created_at | DATETIME | N | CURRENT_TIMESTAMP | 생성일시 |
| is_valid | BOOLEAN | N | TRUE | 사용 가능 여부 |
| is_delete | BOOLEAN | N | FALSE | 소프트 딜리트 |
| coupon_type | ENUM(SUPERLIKE) | N |  | 쿠폰 종류 |
- **테이블 특이사항**
    - 현재 쿠폰종류는 슈퍼라이크 쿠폰 1종류로 고정인 상태
    - 비즈니스 로직에서 ENUM으로 관리 예정