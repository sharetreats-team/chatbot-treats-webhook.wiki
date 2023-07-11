<h3>회원 (account)</h3>


테이블명 | 요구사항 ID | 테이블 설명
-- | -- | --
ACCOUNT | FO_USER | Viber 챗봇을 이용하는 사용자를 저장

<br>

칼럼명 | 칼럼 ID | 데이터타입 | Not Null | PK | FK | 기본값 | 제약조건
-- | -- | -- | -- | -- | -- | -- | --
Viber 계정 id | id | VARCHAR | Y | Y |   |   | UNIQUE
회원 이름 | name | VARCHAR | Y |   |   |   |  
avatar url | avatar | VARCHAR | Y |   |   |   |  
구독여부 | subscriptioin | VARCHAR | Y |   |   | SUBSCRIBE |  
포인트 | point | INT | Y |   |   |   |  
생성 날짜 | created_at | DATETIME | Y |   |   |   | NOT EDIT

<br>

---

<h3>선물내역 (gift_history)</h3>


테이블명 | 요구사항 ID | 테이블 설명
-- | -- | --
gift_history | FO_GIFT | 선물 정보를 저장

<br>

칼럼명 | 칼럼 ID | 데이터타입 | Not Null | PK | FK | 기본값 | 제약조건
-- | -- | -- | -- | -- | -- | -- | --
구매 id | gift_history_id | LONG | Y | Y |   |   | AUTO INCREMENT
사용가능여부 | availabilty | ENUM | Y |   |   |   |  
결제일 | created_at | DATETIME | Y |   |   |   |  
사용 기한 | expiration_date | DATETIME | Y |   |   |   |  
상품선물 상품 코드 | gift_code | VARCHAR(255) | Y |   |   |   |  
수령인 이름 | reciever_name | VARCHAR(255) | Y |   |   |   |  
수령인 이메일 | receiver_email | VARCHAR(255) | Y |   |   |   |  
전달 메시지 | message |   | Y |   |   |   |  
사용 포인트 (최종 결제 금액) | point | INT | Y |   |   |   |  
구매자 id | sender_id | LONG | Y |   | Y |   | UNIQUE
상품 id | product_id | LONG | Y |   | Y |   | AUTO INCREMENT

<br>

---

<h3>브랜드 (brand)</h3>


테이블명 | 요구사항 ID | 테이블 설명
-- | -- | --
BRAND | FO_BRAND | 챗봇 내에서 사용자에게 보여줄 브랜드 정보를 저장



칼럼명 | 칼럼 ID | 데이터타입 | Not Null | PK | FK | 기본값 | 제약조건
-- | -- | -- | -- | -- | -- | -- | --
브랜드 id | brand_id | VARCHAR | Y | Y |   |   | UNIQUE
브랜드 이름 | name | VARCHAR | Y |   |   |   |  
브랜드 로고 url | image | VARCHAR | Y |   |   |   |  
브랜드 노출 여부 | status | VARCHAR | Y |   |   | ACTIVATE |  
카테고리 | category_id | LONG | Y |   | Y |   |  

<br>

---

<h3>상품 (product)</h3>


테이블명 | 요구사항 ID | 테이블 설명
-- | -- | --
product | FO_PRODUCT | 상품 정보를 저장



칼럼명 | 칼럼 ID | 데이터타입 | Not Null | PK | FK | 기본값 | 제약조건
-- | -- | -- | -- | -- | -- | -- | --
상품 id | product_id | LONG | Y | Y |   |   | AUTO INCREMENT
상품명 | name | VARCHAR(255) | Y |   |   |   |  
상품 이미지 | image | VARCHAR(255) | Y |   |   |   |  
판매 가능 여부 | status | VARCHAR(255) | Y |   |   |   |  
상품 설명 | description | VARCHAR(255) | Y |   |   |   |  
상품 가격 | price | INT | Y |   |   |   |  
할인 가격 | discount_price | INT | Y |   |   |   |  
할인 매장 url | discount_shop | VARCHAR(255) | Y |   |   |   |  
브랜드 | brand | Brand | Y |   | Y |   | UNIQUE

<br>

---

<h3>할인코드 (discount_code)</h3>


테이블명 | 요구사항 ID | 테이블 설명
-- | -- | --
discount_code | FO_DISCOUNT | 할인 코드 정보를 저장


칼럼명 | 칼럼 ID | 데이터타입 | Not Null | PK | FK | 기본값 | 제약조건
-- | -- | -- | -- | -- | -- | -- | --
할인 코드 id | discount_code_id | LONG | Y | Y |   |   | AUTO INCREMENT
할인 코드 | code | VARCHAR(255) | Y |   |   |   |  
할인 정책 | discountcode_type | ENUM | Y |   |   |   |  
할인 금액 | discountcode_price | INT | Y |   |   |   |  

<br>

---

<h3>카테고리(brand_category)</h3>



테이블명 | 요구사항 ID | 테이블 설명
-- | -- | --
BRAND_CATEGORY | FO_CATEGORY | 브랜드를 분류하는 카테고리의 정보 저장



칼럼명 | 칼럼 ID | 데이터타입 | Not Null | PK | FK | 기본값 | 제약조건
-- | -- | -- | -- | -- | -- | -- | --
카테고리 id | category_id | VARCHAR | Y | Y |   |   | UNIQUE
카테고리 이름 | category_name | VARCHAR | Y |   |   |   |  
카테고리 색상 | color | VARCHAR | Y |   |   |   |  

