https://lrl.kr/ocqH

Account
  - Database
       - container ( == Table) 


cosmosDB type 은 최초 설정 시 이후 변경 안됨 

CosmoDB for NoSQL 내부는 단일 엔진

기본은 DocumentDB



접근 정보/경로는 Account 가 가지고 있음 https://{account}.documents.azure.com

globally Unique 한 name 
account 생성의 limit은 없으나 암묵적으로 제한이 걸려 MS 에 서비스 리밋 체크 요청 해야 함 



CosmosDB 의 Core SQL <> MySQL 
- API 사용만 유사하고 내부 스키마 구조는 다름
- mySQL 8.0 이상을 쓰면 유사한데 이전 버전의 DB 를 고려하면 item 자체가 josn 문서이기 때문에 json 으로 변환 하거나 json 처리를 해야 함 

Backup 정책 
- 계정 안의 DB 마다 설정할 수 있음 

Backup 본은 Geo redundant 로 설정하면 다른 Region 에도 생성됨


Query stat 에서 RU 보고 비용 계산 해야 함 