# 데이터 추출
## Step 1 : 주요 테이블들의 모든 칼럼명 확인

### 1. dbo.tbl가족총매출

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| 가족ID | int | NULL | NO |
| 총내방 | int | NULL | YES |
| 총매출 | money | NULL | YES |
| 총미수 | money | NULL | YES |
| 총환불 | money | NULL | YES |
| 당월내방 | int | NULL | YES |
| 당월매출 | money | NULL | YES |
| 메모 | text | 2147483647 | YES |
| 최종수정일 | datetime | NULL | YES |
| 최초내방일 | datetime | NULL | YES |
| 최종내방일 | datetime | NULL | YES |
| 장기고객관리 | tinyint | NULL | YES |

---

### 2. dbo.tbl고객

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| 고객ID | int | NULL | NO |
| 가족ID | int | NULL | YES |
| 이름 | varchar | 100 | YES |
| 성별 | char | 2 | YES |
| 생년월일 | datetime | NULL | YES |
| 양음 | char | 2 | YES |
| 전화번호 | varchar | 50 | YES |
| 전화직장 | varchar | 50 | YES |
| 연락처 | varchar | 50 | YES |
| 우편번호 | char | 7 | YES |
| 시도 | varchar | 10 | YES |
| 구군 | varchar | 30 | YES |
| 동면 | varchar | 60 | YES |
| 아파트명 | varchar | 20 | YES |
| 동호 | varchar | 10 | YES |
| 주소 | varchar | 100 | YES |
| 주소사용 | bit | NULL | NO |
| email | varchar | 100 | YES |
| 등급 | varchar | 10 | YES |
| 점수 | int | NULL | YES |
| 구ID | varchar | 15 | YES |
| 수정일 | datetime | NULL | YES |
| active | bit | NULL | NO |
| 바코드 | varchar | 16 | YES |
| 바코드타입 | varchar | 4 | YES |
| 별칭 | varchar | 20 | YES |
| 비고1 | varchar | 100 | YES |
| 비고2 | varchar | 100 | YES |
| 음주 | tinyint | NULL | YES |
| 흡연 | tinyint | NULL | YES |
| 기혼 | tinyint | NULL | YES |
| 만성질환 | varchar | 2000 | YES |
| 특이사항 | varchar | 2000 | YES |
| 조합구분 | varchar | 16 | YES |
| 조합기호 | varchar | 16 | YES |
| 조합명칭 | varchar | 64 | YES |
| 증번호 | varchar | 20 | YES |
| 피보험자 | varchar | 34 | YES |
| 관계 | varchar | 12 | YES |
| 만기일 | datetime | NULL | YES |
| 총내방 | int | NULL | NO |
| 총매출 | money | NULL | NO |
| 총미수 | money | NULL | NO |
| 총환불 | money | NULL | NO |
| 당월내방 | int | NULL | NO |
| 당월매출 | money | NULL | NO |
| 최초내방일 | datetime | NULL | NO |
| 최종내방일 | datetime | NULL | NO |
| 장기고객관리 | tinyint | NULL | YES |
| 최종수정일 | datetime | NULL | NO |
| 신생아 | tinyint | NULL | YES |
| 생일나이계산 | bit | NULL | NO |
| 사용빈도 | int | NULL | NO |
| 취득일 | smalldatetime | NULL | NO |
| 상실일 | smalldatetime | NULL | NO |
| 중증환자등록번호 | varchar | 15 | YES |
| 중증환자등록번호취득일 | smalldatetime | NULL | YES |
| IsSMS | bit | NULL | NO |
| IsSMSCallBack | bit | NULL | NO |
| 수진자조회일 | smalldatetime | NULL | NO |
| 현금영수증카드 | varchar | 20 | NO |
| 보호자이름 | varchar | 24 | NO |
| 희귀난치승인일 | smalldatetime | NULL | NO |
| 희귀난치종료일 | smalldatetime | NULL | NO |
| 차상위시작일 | smalldatetime | NULL | NO |
| 차상위종료일 | smalldatetime | NULL | NO |
| 차상위구분 | tinyint | NULL | NO |
| 차상위특정기호 | varchar | 4 | NO |
| 산정특례희귀등록번호 | varchar | 15 | NO |
| 산정특례희귀등록일 | smalldatetime | NULL | NO |
| 산정특례화상등록번호 | varchar | 15 | YES |
| 산정특례화상등록일 | smalldatetime | NULL | YES |
| 동일성분의약품제한등록일 | datetime | NULL | YES |
| 동일성분의약품제한종료일 | datetime | NULL | YES |
| 보호자주민번호 | varbinary | 128 | YES |
| 주민등록번호 | varbinary | 128 | YES |
| 피주민등록번호 | varbinary | 128 | YES |
| 이름2 | varchar | 24 | YES |
| 산정특례결핵등록번호 | varchar | 15 | YES |
| 산정특례결핵등록일 | smalldatetime | NULL | YES |
| 중증환자등록번호종료일 | smalldatetime | NULL | YES |
| 산정특례희귀종료일 | smalldatetime | NULL | YES |
| 산정특례화상종료일 | smalldatetime | NULL | YES |
| 산정특례결핵종료일 | smalldatetime | NULL | YES |
| 산정특례극희귀등록번호 | varchar | 50 | YES |
| 산정특례극희귀등록일 | smalldatetime | NULL | YES |
| 산정특례극희귀종료일 | smalldatetime | NULL | YES |
| 산정특례상세불명희귀등록번호 | varchar | 50 | YES |
| 산정특례상세불명희귀등록일 | smalldatetime | NULL | YES |
| 산정특례상세불명희귀종료일 | smalldatetime | NULL | YES |
| 소득공제제외 | bit | NULL | NO |
| 조산아등록번호 | varchar | 50 | YES |
| 조산아등록일 | smalldatetime | NULL | YES |
| 조산아종료일 | smalldatetime | NULL | YES |
| 산정특례중증치매등록번호 | varchar | 15 | YES |
| 산정특례중증치매등록일 | smalldatetime | NULL | YES |
| 산정특례중증치매종료일 | smalldatetime | NULL | YES |
| 외국인 | bit | NULL | NO |
| 산정특례중증난치등록번호 | varchar | 15 | YES |
| 산정특례중증난치등록일 | smalldatetime | NULL | YES |
| 산정특례중증난치종료일 | smalldatetime | NULL | YES |
| 산정특례기타염색체등록번호 | varchar | 15 | YES |
| 산정특례기타염색체등록일 | smalldatetime | NULL | YES |
| 산정특례기타염색체종료일 | smalldatetime | NULL | YES |
| 여권번호 | varbinary | 128 | YES |
| 산정특례잠복결핵등록번호 | varchar | 15 | YES |
| 산정특례잠복결핵등록일 | smalldatetime | NULL | YES |
| 산정특례잠복결핵종료일 | smalldatetime | NULL | YES |
| 자립준비청년시작일 | smalldatetime | NULL | YES |
| 자립준비청년종료일 | smalldatetime | NULL | YES |
| 본인확인시작일 | datetime | NULL | YES |
| 본인확인종료일 | datetime | NULL | YES |
| 실손알림톡동의일자 | datetime | NULL | YES |
| 실손환자CI | varchar | 100 | YES |
| 주민번호HASH | varchar | 100 | YES |
| 실손자동알림여부 | bit | NULL | YES |

