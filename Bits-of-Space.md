## Bits of Space
### 問題文
 ```
Bits of Space
Here is a code to one of our relays, can you reach the others?

nc sunshinectf.games 25401
```
### 添付ファイル
`voyager.bin` `relay.py`

### 解き方
1. relay.pyを見ると、AES暗号をCBC (Cipher Block Chaining) モードで利用していることがわかり、CBCビットフリッピングの脆弱性があることがわかる。

2. エクスプロイトコード`solve.py`を作成する。Geminiありがとう。
```py
import socket
import struct

# 元のパケットで使われていると推測されるデバイスID
original_device_id = 0x13371337
# フラグを取得するためのターゲットデバイスID
target_device_id = 0xdeadbabe

# voyager.binファイルをバイナリモードで読み込む
try:
    with open('voyager.bin', 'rb') as f:
        original_packet = f.read()
except FileNotFoundError:
    print("エラー: 'voyager.bin' ファイルが見つかりません。")
    print("このスクリプトと同じディレクトリに配置してください。")
    exit()

# パケットをIVと暗号化された本体に分割 (AESのブロックサイズは16バイト)
iv_orig = original_packet[:16]
body = original_packet[16:]

# device_idを書き換えるためのXORマスクを作成
xor_mask = struct.pack('<I', target_device_id ^ original_device_id) + b'\x00' * 12

# 元のIVとマスクでXORを取り、新しいIVを作成
iv_new = bytes([a ^ b for a, b in zip(iv_orig, xor_mask)])

# 新しいIVと元の暗号化された本体を結合して、新しいパケットを作成
new_packet = iv_new + body

# サーバー情報
HOST = "sunshinectf.games"
PORT = 25401

print(f"{HOST}:{PORT} に接続しています...")

try:
    # サーバーに接続
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.connect((HOST, PORT))
        
        # バナーメッセージを受信して表示
        # サーバーは2行のウェルカムメッセージを送ってくる
        print(s.recv(1024).decode(errors='ignore').strip())

        # 細工したパケットを送信
        print("細工したパケットを送信します...")
        s.sendall(new_packet)

        # サーバーからの応答をすべて受信して表示
        print("\nサーバーからの応答:")
        # サーバーが接続を閉じるまでデータを受信し続ける
        full_response = b""
        while True:
            chunk = s.recv(4096)
            if not chunk:
                break
            full_response += chunk
        
        print(full_response.decode(errors='ignore'))


except socket.error as e:
    print(f"ソケットエラーが発生しました: {e}")
except Exception as e:
    print(f"予期せぬエラーが発生しました: {e}")

```
3. 実行してflagを入手する
```
% python solve.py 

sunshinectf.games:25401 に接続しています...
== Space Relay ==
Send your subscription packet:
細工したパケットを送信します...

サーバーからの応答:
You have reached the restricted relay... here you go.
sun{m4yb3_4_ch3ck5um_w0uld_b3_m0r3_53cur3}
See you next time space cowboy.
```
### 参考

[CBC Bit-Flipping Attack #CTF - Qiita](https://qiita.com/no0m/items/36ecdcbeb392b26399e4)