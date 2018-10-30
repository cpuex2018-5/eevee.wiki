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
| flw     | `flw       frd, offset(rs)` | |
| fsw     | `fsw       frs, offset(rd)` | |
| fadd.s  | `fadd.s    frd, frs1, frs2` | |
| fsub.s  | `fsub.s    frd, frs1, frs2` | |
| fmul.s  | `fmul.s    frd, frs1, frs2` | |
| fdiv.s  | `fdiv.s    frd, frs1, frs2` | |
| fsqrt.s | `fsqrt.s   frd, frs`       | |
| fsgnj.s | `fsgnj.s   frd, frs1, frs2` | frd <- frs1の符号以外 + frs2の符号 (主にfmv.sで使いそう) |
| feq.s   | `feq.s     rd, frs1, frs2` | frs1, frs2は浮動小数レジスタでrdは整数レジスタ |
| fle.s   | `fle.s     rd, frs1, frs2` | 同上 |

#### eevee original extension

* 実装済み/実装予定

| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| finv.s | `finv.s     frd, frs` | 逆数 |
| fneg.s | `fneg.s     frd, frs` | 符号反転 |

* その他(コンパイラ的にあったらうれしいもの)

| mnemo   | 命令形式 | 補足など |
|:-------|:--------|:--------|
| fabs.s | `fabs.s     frd, frs` | レイトレで必要なのでほしい |