---

### 3. dbo.tbl매출

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| 조제판매ID | int | NULL | NO |
| 고객ID | int | NULL | NO |
| 내방일 | datetime | NULL | NO |
| 구분 | varchar | 8 | YES |
| 보험 | bit | NULL | NO |
| 사용자ID | varchar | 10 | YES |
| 조제일수 | int | NULL | YES |
| 다음내방일 | datetime | NULL | YES |
| 장기조제 | tinyint | NULL | YES |
| 최종수정일 | datetime | NULL | YES |
| 신증 | tinyint | NULL | YES |
| 진료구분 | varchar | 60 | YES |
| 조제일수인정 | tinyint | NULL | YES |
| 교부번호 | varchar | 64 | YES |
| 사용기간 | int | NULL | YES |
| 분할 | varchar | 20 | YES |
| 복용시간 | varchar | 20 | YES |
| 영수증 | tinyint | NULL | YES |
| 복약지도 | bit | NULL | YES |
| 복약지도코드 | varchar | 60 | YES |
| 발행일 | datetime | NULL | YES |
| 특정기호 | varchar | 50 | YES |
| 공상구분 | tinyint | NULL | YES |
| 진료기관구분 | varchar | 20 | YES |
| 산정코드 | varchar | 3 | YES |
| email전송 | varchar | 1 | YES |
| 처방전일련번호 | int | NULL | YES |
| 영수증발행일 | datetime | NULL | YES |
| 영수증일련번호 | int | NULL | YES |
| 임시저장 | bit | NULL | NO |
| 조제약사ID | varchar | 10 | NO |
| 묶음코드 | varchar | 10 | YES |
| 처방전발행기관ID | int | NULL | NO |
| 요양급여일수 | int | NULL | YES |
| 현금영수증iD | int | NULL | YES |
| 약사본인조제여부 | bit | NULL | YES |
| iUBDocCode | varchar | 20 | YES |
| 의료급여승인ID | int | NULL | NO |
| 임부 | bit | NULL | NO |
| 조제약사 | varchar | 50 | YES |
| 복약지도시각 | datetime | NULL | YES |
| 수납창수납 | bit | NULL | NO |
| 라벨프린트 | bit | NULL | YES |
| 신용카드ID | int | NULL | YES |
| 달빛어린이 | bit | NULL | YES |
| 가루약 | int | NULL | YES |
| 의료급여자격조회ID | int | NULL | NO |
| 약봉투출력여부 | bit | NULL | YES |
| 조제료산정안함 | bit | NULL | YES |
| Is자가투여주사제 | bit | NULL | YES |
| 조제료미산정Type | int | NULL | YES |
| 조제Flag | int | NULL | YES |
| 코로나확진 | bit | NULL | YES |
| 소명자료 | bit | NULL | YES |
| 코로나확진대면 | bit | NULL | YES |
| 비대면 | int | NULL | YES |
| 수진자본인확인여부 | bit | NULL | YES |
| 도서벽지 | bit | NULL | YES |
| POSID | int | NULL | YES |

