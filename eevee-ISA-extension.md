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
### 動作

#### RV32F standard extensionから
| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| fadd.s  | `fadd.s    rd, rs1, rs2` | |
| fsub.s  | `fsub.s    rd, rs1, rs2` | |
| fmul.s  | `fmul.s    rd, rs1, rs2` | |
| fdiv.s  | `fdiv.s    rd, rs1, rs2` | |
| fsqrt.s | `fsqrt.s   rd, rs`       | |
| fsgnj.s | `fsgnj.s   rd, rs1, rs2` | fmvで使う(fmvを直接実装する方が良い？) |
| feq.s   | `feq.s     rd, frs1, frs2` | rs1, rs2は浮動小数レジスタでrdは整数レジスタ. fneqでもよい？ |
| fle.s   | `fle.s     rd, frs1, frs2` | 同上 |

#### eevee original extension

* 実装済み/実装予定

| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| finv.s | `finv.s     frd, frs` | frd <- 1.0 / frs |
| fneg.s | `fneg.s     frd, frs` | frd <- -1.0 * frs |

* 提案中

| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| fabs.s | `fabs.s     frd, frs` | レイトレで必要なのでほしい |
| fneq.s | `fneq.s     rd, frs1, frs2` | 整数レジスタでもbeqよりbneを使っているのでこっちの方が統一感があるかもしれない |