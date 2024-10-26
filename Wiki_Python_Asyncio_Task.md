# Python Asyncio Task
+ 
+ 

## 参考
+ 
+ 

## Task
+ coroutineをラップして, イベントループに実行をスケジューリングする. Taskオブジェクトを返す
+ task asyncio.create_task(coro, * name=None, context=None)

## TaskGroup


```
import asyncio

async def main():
  async with asyncio.TaskGroup() as tg:
    task1 = tg.create_task(some_coro(...))
    task2 = tg.create_task(another_coro(...))
  print(f"Both tasks have, completed now: {task1.result()}, {task2.result()}")
```