---

### 4. dbo.TBL매출의료급여자격조회

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| 의료급여자격조회ID | int | NULL | NO |
| 고객ID | int | NULL | NO |
| 조제판매ID | int | NULL | NO |
| 수진자성명 | varchar | 40 | YES |
| 의료급여기관번호 | varchar | 8 | NO |
| 자격여부 | tinyint | NULL | NO |
| 자격취득일 | varchar | 8 | NO |
| 세대주성명 | varchar | 40 | NO |
| 보장기관기호 | varchar | 11 | YES |
| 시설기호 | varchar | 11 | NO |
| 급여제한일자 | varchar | 8 | NO |
| 본인부담여부 | varchar | 4 | NO |
| 건강생활유지비잔액 | money | NULL | NO |
| 선택기관기호1 | varchar | 8 | NO |
| 선택기관기호2 | varchar | 8 | NO |
| 선택기관기호3 | varchar | 8 | NO |
| 선택기관기호4 | varchar | 8 | NO |
| 선택기관이름1 | varchar | 50 | NO |
| 선택기관이름2 | varchar | 50 | NO |
| 선택기관이름3 | varchar | 50 | NO |
| 선택기관이름4 | varchar | 50 | NO |
| 출국자여부 | varchar | 1 | NO |
| 장애인등록일자 | varchar | 18 | NO |
| 서버메시지Code | varchar | 8 | NO |
| 서버메시지 | varchar | 300 | NO |
| MsgType | varchar | 2 | NO |
| ClientInfo | varchar | 50 | NO |
| 데이터입력일자 | varchar | 15 | NO |
| 승인경로 | tinyint | NULL | NO |
| State | tinyint | NULL | NO |
| 최종수정일 | datetime | NULL | NO |
| 진료일자 | varchar | 8 | YES |
| 희귀난치대상자 | varchar | 45 | YES |
| 산전산모대상자 | varchar | 91 | YES |
| 차상위대상자 | varchar | 21 | YES |
| 중증암등록대상자 | varchar | 48 | YES |
| 약국환자정보 | varchar | 70 | NO |
| 산정특례화상등록대상자 | varchar | 40 | YES |
| 동일성분의약품제한자 | varchar | 16 | YES |
| 담당자주민번호 | varbinary | 128 | YES |
| 수진자주민번호 | varbinary | 128 | YES |
| 급여제한코드 | varchar | 2 | YES |
| 산정특례결핵등록대상자 | varchar | 50 | YES |
| 산정특례극희귀등록대상자 | varchar | 50 | YES |
| 산정특례상세불명희귀등록대상자 | varchar | 50 | YES |
| 조산아등록대상자 | varchar | 26 | YES |
| 산정특례중증치매등록대상자 | varchar | 70 | YES |
| 장애여부 | varchar | 1 | YES |
| 산정특례중증난치등록대상자 | varchar | 50 | YES |
| 산정특례기타염색체등록대상자 | varchar | 50 | YES |
| 국적구분 | varchar | 2 | YES |
| 요양병원입원여부 | varchar | 1 | YES |
| 산정특례잠복결핵등록대상자 | varchar | 50 | YES |
| 임신출산진료비잔액 | money | NULL | YES |
| 비대면진료대상정보 | varchar | 10 | YES |
| 자립준비청년대상자 | varchar | 20 | YES |

