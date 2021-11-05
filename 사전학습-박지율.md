## 목표
- Nest JS

## Nest JS 

### Nest JS란?
효율적이고 확장 가능한 Node.js 서버 측 애플리케이션을 구축하기 위한 프레임 워크 (TypeScript)
내부적으로 HTTP 서버 프레임 워크를 사용함

### 설정하기

```
npm i -g @nestjs/cli  
nest new mapia   //프로젝트 생성
nest g module boards //보드 모듈 생성
nest g controller boards --no-spec //보드 컨트롤러 생성
nest g service boards --no-spec //보드 서비스 생성
```

### Controller 에서 Service 객체 접근하기
1번째 방법
```ts
import { Controller } from '@nestjs/common';
import { BoardsService } from './boards.service';

@Controller('boards')
export class BoardsController {
    boardsService: BoardsService;

    constructor(boardsService: BoardsService) {
        this.boardsService = boardsService;
    }
}

```
2번째 방법
```ts
import { Controller } from '@nestjs/common';
import { BoardsService } from './boards.service';

@Controller('boards')
export class BoardsController {

    constructor(private boardsService: BoardsService) { }
}

```

### Service 
- Service,Repository, Factory, Helper 등등은 Provider로 취급됨
  - 프로바이더의 주요 아이디어는 종속성으로 주입이 가능함.
- @Injectable 데코레이터로 감싸져서 모듈에 제공되며, 이 서비스 인스턴스는 애플리케이션 전체에서 사용 될 수 있다.

 ```ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class BoardsService {
    private boards = [];

    getAllBoards(){
        return this.boards;
    }
}

```

### Model
- 모델을 정의할 때는 Class를 사용하거나 Interface를 이용합니다.
  - Interface는 변수의 타입만 체크, Class는 변수의 타입도 체크하고 인스턴스 또한 생성가능

```ts
export interface Board {
    id: string;
    title: string;
    description: string;
    status: BoardStatus
}

export enum BoardStatus {
    PUBLIC = '"PUBLIC"',
    PRIVATE = "PRIVATE"
}
```

### DTO
- 계층간 데이터 교환을 위한 객체
- 데이터 유효성을 체크하는데 효율적
- 클래스, 인터페이스를 사용 클래스는 런타임에서 작동하기 때문에 파이프 같은 기능을 이용할 때 더 유용

- controller
    이전
    ```ts
    @Post('/')
    createBoard(
        @Body('title') title: string,
        @Body('description') description: string): Board {
        return this.boardsService.creatBoard(title, description);
    }
   ```
   변경
   ```
  
    @Post('/')
    createBoard(
        @Body() createBoardDto: CreateBoardDto): Board {
        return this.boardsService.creatBoard(createBoardDto.title, createBoardDto.description);
    }
   ```


