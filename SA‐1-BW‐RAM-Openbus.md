**この記事は独自調査による結果を基に執筆されています。未調査のケースや誤りが多分に含まれることに十分注意してください。**  


## 概要  

SA-1には「BW-RAM Openbus」とも呼ぶべきラッチレジスタが存在します。  
※私が独自に呼んでいる仮の命名です。  

未割当領域を読み込んだ際にラッチされている値が返ってきます。  

主にSA-1 CPU側から読み・書きされますが、特定条件ではSNES CPUからも読み・書き可能です。  

### 例  

```asm
; SA-1 CPU

LDA.b #$AA
STA   $400000 ; BW-RAM Openbus <= $AA
LDX   $000800 ; (read unmapped region) X <= $AA

LDA.b #$BB
STA   $400000 ; BW-RAM Openbus <= $BB
LDX   $002000 ; (read unmapped region) X <= $BB
```

SA-1 メモリマップ上では未割当の領域 `$000800, $002000` を読み込むと、
直前にBW-RAM領域へ書き込んだ値 `$AA, $BB` がXレジスタに格納されます。  


## 領域  

### Write (ラッチ更新)  

| CPU  | Write address    | Note                            |
|:----:|------------------|---------------------------------|
| SNES | $00-3F:6000-7FFF |                                 |
| SNES | $40-4F:0000-FFFF |                                 |
| SA-1 | $00-3F:6000-7FFF |                                 |
| SA-1 | $40-5F:0000-FFFF |                                 |
| SA-1 | $60-7F:0000-FFFF | 書き込んだ値 AND `$0F`          |

上記の表のとおり、BW-RAMの領域へ書き込むと更新されます。  
Bitmap領域では「書き込んだ値 AND `$0F`」されていることから、BW-RAMのアクセス用と推測されます。  

### Read  

| CPU  | Write address    | Note                            |
|:----:|------------------|---------------------------------|
| SNES | $00-3F:6000-7FFF | BW-RAMなしボードのみ            |
| SNES | $40-4F:0000-FFFF | BW-RAMなしボードのみ            |
| SNES | $80-BF:6000-7FFF | BW-RAMなしボードのみ            |
| SA-1 | $00-3F:0800-23FF |                                 |
| SA-1 | $00-3F:2400-3FFF | I/Oレジスタ未割当アドレス       |
| SA-1 | $00-3F:6000-7FFF | BW-RAMなしボードのみ            |
| SA-1 | $40-5F:0000-FFFF | BW-RAMなしボードのみ            |
| SA-1 | $60-7F:0000-FFFF | BW-RAMなしボードのみ, AND `$0F` |
| SA-1 | $80-BF:0800-23FF |                                 |
| SA-1 | $80-BF:2400-3FFF | I/Oレジスタ未割当アドレス       |
| SA-1 | $80-BF:6000-7FFF | BW-RAMなしボードのみ            |

一部のI/Oレジスタは使用不可状態にするとBW-RAM Openbusを返します。  

| CPU  | Address | Name   | Condition                       |
|:----:|---------|--------|---------------------------------|
| SA-1 | $2300   | SFR    | (always)                        |
| SA-1 | $230A   | MR5    | `$2250 MCNT.ACM = 0`            |
| SA-1 | $230E   | VC     | (always)                        |

### BW-RAMなしボード  

`SHVC-1L0B-01` のように、BW-RAMが搭載されていないボードがあります。  
このボードではSNES CPUからもBW-RAM Openbusが読み取り可能です。  
（上記表の「BW-RAMなしボード」はこのボードを指します。）  

## バッファ  

読み・書きする際のアドレスの偶奇による差異は見られませんでした。  


## TODO  

* [TODO](https://github.com/absindx/SNES-TestRoms/wiki/TODO#openbus)