---

### 5. dbo.tbl조제약품

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| 조제판매ID | int | NULL | YES |
| 내방일 | datetime | NULL | YES |
| 고객ID | int | NULL | YES |
| 약품ID | int | NULL | YES |
| 약품코드 | varchar | 10 | YES |
| 투약일수 | int | NULL | YES |
| 보험 | bit | NULL | NO |
| 항목구분 | char | 4 | YES |
| 판매단위 | varchar | 50 | YES |
| 소모량 | real | NULL | YES |
| 판매량 | real | NULL | YES |
| 판매단가 | money | NULL | YES |
| 보험단가 | money | NULL | YES |
| 입고단위 | varchar | 50 | YES |
| 입고단가 | money | NULL | YES |
| 관계 | real | NULL | YES |
| 마진 | money | NULL | YES |
| 약품순서 | int | NULL | YES |
| 최종수정일 | datetime | NULL | YES |
| 제약사 | varchar | 64 | YES |
| 거래처 | varchar | 64 | YES |
| 일회투약량 | real | NULL | YES |
| 일일투여회수 | int | NULL | YES |
| 조제구분 | tinyint | NULL | YES |
| 용법코드 | varchar | 20 | YES |
| 저가대체약품ID | int | NULL | YES |
| 전액본인부담 | bit | NULL | NO |
| DUR확인코드 | varchar | 1 | YES |
| DUR확인시간 | varchar | 4 | YES |
| DUR관련청구코드 | varchar | 9 | YES |
| DUR확인자성명 | varchar | 30 | YES |
| DUR확인내용 | varchar | 500 | YES |
| 명세서메모 | varchar | 350 | YES |
| 연말약품 | bit | NULL | YES |
| 저함량사유코드 | varchar | 1 | NO |
| 저함량조제사유 | varchar | 200 | NO |
| 동일성분중복처방사유코드 | varchar | 1 | NO |
| 무상지원 | bit | NULL | NO |
| WAPPid | int | NULL | YES |
| 보훈전액본인부담 | bit | NULL | NO |
| ISPRN | bit | NULL | NO |
| IsRepeat | bit | NULL | NO |
| 백대백미만본인부담률 | money | NULL | YES |
| 출력 | bit | NULL | YES |
| 가루약 | bit | NULL | YES |
| 대체약품ID | int | NULL | YES |

---

### 6. dbo.TBL진료과LIB

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| ID | int | NULL | NO |
| 요양기관번호 | varchar | 8 | NO |
| 종합병원명 | varchar | 50 | YES |
| 의사명 | varchar | 50 | YES |
| 의사면허번호 | varchar | 6 | YES |
| 진료과코드1 | varchar | 3 | NO |
| 진료과코드2 | varchar | 3 | YES |
| 의사명2 | varchar | 50 | YES |

---

### 7. dbo.tbl처방병명

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| 조제판매ID | int | NULL | YES |
| 병명코드 | varchar | 10 | YES |
| 분류기호 | varchar | 10 | YES |
| 한글병명 | varchar | 124 | YES |
| 영문병명 | varchar | 124 | YES |
| 과목 | varchar | 20 | YES |
| 주상병Ck | bit | NULL | NO |
| 의증Ck | bit | NULL | NO |
| 병명순서 | int | NULL | YES |
| 최종수정일 | datetime | NULL | YES |

---

