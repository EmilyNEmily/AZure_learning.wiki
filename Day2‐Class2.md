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