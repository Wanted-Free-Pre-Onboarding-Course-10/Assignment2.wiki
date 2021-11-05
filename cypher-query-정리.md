# 노드 생성 쿼리
```sql
create (n : Song) set n.name = '사랑은 추억을닮아' return n
```

- 라벨은 Song인 이름은 '사랑은 추억을닮아'인 노드를 생성 (관계는 없는 상태)

# 노드만 삭제하는 쿼리 (관계가 존재하면 삭제 못함)
```sql
match (n: Song {name : 'peaches'})
delete n
return n
```
- Song 라벨의 이름은 peaches인 노드 삭제 (!!관계가 없어야합니다.)

- 라벨은 Song인 이름은 

# 노드의 프로퍼티 업데이트 쿼리
```sql
CREATE (n: Musician) 
SET n.name = $name,
    n.age = $age,
    n.gender = $gender,
    n.createdAt = $createdAt,
    n.updatedAt = null,
    n.id = randomUUID()
RETURN n
```

# 노드간 관계(이름 사용자 정의) 연결 쿼리
```sql
match (a: Musician), (b: Song)
   where a.id = 'asdfasdfasdf' AND b.id = 'asdfasdfasdf'
   create (a)-[r:SING]->(b)
   return type(r)
```

- Musician (name : 염재선) -> Song (name : peaches) 단방향 관계의 이름 : SING

# 노드간 관계 해제 쿼리
```sql
match (n :Musician{id: 'asdfasdfasdf'})-[r:SING]->()
delete r
```

- Musician (name : 염재선) 에서 출발하는 관계 삭제, 관계의 이름 : SING
> 출발하는 노드를 지정해서 해당 노드에서의 시작하는 관계를 삭제하는 쿼리