### 8. dbo.tbl처방전

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| 처방전ID | int | NULL | NO |
| 조제판매ID | int | NULL | YES |
| 내방일 | datetime | NULL | YES |
| 조제일수 | int | NULL | YES |
| 조합기호 | varchar | 16 | YES |
| 조합명칭 | varchar | 64 | YES |
| 조합구분 | varchar | 16 | YES |
| 증번호 | varchar | 20 | YES |
| 피보험자 | varchar | 34 | YES |
| 관계 | varchar | 12 | YES |
| 만기일 | datetime | NULL | YES |
| 신증 | tinyint | NULL | YES |
| 발행기관기호 | varchar | 64 | YES |
| 교부번호 | varchar | 32 | YES |
| 참고사항 | varchar | 140 | YES |
| 보험구분 | varchar | 6 | YES |
| 발행일 | datetime | NULL | YES |
| 발행기관 | varchar | 64 | YES |
| 진료의명 | varchar | 20 | YES |
| 진료의면허번호 | varchar | 6 | YES |
| 면허종별 | varchar | 10 | YES |
| 재해발생일 | datetime | NULL | YES |
| Email | varchar | 64 | YES |
| 의료기관전화번호 | varchar | 20 | YES |
| 의료기관FAX | varchar | 20 | YES |
| 이름 | varchar | 24 | YES |
| 질병분류기호1 | varchar | 10 | YES |
| 질병분류기호2 | varchar | 10 | YES |
| 용법 | varchar | 140 | YES |
| 사용기간 | int | NULL | YES |
| 약국명 | varchar | 64 | YES |
| 약사명 | varchar | 12 | YES |
| 메시지ID | varchar | 25 | YES |
| 원메시지ID | varchar | 25 | YES |
| 발행번호 | varchar | 13 | YES |
| 원발행번호 | varchar | 13 | YES |
| 유효기간 | datetime | NULL | YES |
| 처방전상태 | varchar | 16 | NO |
| 송신자ID | varchar | 8 | YES |
| 수신자ID | varchar | 8 | YES |
| 전화번호 | varchar | 14 | YES |
| 택배 | bit | NULL | YES |
| 지불 | bit | NULL | YES |
| 주소 | varchar | 80 | YES |
| 지불보장금액 | varchar | 10 | YES |
| DF파일명 | varchar | 21 | YES |
| 대체 | tinyint | NULL | YES |
| 지정여부 | tinyint | NULL | YES |
| 수신일 | datetime | NULL | YES |
| 특정기호 | varchar | 8 | YES |
| 처방전구분 | varchar | 60 | YES |
| 발행기관사업자번호 | varchar | 16 | YES |
| 질병분류기호3 | varchar | 10 | YES |
| 수진자전화번호 | varchar | 14 | YES |
| 수진자핸드폰번호 | varchar | 14 | YES |
| ErrCode | varchar | 8 | YES |
| ErrMsg | varchar | 124 | YES |
| 처방전발행번호 | varchar | 16 | YES |
| 처방전저장동의 | varchar | 3 | YES |
| 주민등록번호 | varbinary | 128 | YES |
| 피주민등록번호 | varbinary | 128 | YES |
| 질병분류기호4 | varchar | 10 | YES |
| 질병분류기호5 | varchar | 10 | YES |
| IsRead | bit | NULL | YES |
| EMR업체코드 | varchar | 3 | YES |
| EMR제품명 | varchar | 20 | YES |

---

### 9. dbo.TBLLib

| 컬럼명 | 데이터 타입 | 길이 | Null 허용 |
|---|---|---|---|
| ID | int | NULL | NO |
| 등록 | bit | NULL | NO |
| 약품명 | varchar | 124 | NO |
| 속명 | varchar | 124 | NO |
| 제약사 | varchar | 64 | NO |
| 코드구분 | char | 2 | NO |
| 항목구분 | char | 4 | NO |
| 바코드 | varchar | 16 | NO |
| DI코드 | varchar | 15 | NO |
| 최종수정일 | datetime | NULL | YES |
| sUBDibCode | varchar | 21 | YES |
| 향정마약구분ID | tinyint | NULL | NULL |

### 1단계 칼럼 검증 결과
1. 완벽하게 일치하는 테이블 (수정 불필요)

dbo.tbl매출, dbo.tbl고객, dbo.tbl가족총매출, dbo.tbl처방전, dbo.tbl처방병명, dbo.TBLLib

