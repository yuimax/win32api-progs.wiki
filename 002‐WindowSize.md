* このプログラムのトピック
	* ウィンドウの最大サイズと最小サイズを設定する
	* タイトルバーの最大化ボタンを無効化する
	* 終了時のサイズをINIファイルに保存し、次回起動時に復元する

* ウィンドウメッセージの処理
	* WM_GETMINMAXINFO
		* 最大サイズと最小サイズの制御

* 関数
	* BOOL MySprintf(WCHAR buf[N], LPCWSTR format, ...)
		* sprintf()と同じだがバッファーオーバーフローを回避する
	* int Width(const RECT& rc)
		* RECTの幅を返す
	* int Height(const RECT& rc)
		* RECTの高さを返す
	* void SaveSettings(HWND hWnd)
		* 設定をINIファイルに保存
	* void LoadSettings(HWND hWnd)
		* 設定をINIファイルから復元
	* void MyTextOut(HDC hDC, int x, int y, LPCWSTR text)
		* 改行(\n)を含むテキストを画面に表示
		