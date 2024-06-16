# PythonのAsyncioの低水準非同期API

## 参考
+ https://docs.python.org/ja/3/library/asyncio.html

## イベントループ
+ 非同期タスクやコールバックを実行する基盤
+ ネットワークI/Oを処理する機能を提供する
+ スレッドまたはサブプロセス上で起動させる.

### イベントループの取得
+ asyncio.get_running_loop() 利用推奨
+ asyncio.get_event_loop() 3.12より非推奨
+ asyncio.new_event_loop() 新規でイベントループオブジェクトを生成

## Awaitableオブジェクト
+ Future
+ Coroutine
+ Task

## 低水準の非同期API
1. ループの開始と停止
2. コールバックのスケジューリング
3. 遅延コールバックのスケジューリング
4. FutureとTaskの生成
5. ネットワーク接続の確率
6. ネットワークサーバの生成
7. ファイルの転送
8. TLSへのアップグレード
9. ファイル記述子の監視
10. ソケットオブジェクトとの直接やり取り
11. DNS
12. パイプとやり取りする
13. Unixシグナル
14. スレッドまたはプロセスプールでコードを実行する
15. エラーハンドリングAPI
16. デバッグモードの有効化
17. サブプロセスの有効化

## 1. ループの開始と停止
+ loop.run_until_complete(future)
+ loop.run_forever()
+ loop.stop() ※ 現在処理されている全てのコールバックを処理して終了する
+ loop.is_running()
+ loop.is_stop()
+ loop.close() ※ この時イベントループが実行中であってはいけない. 保留中のすべてのコールバックを破棄する. 

### coroutine loop.shutdown_asyncgens() 
```
現在オープンになっている全てのasynchronous generator(非同期ジェネレータ=stream)オブジェクトを
スケジュールして, loop.close()メソッドを呼び出して, 全てクローズする.
※ スケジュールされた全ての非同期ジェネレータ(stream)の終了のために使用する.
※ asyncio.run()メソッドを用いた場合, この関数を呼び出す必要はない.
```
+ loop.shutdown_asyncgens()の利用シーン
```
e.g.

try:
    loop.run_forever()
finally:
    loop.run_until_complete(loop.shutdown.asyncgens())
    loop.close()
```

### coroutine loop.shutdown_default_executor(timeout=None)
+ デフォルトエクセキューターのクロージャをスケジュールして, ThreadPoolExecutor上の全てのスレッドの終了を待機する.
+ 一度このメソッドを用いると, loop.run_in_executor()メソットを実行した場合, RuntimeErrorを吐く.
+ タイムアウトするとRuntimeWarningが発行され, デフォルトエクセキュータは, スレッドの待機終了を待たずに終了する.
+ asyncio.run()メソッドを使った場合, この関数を使う必要はない.

## コールバックのスケジューリング

### asyncio.Handle loop.call_soon(callback, *args, context=None)
+ コールバックは登録順に1回だけ呼ばれる(スレッドセーフではない)
+ asyncio.Handleは, コールバックをキャンセルするために使用する.

### asyncio.Handle loop.call_soon_threadsafe(callback, *args, context=None)
+ スレッドセーフ版.
+ 他のスレッド上からコールバックをスケジューリングするときに使用する.

```
e.g.
loop.call_soon(functools.partial(print, "Hello", flush=True))
loop.call_soon_threadsafe(functools.partial(print, "Hello", flush=True))
```

## 3. 遅延コールバックのスケジューリング
+ イベントループは, コールバック関数を未来のあるときに呼び出すようにスケジューリングする仕組み.

### asyncio.TimerHandle loop.call_later(delay, callback, *args, context=None)
+ asyncio.TimerHandleインスタンスでスケジュールしたコールバックをキャンセルできる.

### asyncio.TimerHandler loop.call_at(when, callback, *args, context=None)
+ 絶対時刻(loop.time()と同じ参照時刻)をwhenに設定する
+ TimerHandleインスタンスでコールバックをキャンセルできる

### float loop.time()
+ 現在時刻をfloatで返す.
+ イベントループ内の単調増加時刻.

## 4. FutureとTaskの生成
### asyncio.Future loop.create_future()
+ イベントループに接続したasyncio.Futureオブジェクトを生成する.
+ asyncioでFutureオブジェクトを生成するために推奨される方法.
+ そもそも, Futureを返すメソッドは使うべきでない. 
+ Futureオブジェクトは, asyncioモジュール内に閉じ込めておくべき.