위 테이블들은 처음에 계획했던 칼럼명(조제판매ID, 고객ID, 내방일 등)이 모두 정확하게 존재합니다.

2. 수정 및 구체화가 필요한 칼럼 (★중요)

dbo.tbl조제약품:

총투약일수 ➔ 투약일수 (실제 존재하는 칼럼명으로 변경해야 합니다)

dbo.TBL매출의료급여자격조회:

처음 계획 시 '중증암/산정특례/산모 대상자 여부'라고 뭉뚱그려 표현했는데, 실제로는 단일 칼럼이 아니라 아주 세분화되어 있습니다.

추출 제안 칼럼: 중증암등록대상자, 산전산모대상자, 산정특례화상등록대상자, 희귀난치대상자 등 분석에 필요한 특정 칼럼을 명시해서 추출하는 것으로 계획을 수정해야 합니다. (우선 주요 대상자 칼럼 4~5개를 모두 가져오는 것으로 프롬프트에 반영하겠습니다)

3. 2단계 조인(Join)을 위한 결정적 단서 발견

우려하셨던 dbo.TBL진료과LIB 테이블에 요양기관번호, 의사면허번호 등의 칼럼이 확인되었습니다.

이 정보들은 dbo.tbl처방전에 있는 진료의면허번호, 발행기관기호 또는 dbo.tbl매출의 처방전발행기관ID와 어떻게 연결되는지 파악할 수 있는 핵심 키가 될 것입니다.

## Step 2 : TBL진료과LIB, tbl매출 샘플 테이블 간 조인키 확인
### 1. TBL진료과LIB (샘플 데이터)

| ID | 요양기관번호 | 종합병원명 | 의사명 | 의사면허번호 | 진료과코드1 | 진료과코드2 |
|---|---|---|---|---|---|---|
| 183311 | 31101011 | | ----- | 0 | 99 | 99 |
| 183312 | 31101011 | | ----- | 0 | 99 | 99 |
| 183313 | 31101011 | | ----- | 0 | 99 | 99 |
| 183314 | 31101011 | | ----- | 0 | 23 | 23 |
| 183315 | 31101011 | | ----- | 0 | 1 | 119 |
| 183316 | 31101011 | | ----- | 0 | 9 | 9 |
| 183317 | 31101011 | | ----- | 0 | 9 | 9 |
| 183318 | 31101011 | | ----- | 0 | 1 | 110 |
| 183319 | 31101011 | | ----- | 0 | 15 | 15 |
| 183320 | 31101011 | | ----- | 0 | 10 | 10 |


### 2. tbl매출 조인 결과 (샘플 데이터)

| 조제판매ID | 내방일 | 처방전발행기관ID | 발행기관기호 | 발행기관명 | 진료의명 | 의사면허번호 |
|---|---|---|---|---|---|---|
| 500198873 | 2026-01-16 18:27:21.833 | 33 | 37320424 | 허내과의원 | ----- | ----- |
| 500198872 | 2026-01-16 17:58:23.293 | 46 | 37344439 | 바른연합정형외과 | ----- | ----- |
| 500198871 | 2026-01-16 17:33:42.833 | 46 | 37344439 | 바른연합정형외과 | ----- | ----- |
| 500198870 | 2026-01-16 17:33:23.343 | 46 | 37344439 | 바른연합정형외과 | ----- | ----- |
| 500198869 | 2026-01-16 17:22:56.383 | 43 | 37339176 | 월배정신건강의학과의원 | ----- | ----- |
| 500198868 | 2026-01-16 17:14:51.983 | 46 | 37344439 | 바른연합정형외과 | ----- | ----- |
| 500198867 | 2026-01-16 17:12:56.870 | 33 | 37320424 | 허내과의원 | ----- | ----- |
| 500198865 | 2026-01-16 17:01:11.000 | 33 | 37320424 | 허내과의원 | ----- | ----- |
| 500198864 | 2026-01-16 16:57:39.050 | 33 | 37320424 | 허내과의원 | ----- | ----- |
| 500198863 | 2026-01-16 16:52:21.170 | 43 | 37339176 | 월배정신건강의학과의원 | ----- | ----- |

### tbl매출의 처방전발행기관ID와 TBL진료과LIB의 ID가 연결됨
1. 8자리 표준 병원 코드의 일치 (결정적 단서)

