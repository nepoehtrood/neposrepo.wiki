데이터베이스 - OLTP(On-Line Transaction Processing) 데이터를 저장하는 자료저장소<br>
데이터웨어하우스 - OLAP(On-Line Analytical Processing) 데이터를 저장하는 자료저장소

<h2>OLTP</h2>
OLTP 데이터는 주로 비즈니스 업무를 처리하는 과정에서 발생하는 데이터, 네트워크 상의 여러 사용자가 실시간으로 데이터 갱신 및 조회하는 등의 단위 작업을 수행하며 발생

<h2>OLAP</h2>
OLAP 데이터는 최종 사용자들이 의사결정에 필요한 정보를 위해 다양한 분석을 하고 이러한 다차원 정보를 활용할 수 있게 하는 데이터들을 OLTP 시스템과 기업 외부의 데이터들을 처리하며 발생
<h2>OLTP와 OLAP 비교</h2>
<table>
<tr><th>특징</th><th>OLTP</th><th>OLAP</th></tr>
<tr><td>주요용도</td><td>오퍼레이셔널 트랜잭션</td><td>정보 분석</td></tr>
<tr><td>사용자</td><td>은행 창구원 등의 일반 사용자, DBA등</td><td>조직 관리자, 분석가 등의 지식근로자</td></tr>
<tr><td>데이터베이스 설계 기법</td><td>ER기반, 응용 프로그램 중심</td><td>스타/스노우 플레이크 기반, 주제 중심</td></tr>
<tr><td>데이터</td><td>현재 값 중심</td><td>시간에 따른 변화 중심</td></tr>
<tr><td>데이터 요약도</td><td>요약 대신 개개 데이터 값 중심</td><td>데이터의 요약 중심</td></tr>
<tr><td>직업 단위</td><td>짧고 간단한 트랜잭션 중심</td><td>대다수가 복잡한 질의</td></tr>
<tr><td>액세스 유형</td><td>읽고/쓰기 모두 필요</td><td>주로 읽기</td></tr>
<tr><td>액세스 레코드 수</td><td>수십 개 정도로 많지 않음</td><td>수백만 개 정도로 상대적으로 매우 많음</td></tr>
<tr><td>사용자 수</td><td>수천 명 단위로 상대적으로 많음</td><td>수백 명 단위로 상대적으로 적음</td></tr>
<tr><td>시스템 우선순위</td><td>높은 성능과 높은 유용성 우선</td><td>높은 유연성과 사용자 자율성 우선</td></tr>
<tr><td>시스템 성능 평가 척도</td><td>트랜잭션 처리량</td><td>질의 처리량과 응답시간</td></tr>
</table>

<h2>OLAP의 종류</h2>
<li>Multidimensional OLAP</li>
다차원 OLAP은 사용자 질의에 빠른 응답을 위해 다차원으로 구성되는 데이터베이스에 직접 index를 반영한 다차원 배열 사용<br>
ORACLE'S EXPRESS
<li>Relational OLAP</li>
RDMBS와 사용자 사이에서 복잡한 sql을 대신 생성하고, 다차원 연산을 수행하게 함, 주로 스타스키마 형태의 구조를 지원
<li>Hybrid OLAP</li>
신속한 응답의 장점(MOLP), raw data 검색(ROLAP)의 장점 모두 수용 / 저장공간은 MDB, RDB 모두 사용<br>
MS SQL SERVER FOR OLAP, ORACLE'S EXPRESS
<li>Desktop or Database OLAP</li>
다차원 데이터 분석을 위한 데이터 저장 및 데이터 프로세싱이 모두 클라이언트에서 발생, 처리