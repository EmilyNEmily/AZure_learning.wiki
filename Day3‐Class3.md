# indexing 

https://learn.microsoft.com/ko-kr/azure/cosmos-db/index-overview


Cardinality 에 따라 RU 소모가 다름 

Order by 사용하려는 값이 (구성과 동일하게) indexing 되어 있어야 함 
composite 은 set 가 맞아야 함 

Where 절에 포함된 필드면 indexing 없어도 order by 동작 함 


https://learn.microsoft.com/ko-kr/azure/cosmos-db/index-policy

Composite index 는 RDB 만큼의 자유도는 없으나 DDB 보다는 지원됨 

# cache

동일한 대략 읽기가 빈번한 경우

전용 gateway 하에서 캐시를 동작 시키도록 구성

https://learn.microsoft.com/ko-kr/azure/cosmos-db/how-to-configure-integrated-cache?tabs=dotnet

cache 는 scalability 지원 max 5개 compute 자원
- 지원 리전 ? 


https://learn.microsoft.com/ko-kr/azure/cosmos-db/dedicated-gateway



# Azure monitor 

*
Technical deepdive
Partition Key - Hash를 통한 distribution 

Partition key 저장공간+처리량 둘다 고려해야 함 

Fan out query는 피해야 함 - 여러 파티션에 영향을 미치는 쿼리 


* Brewer's cap theorem (2개는 만족 시킬 수 있어도 3개는 만족 시킬 수 없음 ) 
- Consistency
- Availability
- Partition Tolerance 


https://learn.microsoft.com/ko-kr/training/modules/monitor-responses-events-azure-cosmos-db-sql-api


보안

https://learn.microsoft.com/ko-kr/azure/cosmos-db/database-security?tabs=sql-api
https://learn.microsoft.com/ko-kr/training/modules/implement-security-azure-cosmos-db-sql-api/2-implement-network-level-access-control


vault 계정 키 관리 예제 


https://learn.microsoft.com/ko-kr/training/modules/implement-security-azure-cosmos-db-sql-api/7-exercise-store-account-keys-azure-key-vault
secret 생성이 안됨 

서비스 할당량
https://learn.microsoft.com/ko-kr/azure/cosmos-db/concepts-limits


# Devops 를 위한 practice 

https://learn.microsoft.com/ko-kr/azure/azure-resource-manager/management/overview

https://learn.microsoft.com/ko-kr/training/paths/manage-cosmos-db-sql-api-solution-using-devops-practices/