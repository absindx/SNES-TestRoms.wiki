# SA-1 BW-RAM Openbus  

**この記事は独自調査による結果を基に執筆されています。未調査のケースや誤りが多分に含まれることに十分注意してください。**  

[テストROM](https://github.com/absindx/SNES-TestRoms/tree/sa1-openbus/SA1OpenbusTest)を作成中です。  


## 概要  

SA-1には「BW-RAM Openbus」とも呼ぶべきラッチレジスタが存在します。  
※私が独自に呼んでいる仮の命名です。  

未割当領域を読み込んだ際に、「BW-RAM Openbus」にラッチされている値が返ってきます。  

主にSA-1 CPU側から読み・書きされますが、特定条件ではSNES CPUからも読み・書き可能です。  

### 例  

```asm
; SA-1 CPU

LDA.b #$AA
STA   $400000 ; BW-RAM Openbus <= $AA
LDX   $000800 ; (read unmapped region) X <= $AA ... NOTE: May vary. See below.

LDA.b #$BB
STA   $400000 ; BW-RAM Openbus <= $BB
LDX   $002000 ; (read unmapped region) X <= $BB
```

上記コード例では SA-1 メモリマップ上では未割当の領域 `$000800` を読み込むと直前にBW-RAM領域へ書き込んだ値 `$AA` が、
同様に `$002000` を読み込むと `$BB` がXレジスタに格納されます。  
※事前の状態によっては1回目の `$AA` が返されないことがあります。詳細は後述。  


## 領域  

### Write (ラッチ更新)  

| CPU  | Write address    | Update history      | Note                                                                                                                  |
|:----:|------------------|---------------------|-----------------------------------------------------------------------------------------------------------------------|
| SNES | $00-3F:6000-7FFF | No                  |                                                                                                                       |
| SNES | $40-4F:0000-FFFF | No                  |                                                                                                                       |
| SA-1 | $00-3F:6000-7FFF | Yes                 |                                                                                                                       |
| SA-1 | $40-5F:0000-FFFF | Yes                 |                                                                                                                       |
| SA-1 | $60-7F:0000-FFFF | Yes                 | `$223F BBF.SEL42 = 0` の場合: 書き込んだ値 AND `$0F` <br> `$223F BBF.SEL42 = 1` の場合: 書き込んだ値 AND `$03`        |

上記の表のとおり、BW-RAMの領域へ書き込むと更新されます。  
Bitmap領域では「書き込んだ値 AND `$0F or $03`」されていることから、BW-RAMのアクセス用と推測されます。  

### Read  

| CPU  | Read address     | Note                                                        |
|:----:|------------------|-------------------------------------------------------------|
| SNES | $00-3F:6000-7FFF | BW-RAMなしボードのみ                                        |
| SNES | $40-4F:0000-FFFF | BW-RAMなしボードのみ                                        |
| SNES | $80-BF:6000-7FFF | BW-RAMなしボードのみ                                        |
| SA-1 | $00-3F:0800-23FF |                                                             |
| SA-1 | $00-3F:2400-3FFF | I/Oレジスタ未割当アドレス                                   |
| SA-1 | $00-3F:6000-7FFF | BW-RAMなしボードのみ                                        |
| SA-1 | $40-5F:0000-FFFF | BW-RAMなしボードのみ                                        |
| SA-1 | $60-7F:0000-FFFF | BW-RAMなしボードのみ, AND `$0F` ( `$223F BBF.SEL42 = 0` )   |
| SA-1 | $80-BF:0800-23FF |                                                             |
| SA-1 | $80-BF:2400-3FFF | I/Oレジスタ未割当アドレス                                   |
| SA-1 | $80-BF:6000-7FFF | BW-RAMなしボードのみ                                        |

一部のI/Oレジスタは使用不可状態にするとBW-RAM Openbusを返します。  

| CPU  | Address | Name   | Condition                                                   |
|:----:|---------|--------|-------------------------------------------------------------|
| SA-1 | $2300   | SFR    | (always)                                                    |
| SA-1 | $230A   | MR5    | `$2250 MCNT.ACM = 0`                                        |
| SA-1 | $230E   | VC     | (always)                                                    |

### BW-RAMなしボード  

`SHVC-1L0B-01` のように、BW-RAMが搭載されていないボードがあります。  
このボードではSNES CPUからもBW-RAM Openbusが読み取り可能です。  
（上記表の「BW-RAMなしボード」はこのボードを指します。）  


## 動作原理  

BW-RAM OpenbusはBW-RAMデータバスの内容を返しています。  
BW-RAMが搭載されているボードとないボードでは、動作原理や挙動が異なります。  

### BW-RAMありボード  

BW-RAMは独立したアドレスバスとデータバスを持っており、書き込み時以外は常に読み出し状態になっています。 (`/CE1=0, /OE=0, /WE=1, CE2=1`)  
BW-RAMへの書き込み後、アドレスバスは2回前に書き込んだアドレスに設定されており、BW-RAMからこのアドレスの値がデータバスに出力されます。

8bit * 2のFIFOキューのような動作をしますが、同じ実効アドレスへ書き込むとアドレスバスは2回前の状態でもBW-RAMの同じアドレスを参照するため直近で書き込んだ値を返却します。  
**なぜ2回前のアドレスなのかは不明。要調査。**  

また、SNES CPUからの書き込みでは書き込み履歴は更新されないようです。  

```asm
; SA-1 CPU

; * The exact internal operation is unknown.

LDA.b #$AA
STA   $400000 ; BW-RAM write history = [$400000, $xxxxxx]

LDA.b #$BB
STA   $400001 ; BW-RAM write history = [$400001, $400000]
LDX   $000800 ; X register           = BW-RAM[history[1]]
              ;                      = $AA

LDA.b #$CC
STA   $400002 ; BW-RAM write history = [$400002, $400001]
LDX   $000800 ; X register           = BW-RAM[history[1]]
              ;                      = $BB

LDA.b #$DD
STA   $440002 ; BW-RAM write history = [$400002, $400002] // referencing the same effective address
LDX   $000800 ; X register           = BW-RAM[history[1]]
              ;                      = $DD
```

<img alt="Waveform" src="https://github.com/user-attachments/assets/257781a3-2bd3-4306-a158-46e2d11573c3" />

### BW-RAMなしボード  

BW-RAMが存在しないため、読み出しに対して応答するデバイスがありません。  
BW-RAMデータバスに浮いている値（SA-1が直近でBW-RAMへ書き込もうとした値）を読み出して、返却します。  

SNESオープンバスの挙動と似ています。  

```asm
; SA-1 CPU

; * The exact internal operation is unknown.

LDA.b #$AA
STA   $400000 ; BW-RAM databus = $AA
LDX   $000800 ; X register     = BW-RAM databus
              ;                = $AA

LDA.b #$BB
STA   $400001 ; BW-RAM databus = $BB
LDX   $000800 ; X register     = BW-RAM databus
              ;                = $BB

LDA.b #$CC
STA   $400002 ; BW-RAM databus = $CC
LDX   $000800 ; X register     = BW-RAM databus
              ;                = $CC

LDA.b #$DD
STA   $440002 ; BW-RAM databus = $DD
LDX   $000800 ; X register     = BW-RAM databus
              ;                = $DD
```

詳細な時間は未計測ですが、0.5秒程度でデータバス値の減衰が始まりました。  

<img alt="Waveform" src="https://github.com/user-attachments/assets/f16e5fa9-c95b-48d7-9882-c93b84e0d5ee" />

SA-1はBW-RAMの有無は関知せず、BW-RAMありボードと同じ信号制御をしています。  
そのため、途中でBW-RAMが接続された場合はBW-RAMありボードとして振舞うようになります。  


## TODO  

* [TODO](https://github.com/absindx/SNES-TestRoms/wiki/TODO#openbus)
