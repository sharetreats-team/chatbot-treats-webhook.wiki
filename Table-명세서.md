
<ul>
<li>
<h3>회원 (Account)</h3>


데이터베이스명 | 테이블명 | 요구사항 ID | 테이블 설명
-- | -- | -- | --
CHAT_BOT_TREATS | ACCOUNT | FO_USER | Viber 챗봇을 이용하는 사용자를 저장


</li>
</ul>


---



칼럼명 | 칼럼 ID | 데이터타입 | Not Null | PK | FK | 기본값 | 제약조건
-- | -- | -- | -- | -- | -- | -- | --
Viber 계정 id | id | VARCHAR | Y | Y |   |   | UNIQUE
회원 이름 | name | VARCHAR | Y |   |   |   |  
avatar url | avatar | VARCHAR | Y |   |   |   |  
구독여부 | subscriptioin | VARCHAR | Y |   |   | SUBSCRIBE |  
포인트 | point | INT | Y |   |   |   |  
생성 날짜 | created_at | DATETIME | Y |   |   |   | NOT EDIT