### asyncio.Task loop.create_task(coro, * , name=None, context=None)
+ コルーチンをスケジューリングしてTaskを返す.(Taskとしてコルーチンがスケジュールされるのでは???)

### asyncio.Task loop.set_task_factory(factory: Callable[[loop, coro, context=None], asyncio.Future])
+ loop.create_task()メソッドでTaskインスタンスを生成するときのFactory関数を設定するバージョン

### ??? loop.get_task_factory()
+ タスクファクトリを返す.
+ デフォルトタスクファクトリの場合, Noneを返す.

## 5. ネットワーク接続の確立(クライアント)

### loop.create_connection
+ TCP/IPによるソケットを作成
+ family=AF_INET, AF_INET6, 
+ sock=SOCK_STREAM
+ このネットワーク接続は, バックグラウンドで接続の確立を試みる.
+ 成功した場合, (transport, protocol)のペアを返す.
+ 作成されたトランスポートは, 実装依存の双方向ストリーム
```
coroutine loop.create_connection(
    protocol_factory,
    host=None,
    port=None,
    *,
    ssl=None,
    family=0,
    proto=0,
    flags=0,
    sock=None,
    local_addr=None,
    server_hostname=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
    happy_eyeballs_delay=None,
    iterleave=None,
    all_errors=False,
)
```

#### 時系列での下層処理の概要は, 以下の通り
1. 接続を確立し, その接続に対するトランスポートが生成される
2. protocol_factoryが引数なしで呼び出され, ファクトリがプロトコルインスタンスを返すように要求
3. プロトコルインスタンスがconnection_mode()メソッドを呼び出すことにより, トランスポートと紐づけれられる.
4. 成功すると(transport, protocol)のペアが返る.

### loop.create_datagram_endpoint
+ データグラム接続(UDP)を生成する
+ family=AF_INET, AF_INET6, AF_UNIX,
+ socket=SOCKET_DGRAM
```
coroutine loop.create_datagram_endpoint(
    protocol_factory,
    local_addr=None,
    remote_addr=None,
    *,
    family=0,
    proto=0,
    flags=0,
    reuse_port=None,
    allow_broadcast=None,
    sock=None,
)
```

### loop.create_unix_connection
+ Unix接続を生成する
+ family=AF_UNIX
+ socket=SOCK_STREAM
+ Unixのみ使用可能
```
coroutine loop.create_unix_connection(
    protocol_family,
    path=None,
    *,
    ssl=None,
    sock=None,
    server_hostname=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
)
```

## 6. ネットワークサーバの生成

### loop.create_server
+ TPCサーバーを作成する
+ Severオブジェクトを返す 
```
coroutine loop.create_server(
    protocol_factory,
    host=None,
    port=None,
    *,
    family=socket.AF_UNSPEC,
    flags=socket.AI_PASSIVE,
    sock=None,
    backlog=100,
    ssl=None,
    reuse_address=None,
    reuse_port=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
    start_servering=True,
)
```

### loop.create_unix_server
+ Unixソケットサーバを作成
+ Serverオブジェクトを返す
+ family=AF_UNIX
```
coroutine loop.create_unix_server(
    protocol_factory,
    path=None,
    *,
    sock=None,
    backlokg=100,
    ssl=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
    start_servering=True,
)
```

### loop.connect_accepted_socket
+ すでに確立した接続をtransportとprotocolのペアでラップする
```
coroutine loop.connect_accepted_socket(
    protocol_famiry,
    socket,
    *,
    ssl=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
)
```

## 7. ファイル転送

### loop.sendfile
+ transportを通じて, fileを転送する. 転送した総バイト数を返す 
+ 高レベルAPIのos.sendfile()で代替可能
```
coroutine loop.sendfile(
    transport,
    file, # バイナリモード
    offset=0,
    count=None,
    *,
    fallback=True,
)
```

## 8. TLSへのアップグレード
+ TLS/エンコーダ/デコーダインスタンスを生成.
```
coroutine loop.start_tls(
    transport,
    protocol,
    sslcontext, # SSLContext
    *,
    server_side=False,
    server_hostname=None,
    ssl_handshake_timeout=None,
    ssl_shutdown_timeout=None,
)
```

## 9. ファイル記述子の監視

### loop.add_reader(fd, callback, *args)
+ ファイル記述子fdを監視して, fdが読み書き可能になると指定した引数で、callbackを実行する.

### loop.add_writer(fd, callback, *args)
+ 書き込み可能なfdだとTrueを返す. 

### loop.remove_reader(fd)
+ 読み込み可能なfdだとTrueを返す. 監視を停止する.

