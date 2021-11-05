# 구현할 기능
- 뮤지션 - 곡 연결 및 연결 해제 api 생성
- 곡 - 앨범 연결 및 연결 해제 api 생성

# 이슈 사항
### - 이슈1. 두 노드간의 연과 연결 해제는 어떻게 구현할 것인가?

cypher 쿼리를 이용한다.

<a href="https://github.com/Wanted-Free-Pre-Onboarding-Course-10/Assignment2/wiki/cypher-query-%EC%A0%95%EB%A6%AC">cypher query 정리 wiki</a>

### - 이슈2. 선택한 두 노드의 연결 및 연결 해제의 예외처리는 어떻게 구현할 것인가?

두 노드가 연결이 되어 있으면 다시 연결 할수 없어야 한다.
두 두 노드간 연결관계가 있는지 확인한다. (cypher query 이용)
```typescript
  // == 관계 있는 지 확인하는 메서드 == //
  async isFollowing(
    connectionDto: ConnectionDto,
    endLabel: string,
    relationName: string
  ): Promise<boolean> {
    return await this.neo4jService
      .read(
        `
            MATCH (target:${endLabel} {id: $end})<-[:${relationName}]-(current:Song {id: $start})
            RETURN count(*) AS count
        `,
        {
          start: connectionDto.start,
          end: connectionDto.end,
        }
      )
      .then((res) => {
        console.log(res.records[0].get("count"));
        return res.records[0].get("count") > 0;
      });
  }

```
 연결 해제도 마찬가지로 확인해준다.