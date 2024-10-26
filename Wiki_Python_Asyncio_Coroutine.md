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
+ e.g.1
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

