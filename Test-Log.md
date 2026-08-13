# 데이터 추출
## Step 1 : 주요 테이블들의 모든 칼럼명 확인

<html>
<body>
<!--StartFragment--><html><head></head><body><div _ngcontent-ng-c569515675="" inline-copy-host="" class="markdown markdown-main-panel md-content enable-luminous-fast-follows enable-updated-hr-color stronger" id="model-response-message-contentr_816e21f280862952" aria-busy="false" aria-live="polite" dir="ltr" style="--animation-duration: 400ms; --fade-animation-function: ease-out; animation: auto ease 0s 1 normal none running none; appearance: none; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0); border: 0px rgb(31, 31, 31); inset: auto; clear: none; clip: auto; color: rgb(31, 31, 31); columns: auto; contain: none; container: none; content: normal; cursor: auto; cx: 0px; cy: 0px; d: none; direction: ltr; display: block; fill: rgb(0, 0, 0); filter: none; flex: 0 1 auto; flex-direction: column; float: none; gap: 0px; hyphens: manual; interactivity: auto; isolation: auto; margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px; marker: none; mask: none; offset: normal; opacity: 1; order: 0; orphans: 2; outline: rgb(31, 31, 31) none 2.4px; overlay: none; padding: 0px; page: auto; perspective: none; position: static; quotes: auto; r: 0px; resize: none; rotate: none; rule: 2.4px rgb(31, 31, 31); rx: auto; ry: auto; scale: none; speak: normal; stroke: none; transform: none; transition: all; translate: none; visibility: visible; widows: 2; x: 0px; y: 0px; zoom: 1; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important;"><div class="" dir="" style="animation: auto ease 0s 1 normal none running none; appearance: none; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0); border: 0px rgb(31, 31, 31); inset: auto; clear: none; clip: auto; color: rgb(31, 31, 31); columns: auto; contain: none; container: none; content: normal; cursor: auto; cx: 0px; cy: 0px; d: none; direction: ltr; display: block; fill: rgb(0, 0, 0); filter: none; flex: 0 1 auto; flex-direction: row; float: none; gap: normal; hyphens: manual; interactivity: auto; isolation: auto; margin-right: 0px; margin-bottom: 0px; margin-left: 0px; marker: none; mask: none; offset: normal; opacity: 1; order: 0; orphans: 2; outline: rgb(31, 31, 31) none 2.4px; overlay: none; padding: 0px; page: auto; perspective: none; position: static; quotes: auto; r: 0px; resize: none; rotate: none; rule: 2.4px rgb(31, 31, 31); rx: auto; ry: auto; scale: none; speak: normal; stroke: none; transform: none; transition: all; translate: none; visibility: visible; widows: 2; x: 0px; y: 0px; zoom: 1; margin-top: 0px !important; font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important;">제공해주신 데이터베이스 스키마 정의서를 각 테이블별로 묶어 깔끔한 마크다운 표 형식으로 정리했습니다.</div><h3 data-path-to-node="1" style="animation: auto ease 0s 1 normal none running none; appearance: none; background: none 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0); border: 0px rgb(31, 31, 31); inset: auto; clear: none; clip: auto; color: rgb(31, 31, 31); columns: auto; contain: none; container: none; content: normal; cursor: auto; cx: 0px; cy: 0px; d: none; direction: ltr; display: block; fill: rgb(0, 0, 0); filter: none; flex: 0 1 auto; flex-direction: row; float: none; gap: normal; hyphens: manual; interactivity: auto; isolation: auto; margin-top: 0px !important; margin-right: 0px; margin-bottom: 0px; margin-left: 0px; marker: none; mask: none; offset: normal; opacity: 1; order: 0; orphans: 2; outline: rgb(31, 31, 31) none 2.4px; overlay: none; padding: 0px; page: auto; perspective: none; position: static; quotes: auto; r: 0px; resize: none; rotate: none; rule: 2.4px rgb(31, 31, 31); rx: auto; ry: auto; scale: none; speak: normal; stroke: none; transform: none; transition: all; translate: none; visibility: visible; widows: 2; x: 0px; y: 0px; zoom: 1; font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important;">1. dbo.tbl가족총매출</h3>
컬럼명 | 데이터 타입 | 길이 | Null 허용
-- | -- | -- | --
가족ID | int | NULL | NO
총내방 | int | NULL | YES
총매출 | money | NULL | YES
총미수 | money | NULL | YES
총환불 | money | NULL | YES
당월내방 | int | NULL | YES
당월매출 | money | NULL | YES
메모 | text | 2147483647 | YES
최종수정일 | datetime | NULL | YES
최초내방일 | datetime | NULL | YES
최종내방일 | datetime | NULL | YES
장기고객관리 | tinyint | NULL | YES

</div></body></html><!--EndFragment-->
</body>
</html>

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
### 진료과LIB
183311	31101011		이강일	0	99	99
183312	31101011		염도성	0	99	99
183313	31101011		문정삼	0	99	99
183314	31101011		권구진	0	23	23
183315	31101011		정미혜	0	1	119
183316	31101011		서동혁	0	9	9
183317	31101011		박지현	0	9	9
183318	31101011		최재성	0	1	110
183319	31101011		민병달	0	15	15
183320	31101011		최현우	0	10	10

### tbl매출
500198873	2026-01-16 18:27:21.833	33	37320424	허내과의원	-----	-----
500198872	2026-01-16 17:58:23.293	46	37344439	바른연합정형외과	-----	-----
500198871	2026-01-16 17:33:42.833	46	37344439	바른연합정형외과	-----	-----
500198870	2026-01-16 17:33:23.343	46	37344439	바른연합정형외과	-----	-----
500198869	2026-01-16 17:22:56.383	43	37339176	월배정신건강의학과의원	-----	-----
500198868	2026-01-16 17:14:51.983	46	37344439	바른연합정형외과	-----	-----
500198867	2026-01-16 17:12:56.870	33	37320424	허내과의원	-----	-----
500198865	2026-01-16 17:01:11.000	33	37320424	허내과의원	-----	-----
500198864	2026-01-16 16:57:39.050	33	37320424	허내과의원	-----	-----
500198863	2026-01-16 16:52:21.170	43	37339176	월배정신건강의학과의원	-----	-----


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