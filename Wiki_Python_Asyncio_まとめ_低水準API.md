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
+ await loop.create_accepted_socket()
+ await loop.create_datagram_endpoint() : udp
+ await loop.sendfile()
+ await loop.start_tls()
+ await loop.connect_read_pipe()
+ await loop.connect_write_pipe()

### ソケット
+ await loop.sock_recv() : tcp
+ await loop.sock_recv_into() : tcp
+ await loop.sock_recvfrom() : udp
+ await loop.sock_recvfrom_into() : udp
+ await loop.sock_sendall() : tcp
+ await loop.sock_sendto() : udp
+ await loop.sock_connect()
+ await loop.sock_accept()
+ await loop.sock_sendfile()

#### File Descriptorの監視・開始・停止・R/W
+ loop.add_reader()
+ loop.remove_reader()
+ loop.add_writer()
+ loop.remove_writer()

### Unixシグナル
+ loop.add_signal_handler()
+ loop.remove_signal_handler()

### サブプロセス
+ loop.subprocess_exec()
+ loop.subprocess_shell()

### エラー処理
+ loop.call_exception_handler()
+ loop.set_exception_handler()
+ loop.get_exception_handler()
+ loop.default_exception_handler()

### TCPトランスポート
+ transport.close()
+ transport.is_closing()
+ transport.get_extra_info()
+ transport.set_protocol()
+ transport.get_protocol()

### 読み込みトランスポート
+ transport.is_reading()
+ transport.pause_reading()
+ transport.resume_reading()

### 書き込みトランスポート
+ transport.write()
+ transport.writelines()
+ transport.can_write_eaf()
+ transport.write_eaf()
+ transport.about()
+ transport.get_write_buffer_size()
+ transport.get_write_buffer_limits()
+ transport.set_write_buffer_limits()

### UDPトランスポート
+ transport.sendto()
+ transport.abort()

### サブプロセス化されたトランスポート
+ transport.get_pid()
+ transport.get_pipe_transport()
+ transport.get_returncode()
+ transport.kill()
+ transport.send_signal()
+ transport.terminate()
+ transport.close()

### TCPプロトコル
+ callback connection_made()
+ callback connection_lost()
+ callback pause_writeing()
+ callback resume_writing()

### ストリーミングプロトコル(TCP, UnixPipe)
+ callback data_received()
+ callback eof_received()

#### バッファリングされたストリーミングプロトコル
+ callback get_buffer()
+ callback buffer_updated()
+ callback eof_received()

### UDPプロトコル
+ callback datagram_received()
+ callback error_received()

### サブプロセスプロトコル
+ callback pipe_data_received()
+ callback pipe_connection_lost()
+ callback process_exited()

### イベントループのポリシー
+ asyncio.get_event_loop_policy()
+ asyncio.set_event_loop_policy()
+ AbstractEventLoopPolicy

