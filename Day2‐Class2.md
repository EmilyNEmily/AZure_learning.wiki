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