## 10. ソケットオブジェクトと直接やりとりする

### coroutine loop.sock_recv(sock, nbytes)
+ socket.recv()の非同期版
+ TCP

### coroutine loop.sock_recv_info(sock, buf)
+ socket.sock_recv_info()の非同期版

### coroutine loop.sock_recfrom(sock, bufsize)
+ socket.recvfrom()の非同期版
+ UDP

### coroutine loop.sock_sendall(socket, data)
+ socket.sendall()の非同期版
+ TCP

### coroutine loop.sendto(socket, data, addredss)
+ socket.sendto()の非同期版
+ UDP

### coroutine loop.sock_connect(sock, address)
+ socket.connect()の非同期版
+ TCP

### coroutine loop.sock_acccept(sock)
+ socket.accept()の非同期版
+ TCP

### coroutine loop.sock_sendfile(~)
+ 後で記入

## 11. DNS
+ 

### loop.getaddrinfo
+ socket.getaddrinfo()の非同期版
```
coroutine loop.getaddrinfo(
    host,
    port,
    *,
    family=0,
    type=0,
    proto=0,
    flags=0,
)
```

### loop.getnameinfo
+ socket.getnameinfo()の非同期版
```
coroutine loop.getnameinfo(
    socketaddr,
    flags=0,
)
```

## 12. パイプとやりとりする

### loop.connect_read_pipe
+ イベントループの読み込み側終端にパイプを作る
+ 読み込み用の(transport, protocol)のペアを返す
```
coroutine loop.connect_read_pipe(
    protocol_factory,
    pipe,
)
```

#### loop.connect_write_pipe
+ イベントループの書き込み側終端にパイプを作る
+ 書き込み用の(transport, protocol)
```
coroutine loop.connect_write_pipe(
    protocol_factory,
    pipe,
)
```

## 13. UNIXシグナル

### loop.add_signal_handler(signum, callback, *args)
+ signumに対するコールバックを登録する
+ signal.signal()とは異なる
+ 異なるsignumの場合, ValueErrorを出す
+ ハンドラ設定が異なる場合, RuntimeError
+ この関数はメインスレッドから呼び出す必要がある

### bool loop.remove_signal_handler(sig)
+ sigに対するハンドラを削除

## 14. スレッドまたはプロセスプールでコードを実行する

### awaitable loop.run_in_executor(executor, func, *args)
+ 指定したexecutorで関数funcが実行されるようにTaskにラップしてスケジューリングする
+ executorは, concurrent.futures.Executorのインスタンスである必要がある.
+ executorは, Noneの場合, デフォルトのexecutorが使われる.

```
e.g.

import asyncio
import concurrent.futures

# ブロッキングIO
def blocking_io():
    with open('/dev/urandom', 'rb') as f:
        return f.read(100)

# CPUバウンドな処理
def cpu_bound():
    return sum( i*i for i in range(10*7))


# 非同期の文脈
async def main():
    loop = asyncio.get_running_loop()
    
    # 1. OS管理の用意したOSスレッド上でイベントループを実行する
    result = await loop.run_in_executor(
        None,
        blocking_io,
    )
    print(f"OS's management thread pool: {result}")

    # 2. ユーザー管理のカスタムスレッドプール上でイベントループを実行する
    with concurrent.futures.ThreadPoolExecutor() as pool:
        result = await loop.run_in_executor(
            pool,
            blocking_io,
        )
        print(f"User's management thread pool: {result}")

    # 3. カスタムプロセスプール上でイベントループを実行する
    with concurrent.futures.ProcessPoolExecutor() as pool:
        result = await loop.run_in_executor(
            pool,
            cpu_bound,
        )
        print(f"User's management process pool: {result}")

if __name__ == "__main__":
    asyncio.run(main())    
```

### loop.set_default_executor(executor)
+ ThreadPoolExecutorのインスタンス出なければならない (> 3.11)

## 15. エラーハンドリングAPI
+ イベントループ内での例外の扱い方

### loop.set_exception_handler(handler)
+ ハンドラをイベントループの新しい例外ハンドラに設定する
+ ハンドラ(コールバック)の関数シグネチャは, Awaitable? (loop, context)であることが必須.

### loop.get_exception_handler(context)

### loop.call_exception_handler(context)

## 16. デバッグモードの有効化
+ asyncioの文脈でデバッグ処理を出力する

### loop.get_debug()
+ デバッグモードの現在の状態を取得

### loop.set_debug(enabled: bool)
+ デバッグモードを設定

### loop.show_callback_duration(time)
