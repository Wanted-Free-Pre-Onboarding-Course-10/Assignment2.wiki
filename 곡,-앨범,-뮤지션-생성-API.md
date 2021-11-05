
### 구현할 기능
곡, 앨범, 뮤지션 생성 API

### 이슈 사항
- **이슈 1. 어떻게 구현할것인가?**

 기존에 ORM(ODM)을 사용할지 RAW QUERY를 사용할지 고민을 하였다. 과제에서 요구된 데이터베이스인 neo4j가 익숙하지 않았기 때문에, Raw QUERY 기반인 cyper QUERY를 통해 데이터베이스에 접근하여 CUD를 구현하였습니다.
곡, 앨범, 뮤지션의 CUD의 경우, 전반적인 코드가 비슷하다고 판단했기 때문에 뮤지션부터 집중하여 만들고 나머지를 빠르게 만들어나가는 방식으로 구현하였습니다.
 

- **이슈 2. 코드 예시(뮤지션 Create 코드)**

```ts
// == create musician == //
  async createMusician(
    createMusicianDto: CreateMusicianDto
  ): Promise<ResponseMusicianDto> {
    const { name, age, gender } = createMusicianDto;

    // musician 객체 생성
    const musician: Musician = Musician.createMusician(name, age, gender);

    const result = await this.neo4jService.write(
      `
            CREATE (n: Musician) 
             SET n.name = $name,
                 n.age = $age,
                 n.gender = $gender,
                 n.createdAt = $createdAt,
                 n.updatedAt = null,
                 n.id = randomUUID()
             RETURN n
            `,
      {
        name: musician.name,
        age: musician.age,
        gender: musician.gender,
        createdAt: musician.createdAt.toString(),
      }
    );

    const createdMusician = result.records[0].get("n");

    // == createdMusician to dto == //
    const repsonseDto = ResponseMusicianDto.createResponseMusicianDto(
      createdMusician.properties
    );

    this.logger.debug(`created method: ${JSON.stringify(response)}`);

    return repsonseDto;
  }
```
