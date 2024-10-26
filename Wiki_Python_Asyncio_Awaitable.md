# Python Asyncio Awaitable
+ 

## 参考
+ 
+ 

## Awaitableオブジェクト
+ coroutine: 他のコルーチンがawait対象コルーチンが終了まで待機する
+ future: 非同期処理の結果を表現する低レベルawaitableオブジェクト
+ task: コルーチンを並行に実行するためのラッパーオブジェクト. evelt_loopにスケジューリングされる. (スケジューリングのされ方は様々)

### Futureのawait
+ Futureオブジェクトがawaitされるということは, Futureが他の場所で解決するまで, 呼び出し元のコルーチンが待機する
+ asyncioのFutureオブジェクトを使うと, async/await形式とコールバック形式を混在できる.
+ Futureオブジェクトを返す良い例は, future loop.run_in_executur(callback, executor)