* **TBL진료과LIB 샘플:** ID `183311` 옆에 `31101011`이라는 8자리 숫자가 있습니다. (칼럼명: `요양기관번호`)
* **tbl매출 샘플:** 기관ID `33` 옆에 `37320424`라는 8자리 숫자가 있습니다. (칼럼명: `발행기관기호`)

한국의 의료 데이터에서 이 '8자리 숫자'는 건강보험심사평가원에서 부여하는 **요양기관 기호**입니다. 두 테이블 모두 병원을 식별하는 동일한 국가 표준 코드를 품고 있다는 것은, 두 테이블이 '병원(처방기관)'이라는 같은 대상을 다루고 있다는 뜻입니다.

2. 마스터 테이블과 거래 테이블의 관계 (DB 구조)

테이블의 이름과 역할을 보면 관계가 명확해집니다.

* **`TBL진료과LIB` (마스터/사전):** 전국의 수많은 병원 목록을 사전처럼 모아둔 테이블입니다. 여기서 `ID`는 단순히 이 사전의 등록 순번(고유번호)입니다.
* **`tbl매출` (거래 내역):** 약국에서 매일 발생하는 조제 기록입니다. 매출 기록에 병원 이름(월배정신건강의학과의원)이나 8자리 기호를 매번 길게 텍스트로 적으면 DB 용량이 낭비되고 검색이 느려집니다.
* **연결 방식:** 따라서 약국 시스템은 사전(`TBL진료과LIB`)에 등록된 병원의 순번인 `ID` 값(예: 33번)만 `tbl매출`의 `처방전발행기관ID`에 기록해 두고, 필요할 때 두 번호를 매칭시켜 병원 이름을 불러옵니다.

### 3. 샘플에서 번호 차이가 그렇게 컸던 이유

아마 무작위 10줄(TOP 10)을 뽑는 쿼리를 실행하셨을 텐데, 이때 추출된 데이터의 성격이 달랐기 때문입니다.

* **183311 (TBL진료과LIB):** 최근에 시스템 업데이트를 통해 전국 병원 데이터베이스가 추가로 일괄 등록되면서, 번호표가 아주 뒤쪽인 18만 번대 병원들이 샘플 상위에 잡힌 것입니다.
* **33, 43, 46 (tbl매출):** 반면 매출 테이블의 샘플은 **해당 약국에 실제로 처방전을 자주 보내는 근처 동네 병원들**입니다. 이 로컬 병원들은 약국이 시스템을 처음 도입할 때 '자주 쓰는 병원'으로 가장 먼저 사전(LIB)에 등록되었을 것이므로, 33번이나 46번 같은 아주 빠른 앞번호를 부여받았을 것입니다.

결론적으로 숫자 값 자체가 비슷해서가 아니라, "DB 설계 원칙상 매출 테이블은 병원 마스터 테이블의 ID를 참조하도록 만들어지며, 두 테이블 모두 요양기관기호를 공통으로 가지고 있다"는 점을 근거로 파악한 것입니다.

### 전체 칼럼 추출 중간 결과

| 조제판매ID | 고객ID | 내방일 | 처방조제일수 | 다음내방일 | 처방전발행기관ID | 가족ID | 성별 | 생년월일 | 가족총내방 | 가족총매출 | 보험구분 | 발행기관기호 | 병명코드 | 분류기호 | 약품ID | 투약일수 | 일회투약량 | 일일투여회수 | 소모량 | 약품명 | 속명 | 제약사 | 중증암등록대상자 | 산전산모대상자 | 희귀난치대상자 | 차상위대상자 | 진료과코드1 | 진료과코드2 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | G470 | G470 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 24 | 24 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | F432 | F432 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 24 | 24 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | G470 | G470 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 24 | 24 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | F432 | F432 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 13 | 13 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | G470 | G470 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 13 | 13 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | F432 | F432 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 3 | 3 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | G470 | G470 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 3 | 3 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | F432 | F432 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 5 | 5 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | G470 | G470 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 5 | 5 |
| 500185146 | 19030 | 2025-03-25 13:17:32.350 | 10 | 2025-04-04 13:17:32.350 | 303 | 19048 | 여 | 1973-03-19 00:00:00.000 | 17 | 136800.00 | 005100 | 37100025 | F432 | F432 | 1842 | 10 | 1 | 1 | 10 | 호의주(가벡세이트메실산염) | 호의주(가벡세이트메실산염) | 동아에스티(주) | | | | | 13 | 13 |

