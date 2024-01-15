https://lrl.kr/ocqH

# Basic 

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
- 계정 단위로 정책이 적용됨 
  Database 단위로 설정을 할 수 없음 
- 자동 백업으로는 세부 설정이 안되므로 specific 한 개발을 해야 함 
   Event 받아서 storage 에 저장하는 등 

Backup 본은 Geo redundant 로 설정하면 다른 Region 에도 생성됨


Query stat 에서 RU 보고 비용 계산 해야 함 (쿼리 계산기 )
https://cosmos.azure.com/capacitycalculator/

RU 는 컨테이너 별로 설정 가능 (RU / sec ) - container 생성시 manual 로 throughput 넣으면 됨 
혼합형 Dababase level 에서 설정 
- container 들은 Database 의 설정내에서 share 하여 동작


Azure는 AZ 개념이 나중에 들어가서 CosmosDB에 사용자가 설정할 수 있는 옵션은 현재 없음 


Throughput 은 사용 중 설정 변경 가능함 
Provisioned vs Serverless 
- provisioned 에서 autoscaling 적용 시의 비용은 차이가 있나 ?

Autoscale의 MinRu 는 MaxRU 의 10% 로 설정됨
- Min 은 user가 설정할 수 없는 값 

Serverless Max RU 보다 많은 호출이 발생하면 그 이상의 호출은 지연 처리 됨
- timeout/error 처리 정책 추후에 나옴 


# Azure Data Factory 

ETL 도구. 데이터 이동 


AWS S3 등도 소스로 하여 가져올 수 있음 
만들어 둔 connection 은 재사용 가능 

오류 발생에 대해서는 내부에 코드를 넣어서 rollback 시나리오를 넣을 수 있고
증분 포인트에 대한 로직을 넣는 등 

scource/target data size 에 대한 제한은 없음 
- 비용 https://learn.microsoft.com/ko-kr/azure/data-factory/plan-manage-costs

