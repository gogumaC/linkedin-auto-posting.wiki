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