#### 분석
* 진료과코드의 경우 22만개의 데이터 중 3천여개만 출력됨.
* 학습 데이터로 사용 불가 판단하여 진료과 테이블을 제외하기로 결정

### raw data 추출 완료

조제판매ID | 고객ID | 내방일 | 처방조제일수 | 다음내방일 | 처방전발행기관ID | 가족ID | 성별 | 생년월일 | 가족총내방 | 가족총매출 | 보험구분 | 발행기관기호 | 병명코드 | 분류기호 | 약품ID | 투약일수 | 일회투약량 | 일일투여회수 | 소모량 | 약품명 | 속명 | 제약사 | 중증암등록대상자 | 산전산모대상자 | 희귀난치대상자 | 차상위대상자
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
500178089 | 14327 | 23:22.2 | 7 | 23:22.2 | 43 | 14345 | 여 | 1988-07-15 | 159 | 3699400 | 5100 | 37339176 |   |   | 6154 | 7 | 1 | 2 | 14 | 세레판연질캅셀 | 세레판연질캅셀 | 아주약품 |   |   |   |  
500178091 | 17060 | 26:11.6 | 14 | 26:11.6 | 46 | 17078 | 여 | 1937-02-07 | 39 | 1490 | 5100 | 37344439 | S7318 | S7318 | 1431 | 14 | 1 | 2 | 28 | 클라씨린정(아목시실린·클라불란산칼륨)_(1정) | 클라씨린정(아목시실린·클라불란산칼륨)_(1정) | 동광제약(주) |   |   |  
500178091 | 17060 | 26:11.6 | 14 | 26:11.6 | 46 | 17078 | 여 | 1937-02-07 | 39 | 1490 | 5100 | 37344439 | M4786 | M4786 | 1431 | 14 | 1 | 2 | 28 | 클라씨린정(아목시실린·클라불란산칼륨)_(1정) | 클라씨린정(아목시실린·클라불란산칼륨)_(1정) | 동광제약(주) |   |   |  
500178091 | 17060 | 26:11.6 | 14 | 26:11.6 | 46 | 17078 | 여 | 1937-02-07 | 39 | 1490 | 5100 | 37344439 | S7318 | S7318 | 6520 | 14 | 1 | 2 | 28 | 동화케토프로펜주사액 | 동화케토프로펜주사액 | 동화약품 |   |   |   |  
500178091 | 17060 | 26:11.6 | 14 | 26:11.6 | 46 | 17078 | 여 | 1937-02-07 | 39 | 1490 | 5100 | 37344439 | M4786 | M4786 | 6520 | 14 | 1 | 2 | 28 | 동화케토프로펜주사액 | 동화케토프로펜주사액 | 동화약품 |   |   |   |  
500178092 | 5072 | 30:59.0 | 60 | 30:59.0 | 30 | 5072 | 여 | 1951-02-10 |   |   |   |   | I109 | I109 | 1983 | 60 | 1 | 2 | 120 | 유유아이나정 | 유유아이나정 | 유유산업 |   |   |   |  
500178092 | 5072 | 30:59.0 | 60 | 30:59.0 | 30 | 5072 | 여 | 1951-02-10 |   |   |   |   | I110 | I110 | 1983 | 60 | 1 | 2 | 120 | 유유아이나정 | 유유아이나정 | 유유산업 |   |   |   |  
500178092 | 5072 | 30:59.0 | 60 | 30:59.0 | 30 | 5072 | 여 | 1951-02-10 |   |   |   |   | I109 | I109 | 1132 | 60 | 1 | 2 | 120 | 쎌라콤연질캅셀 | 쎌라콤연질캅셀 | 종근당 |   |   |   |  
500178092 | 5072 | 30:59.0 | 60 | 30:59.0 | 30 | 5072 | 여 | 1951-02-10 |   |   |   |   | I110 | I110 | 1132 | 60 | 1 | 2 | 120 | 쎌라콤연질캅셀 | 쎌라콤연질캅셀 | 종근당 |   |   |   |  

* 약 22만개의 raw data 추출하여 CSV 파일로 저장 완료