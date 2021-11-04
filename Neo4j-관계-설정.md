# neo4j 관계 설정 

각 api를 만들기 전에 노드와 관계에 대해서 정의를 해야 할 필요성을 느낌 

## 과제 데이터 

음악 스트리밍 서비스에는 3가지 요소 `뮤지션` `곡` `앨범` 이 존재합니다.
이 페이지들에 대한 DB를 구성할 때 `곡` - `뮤지션` 연결과  `곡` - `앨범` 연결은 내부 운영팀에서 직접 연결 가능하지만, 
`뮤지션` - `앨범` 정보까지 태깅하기엔 내부 운영 리소스가 부족한 상황으로 가정해보겠습니다. 

이 때, `뮤지션` - `곡` 이 연결되어있고  `곡` - `앨범` 이 연결되어있다면  `뮤지션` - `[곡*]` - `앨범` 연결되어있다고 판단할 수 있는데요. 
이 특성을 이용해서 `뮤지션` 의 `앨범` 을 보여주는 Read API, 특정 `앨범` 의 뮤지션 목록을 보여주는 Read API를 만들어주세요.


## 요구사항

- `뮤지션` - `곡` 연결/연결해제 API
- `곡` - `앨범` 연결/연결해제 API
- `뮤지션` - `앨범` 연결/연결해제 API 는 필요하지 않습니다. (구현 X)
    - `뮤지션` - `곡` 연결과 `곡` - `앨범` 연결이 되어있으면
    GraphDB (neo4j) 에서 `뮤지션` - [*] - `앨범` 연결 여부를 뽑을 수 있습니다. **이 특성을 Read API에서 활용**해주세요.



## 요구사항에 따른 관계 설정 

요구사항에 `뮤지션`-`곡`의 관계와 `곡`과`앨범`은 `연결(관계설정)`이 필요한 상황이다. 그래서 각 노드간의 관계를 어떻게 설정할지 고민을 하던 중 공식문서에 Naming Convention이 있지 않을까 검색을 하였다.

[Naming rules and recommendations](https://neo4j.com/docs/cypher-manual/current/syntax/naming/)

### Node
![Screen Shot 2021-11-05 at 2 12 10 AM](https://user-images.githubusercontent.com/78840341/140387617-63f28fef-47d2-4d4a-b1c4-3ff8e9653635.png)

- Camel-case 사용하기
- 첫단어만 uppercase 사용하기 



### Relations
![Screen Shot 2021-11-05 at 2 12 05 AM](https://user-images.githubusercontent.com/78840341/140387614-9a5ad7dd-aedb-45e6-acd1-ab6c8a3cfe68.png)

- Snake-Case 사용하기
- 모든 단어 uppercase 사용하기
 

### 결과 


![Screen Shot 2021-11-05 at 2 02 00 AM](https://user-images.githubusercontent.com/78840341/140387601-4e07be8f-8396-4aea-8c83-7828d668e73e.png)

- Node : `Musician` , `Song`, `Album`
- Relations : 

`Musician` **SING** `Song`

`Song` **BELONG** `Album` 

`Song`, **BE_CREATED** `Musician` 

  `Album` **HAS** `Song`


다른 의견 있으면 댓글 부탁드립니다.




