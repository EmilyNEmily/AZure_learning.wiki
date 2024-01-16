# Indexing

container 는 Index policy 를 가지고 있다 
- json 을 업데이트 하여 변경 가능 {포함 경로 / 배제 경로} 
    - 포함/배제 중 하나에는 /* 를 넣는 것을 권고 
    - specific 한 것이 우선순위 
- bulk 처리 시에는 consistent 옵션을 끄는 게 유리 
     - bulk 후에 옵션을 켜면 다시 잡힘 
container 안의 모든 item을 포함한다 
모든 변경 오퍼레이션은 index를 업데이트 한다 

인덱스가 안잡혀서 full scan 되는 걸 RDS 처럼 알 수 있는가? 
- 없음 / slow query 도 다 수행 하는 게 기본 기조 

Composite indexing 

- order 안 넣으면 ascending 


Change feed 를 활용하면 무중단 migration 같은 효과를 줄 수 있음
- 변경 정보 + 값도 포함 가능 



# Cognitive search --> AI search 

- 인지적 search 


# non relational 

ComosDB 문서 최대 크기는 2MB
일대다 - 데이터가 커지는 경우는 데이터가 포함되면 안되고 참조되어야 함 
다대다 

# partioning

Account 
  - Database 
     - Container
          - Physical partition ( VM 제한 에 해당 400~10000 RU / 10GB ) 
                - Logical Partition ( 사용자가 넣는 partition key )


데이터가 작을 때는 단일 partition 에만 데이터가 들어감 
size limit 혹은 RU limit 에 걸리면 partitioning 됨 
- 문제 되면 partition key 재정의 / repartitioning 을 해야 함 

partition key는 중복성이 낮은 값 ( cardinality 가 높은 것 =unique일 가능성이 높은 것)을 잡는 게 추천 ( ex. userid 등 )
 
읽기 vs 쓰기 
- query 가 단일 파티션에서 읽을 수 있어야 효율적 
- 읽기가 빈번한 경우 key 설정에 주의 

값의 범위가 작은 경우 
- 하나의 파티션에 넣고 싶은 경우에는 fake 용 value 를 하나 할당 함 


# replication strategy


geo 설정 되어 있는 상태에서 write region 이 failover 발생 시 다른 region 으로 전환 됨 
- read 복제는 되어 있음

# Consistency 

Comsoms 는 5 단계의 일관성 모델을 지원 함 
- Strong : 완전 동기화 ( 쓰자마자 바로 읽을 수 있음 - 모든 리전에서) 
- Bounded staleness : 동 리전에서는 쓰고 읽기 바로 됨 - 그 외의 리전들은 latency 는 있지만 동일하게 읽을 수 있음
- session : 한 세션 안에서는 쓰고 나서 바로 읽을 수 있음 / 보장 
          - session 이란 : 동 리전 , paired 된 리전(US west/east 등 ) 까지는 동일 세션 , 떨어진 리전에서는 latency 는 알 수 없음 (보장X)
- consistent prefix : 전체 리전에 대해서 순서는 보장 되나 latency 는 알 수 없음 
- eventual : 최종적으로는 ( 변경 순서도 상관 없음 ) 

한 region 안의 여러 replica 는 4개 까지 지원 되는데 이건 ? 
- session 으로 하면 strong 과 동일한 효과 

구독에 따라 5000 마일 이상 떨어진 리전의 strong 을 지원하지 않을 수도 있음 


DDB 는 Strong / eventually : 기본은 eventual 로 쓰고 있음 

bnrsclo.udtest@gmail.com
