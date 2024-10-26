# Python Asyncio Coroutine
+ 実行制御をカーネル側からの命令ではなくアプリ側から自発的に手放す関数
+ 協調プリエンプティブ
+ プリエンプティブ = 中断, 停止

## 参考
+ 
+ 

## Coroutine
+ 実行制御をカーネル側からの命令ではなくアプリ側から自発的に手放す関数


## コルーチンを使った処理
+ e.g.1 : 同期的コルーチン
```
import asyncio
import time

async def say_after(delay, what):
  await asyncio.sleep(delay)
  print(what)

async def main():
  print(f"Started at {time.strftime('%X')}")
  await say_after(1, "Hello")
  await say_after(2, "World")
  print(f"Finished at {time.strftime('%X')}")

asyncio.run(main())

<output>
Started at 17::13:52
Hello : 1 sec
World : 2 sec
Finished at 17:13:55 (+3)
```

+ e.g.2 : コルーチンをタスクとして並行処理させる
```
import asyncio
import time

async def say_after(delay, what):
  await asyncio.sleep(delay)
  print(what)

async def main():
  task1 = asyncio.create_task(say_after(1, 'Hello'))
  task2 = asyncio.create_task(say_after(2, 'World'))

  print(f"Started at {time.strftime('%X')}")
  await task1
  await task2
  print(f"Finished at {time.strftime('%X')}")

asyncio.run(main())

<output>
Started at 17::13:52
Hello : 1sec/1sec だけWorldと並行処理
World : 1sec/2sec だけHelloと並行処理
Finished at 17:13:55 (+2)
```

+ e.g.3 : TaskGroupを使ったコルーチンの並列化処理
```
import asyncio
import time

async def say_after(delay, what):
  await asyncio.sleep(delay)
  print(what)

async def main():
  async with asyncio.TaskGroup as tg:
    task1 = tg.create_task(say_after(1, 'Hello'))
    task2 = tg.create_task(say_after(2, 'World'))
    print(f"Started at {time.strftime('%X')}")

  print(f"Finished at {time.strftime('%X')}")

<output>
Started at 17::13:52
Hello : 1sec/1sec だけWorldと並行処理
World : 1sec/2sec だけHelloと並行処理
Finished at 17:13:55 (+2)
```

