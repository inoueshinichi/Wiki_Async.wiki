# Python Asyncio Futureオブジェクト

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
+ Python3.10以降で非推奨

### Futureオブジェクトのメソッド
+ fut.result() ※Futureがキャンセルされている場合, raise CancelledError. ※resultが決まっていない状態でアクセスした場合, raise InvalidStateError.
+ fut.set_result(result)
+ fut.set_exception(exception)
+ fut.done() : bool
+ fut.canceled() : bool
+ fut.add_done_callback(callback, *, loop=None) ※ callbackは, futureのみの引数, Futureオブジェクトの状態が確定したときに実行するコールバックを追加する
+ fut.remove_done_callback(callback) ※ コールバックが複数追加されていない限り, 1が返る(int)
+ fut.cancel(msg=None) : bool ※ Futureをキャンセルしてコールバックをスケジュールする. すでに完了orキャンセル状態の場合False.
+ fut.exception() : Exception ※ Futureがキャンセルされている場合, raise CancelledError. ※ 状態が定まっている場合, raise InvalidStateError
+ fut.get_loop() : AbstractEventLoop? ※ Futureオブジェクトが束縛されているイベントループを返す.

