# Python Asyncioの低水準API

## 参考
+ https://docs.python.org/ja/3/library/asyncio-llapi-index.html
+ 

### イベントループの取得
+ asyncio.get_event_loop()
+ asyncio.get_running_loop()
+ asyncio.set_event_loop()
+ asyncio.new_event_loop()

### イベントループメソッド
+ loop.run_until_complete()
+ loop.run_forever()
+ loop.stop()
+ loop.close()
+ loop.is_running()
+ loop.is_closed()
+ await loop.shutdown_asyncgens()

#### デバッグ
+ loop.set_debug()
+ loop.get_debug() : logging.basicConfig(level=logging.Debug)

### コールバックのスケジューリング
+ loop.call_soon()
+ loop.call_soon_threadsafe()
+ loop.call_later()
+ loop.call_at()
+ loop.slow_callback_duration(ms=100)

### スレッドプール/プロセスプール
+ await loop.run_in_executor()
+ loop.set_default_executor()

### TaskとFuture
+ loop.create_future()
+ loop.create_task()
+ loop.set_task_factory()
+ loop.get_task_tactory()

### DNS
+ await loop.getaddrinfo()
+ await loop.getnameinfo()

### ネットワークとプロセス間通信(IPC)
+ await loop.create_connection() : tcp
+ await loop.create_server() : tcp
+ await loop.create_unix_connection() : unix


