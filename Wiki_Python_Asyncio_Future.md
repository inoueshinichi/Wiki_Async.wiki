# Python Asyncio Futureオブジェクト
+ asyncio.Futureは, concurrent.futures.Futureを模倣して作られた

## 差異
+ concurrent.futures.Futureは, awaitできない
+ asyncio.Future.result()とasyncio.Future.exception()には, timeoutが存在しない
+ asyncio.Future.add_done_callback()によって登録されたコールバックは, 即座にスケジューリングされず, loop.call_soon()によりスケジュールされる.
+ asyncio.Futureは, concurrent.futures.wait()とconcurrent.futures.completed()との互換性はない
+ concurrent.futures.Future.cancel()には, msg引数がない

## 参考
+ https://docs.python.org/ja/3.12/library/asyncio-future.html
+

## Futureオブジェクト
+ 低水準のコールバックベースのコードと高水準のasync/awaitコードの間の橋渡しをするオブジェクト
+ 状態が決まる(result/exception)が決まるまで状態を保留して, Futureオブジェクトを返す関数を非同期にする

## asyncioのFutureオブジェクトに関する関数

### asyncio.isfuture(obj)
+ 下記のいずれかのオブジェクトであれば, Trueを返す
1. asyncio.Futureクラスのインスタンス
2. asyncio.Taskクラスのインスタンス
3. _asyncio_future_blocking属性を持ったFuture的オブジェクト

### asyncio.ensure_future(obj, *, loop=None)
+ objがasyncio.isfuture(obj)でTrueを返す場合, objそのものを返す
+ objがcoroutineの場合(asyncio.iscoroutine()), objをラップしたTaskオブジェクトを返す
+ ↑の場合, coroutineは, asyncio.ensure_future()によりスケジューリングされる
+ 上記以外, raise TypeError
+ objが, Awaitableオブジェクト(coroutine, task, future)の場合, Taskオブジェクトを返す (inspect.isawaitable())
+ Python3.10以降で非推奨

### Futureオブジェクトのメソッド
+ Any fut.result() ※Futureがキャンセルされている場合, raise CancelledError. ※resultが決まっていない状態でアクセスした場合, raise InvalidStateError.
+ void fut.set_result(result)
+ void fut.set_exception(exception)
+ bool fut.done()
+ bool fut.canceled()
+ int fut.add_done_callback(callback, *, loop=None) ※ callbackは, futureのみの引数, Futureオブジェクトの状態が確定したときに実行するコールバックを追加する
+ int fut.remove_done_callback(callback) ※ コールバックが複数追加されていない限り, 1が返る(int)
+ bool fut.cancel(msg=None) ※ Futureをキャンセルしてコールバックをスケジュールする. すでに完了orキャンセル状態の場合False.
+ exception fut.exception() ※ Futureがキャンセルされている場合, raise CancelledError. ※ 状態が定まっている場合, raise InvalidStateError
+ AbstractEventLoop fut.get_loop() ※ Futureオブジェクトが束縛されているイベントループを返す.

###