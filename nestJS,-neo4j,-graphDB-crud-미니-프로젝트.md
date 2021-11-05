# 목표

- [x] neo4j graphDB를 nestJS에서 사용할 수 있어야 한다.
   - aura 에서 neo4j 프리티어 무료 사용
   - neo4j module과 service 작성
   - 해당 디비에 접근하는 모듈은 neo4j모듈 임포트 해야한다.
   - 해당 neo4j 디비에 접근하는 서비스에서 neo4j service 를 주입하여 사용
- [x] graphDB를 이용한 CUD가 가능 해야 한다.
   - 기본적으로 graphDB인 neo4j는 cypher라는 쿼리 언어를 사용 - 이 언어를 적용해야 neo4jDB에 데이터에 접근

```typescript
// create
        const result = await this.neo4jService.write(
            `CREATE (n: Musician) 
             SET n += $properties, n.id = randomUUID()
             RETURN n
            `
            , {
                properties: {
                    name, age
                }
            })
```

```typescript
//read
        const result = await this.neo4jService.read(
            `MATCH (n : Musician) 
             RETURN n
            `, 
            {}
        )
```

```typescript
//update
        const result = await this.neo4jService.write(
            `MATCH (n {name : $name})
             SET n.age = $age
             RETURN n
            `
            , {
                name : musicianDto.name,
                age: musicianDto.age
            }
        );
```

```typescript
//delete
        const result = 
        await this.neo4jService.write(
            `MATCH (n {name : $name})
             DELETE n
             RETURN n
            `,
            {
                name : name
            }
        );
```
   - LABEL은 타입이라 생각함 (관계형 데이터베이스의 테이블과 유사)
   - cypher의 MATCH = SQL의 where절이라 생각함
   - cypher의 RETURN = SQL의 SELECT절이라 생각함
   - cypher의 SET = SQL의 INSERT, UPDATE쿼리라 생각함
   - cypher의 DELETE = SQL의 DELETE라 생각함

- [x] graphQL을 통한 Read가 가능 해야 한다.
   - controller말고 resolver라는 것으로 그래프 큐엘 사용가능, Read는 했음

- [ ] A - B, B - C 관계가 있을 때, A - C를 Read할 수 있어야 한다.