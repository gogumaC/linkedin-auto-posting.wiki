## Import
```python
from fastapi import FastAPI

app=FastAPI()
```

## How to activate server

```
uvicorn main:app --reload
```

- main : 파일이름
- app : 파일 내부에 FastAPI() 오브젝트
- --reload : 코드 변경 후 서버 재시작 **(개발시만 사용)**

- [http://127.0.0.1:8000/](http://127.0.0.1:8000/)에서 확인가능


## Docs

- [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) (Swagger)

- [http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc) (ReDoc)


## Concept

- 스키마 : 대충 규칙느낌
- API 스키마 : api 어떻게 정의할지 [openAPI](https://github.com/OAI/OpenAPI-Specification) 
- 데이터 스키마 : 대충 데이터 어떻게 전달할지 (Json)

- [opendapi.json - openAPI의 Json스키마](http://127.0.0.1:8000/openapi.json.)

- method(동작) : POST / GET / PUT / DELETE / ...

---

## How to Start

### 1. import (상단 확인)

### 2. 메서드 정의 및 반환

```python

@app.get("/") #@FastAPI오브젝트.메서드("경로") , @는 데코레이터
async def root(): #위에 정의한 경로로 요청시 동작할 함수(응답 기다려야 되면 일반함수 사용)
     return {"message" : "Hello World"} #json형태로 결과 반환

```

---

## 경로 매개변수

```python
@app.get("/items/{item_id}")
async def read_item(item_id): ...

@app.get("/items/{item_id}")
async def read_item(item_id:Int): ... #타입이 있는 매개변수 -> 타입 선언시 자동으로 요청 파싱, 검증해서 다른 자료형이라면 오류발생

#path method는 순차적으로 넘어가므로 /users/{id} /users/me를 같이 선언해야하면 users/me를 먼저 선언해야함!

@app.get("/users/me")
async def read_user_me(): ...

@app.get("/users/{id}")
async def read_user(id:str): ...


```

- enum 사용가능, enum으로 경로 매개변수 만들 수 있음
- 경로 매개변수도 가능 `/files/{file_path:path}`

## 쿼리 매개변수

### 쿼리
- ? 후에 나오는거
- &로 구분
- 키-값 형태
- optional
- defalut가능
- 특정 순서로 선언할 필요없고 쿼리는 이름으로 감지함

```python
#쿼리q - 선택적인 매개변수(default=None), 기본값 선언 안하면 필수로 지정됨
...
async def read_item(item_id:str, q: Union[str,None]=None): 

#Union : 안써도 되기는한데 디버깅하는데 도움됨

#쿼리 매개변수 형변환 - short:bool로 만약 1이나 대충 비스무리한거 들어와도 true로 변환 해줌
...
async def read_item(item_id: str, q: Union[str, None] = None, short: bool = False):


```

## BODY

> 참고 | [https://fastapi.tiangolo.com/ko/tutorial/body-multiple-params/](https://fastapi.tiangolo.com/ko/tutorial/body-multiple-params/)

- path,query,request body를 마음대로 섞을수 있음
- default설정가능(None)

```python

class Item(BaseModel):
    name:str
    desc:str | None=None

@app.put("/items/{item_id}")
async def update_item(
    item_id: ...,
    q:str | None = None,
    item:Item | None= NOne,
)








