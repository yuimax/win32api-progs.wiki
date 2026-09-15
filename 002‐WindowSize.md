* ABOUT 002-WindowSize
	* 最大サイズと最小サイズを設定する
	* タイトルバーの最大化ボタンを無効化する
	* 終了時のサイズをINIファイルに保存し、次回起動時に復元する

* WmdProc
	* WM_GETMINMAXINFO\
		最大サイズと最小サイズの制御

* util.cpp
	* SaveSettings(): 設定をINIファイルに保存
	* LoadSettings(): 設定をINIファイルから復元
	* MyTextOut(): 改行(\n)を含むテキストを画面に表示

* util.h
	* MySprintf():\
		sprintf()と同じだがバッファーオーバーフローを回避する\
		すべて出力できればTRUEを返し、出力を打ち切った場合はFALSEを返す
