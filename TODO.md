## SA-1  

### SA1RamProtectionTest  

TestID は 222/255 まで使用済み、件数が増える場合は別テストに分離。  

* DMA  
	* ROM → BW-RAM  
	* ROM → I-RAM  
	* I-RAM → BW-RAM  
	* BW-RAM → I-RAM  
	* Bitmap register file → I-RAM  

### Reboot  

* メモリプロテクション  
	* SA1RamProtectionTest の再テスト  
* スタックプッシュ  
	* SA1RebootTest にて `$0134 → $0131` のスタックプッシュが発生している  
	* 「再起動前SP = BW-RAM 領域」でリセット時の書き込み内容取得できるか？  
	  BW-RAMプロテクションがリセットされたり「SP上位バイト=$01」 が最初に行われると観測不可  
	* [Internals of BRK/IRQ/NMI/RESET on a MOS 6502 – pagetable.com](https://www.pagetable.com/?p=410)  
	  こちらの記事と同じであれば書き込みは発生しない？  

### Openbus  

* ラッチ更新  
	* DMA  
	* Reboot, Stop, Ready  
* MMIO  
	* `$2250 MCND.D1 Cumulative Sum` 再解除後の `$230A MR5`  
* 競合  
	* SA-1 書き込み → SNES 読み込み  
	* SNES 書き込み → SA-1 読み込み  
* 減衰  
* アクセス速度  
	* `$223F BBF.SEL42 = 0`
	* `$223F BBF.SEL42 = 1`
* [ドキュメント化](https://github.com/absindx/SNES-TestRoms/wiki/SA%E2%80%901-BW%E2%80%90RAM-Openbus)  

### Misc  

* ベクタアドレスの見え方  
	* `LDA` で読む  
	* `BRK`, `COP` を実行  
	* エミュレーションモード  

### Hardware  

* `SHVC-1L5B-20` （BW-RAMあり基板）のI-RAMバックアップを有効化  
* RAM実行中にROMを切断（オープン）  
