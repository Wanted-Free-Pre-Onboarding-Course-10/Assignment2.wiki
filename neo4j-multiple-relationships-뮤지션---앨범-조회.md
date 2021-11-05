## multiple relationships
neo4j에서 multiple relationships가 의미하는 바는 크게 두가지인데 1번째는 `한 노드에서 다른 노드에 여러 관계`가 형성되는 경우를 말한다. 


![Screen Shot 2021-11-05 at 11 34 42 AM](https://user-images.githubusercontent.com/78840341/140448810-7a86483e-3924-4c78-ac4a-d91453491468.png)

위와 같이 2노드사이에 관계가 여러개 형성되는 경우를 말한다. 


2번째로는 총 `3개(+a)의 노드가 관계-관계`로 연결된 경우를 말한다. 

![Screen Shot 2021-11-05 at 11 34 48 AM](https://user-images.githubusercontent.com/78840341/140448817-207472f9-6b0e-4342-b4c5-359f11177b1f.png)

## 요구사항 

요구사항에서 `뮤지션`과 `앨범`에 직접적인 관계를 설정하지 않더라도 조회가 가능하도록 요청했다. 

즉 2번쨰 경우를 말하는 것이다.

### node1-node2 relation

우선은 첫번째 관계된 자료를 조회하는 것부터 시작했다. 
<img width="885" alt="Screen Shot 2021-11-05 at 11 37 44 AM" src="https://user-images.githubusercontent.com/78840341/140449134-6cea52ca-1cff-46d2-bfc7-c1ea25187967.png">

`MATCH (a:Album {name:"WE'VE DONE SOMETHING WONDERFUL"}) - [:HAS] -> (b:Song) RETURN a,b`를 통해 특정 앨범 안에 속한 노래의 정보를 가져온다.

### node1-node2-node3 relations

- 앨범- [곡] - 뮤지션
<img width="885" alt="Screen Shot 2021-11-05 at 11 42 53 AM" src="https://user-images.githubusercontent.com/78840341/140449552-06d218d8-f570-474b-90c2-796605a56326.png">

`MATCH (a:Album {name:"WE'VE DONE SOMETHING WONDERFUL"}) - [:HAS] -> (b:Song) - [:BE_CREATED] -> (c:Musician) RETURN a,b,c` 

이 cyper 쿼리는 기존 2개의 노드 관계에서 3개의 노드의 관계로 확장한다. 

이렇게 3개의 요소를 `관계-관계`를 거쳐서 조회를 하면 추가로 관계설정 없이도 `앨범`에 참여한 `뮤지션`들의 정보를 조회할 수 있다.

-------------
- 뮤지션 - [곡] - 앨범

<img width="885" alt="Screen Shot 2021-11-05 at 11 49 39 AM" src="https://user-images.githubusercontent.com/78840341/140450201-9d6f7dc0-5f3e-44e9-8565-2433c5a44a99.png">

` MATCH (a:Musician {name:"에픽하이"}) - [:SING] -> (b:Song) - [:BELONG] -> (c:Album) RETURN a,b,c`
반대의 경우 (`뮤지션`이 만든 `앨범`정보 조회)에는 쿼리의 시작지점과 끝나는 지점을 바꿔주기만 하면 된다.  