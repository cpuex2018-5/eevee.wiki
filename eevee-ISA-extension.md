# eevee ISA extension

## I/O
### 動作
* `w    rs` : `rs`の内容の下位8bitをuartに送信する
* `r    rd` : uartから受信した8bitを`rd`に入れる

### 命令フォーマット

```
|32              15|14  12|11   7|6     0|
|000000000000000000|funct3|  reg | opcode|
|000000000000000000| 000  |  rs  |1111111| w (write)
|000000000000000000| 001  |  rd  |1111111| r (read)
```

## Floating Point