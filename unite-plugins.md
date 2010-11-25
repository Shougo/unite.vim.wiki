ここでは、作者以外の手により作成されたsourceについて紹介を行う。

unite-help
		https://github.com/tsukkee/unite-help
		ヘルプを検索するsourceである。
		作者はtsukkee氏。
		設定例:

		" Execute help.
		nnoremap <C-h>  :<C-u>Unite -start-insert help<CR>
		" Execute help by cursor keyword.
		nnoremap <silent> g<C-h>  :<C-u>UniteWithCursorWord help<CR>

unite-tags
		https://github.com/tsukkee/unite-tags
		タグファイルを検索するsourceである。
		作者はtsukkee氏。

unite-outline
		https://github.com/h1mesuke/unite-outline
		ソースファイルを解析し、アウトラインを表示するsourceである。
		標準で多数のファイルタイプに対応しており、ユーザーが自由に拡張
		できる。
		作者はh1mesuke氏。

unite-colorscheme
		https://github.com/ujihisa/unite-colorscheme
		colorschemeを変更するsourceである。
		作者はujihisa氏。

unite-font
		https://github.com/ujihisa/unite-font
		fontを変更するsourceである。
		作者はujihisa氏。

unite-locate
		https://github.com/ujihisa/unite-locate
		locateコマンドを用いてファイルを検索するsourceである。
		locateコマンドがインストールされていない場合、動作しない。
		作者はujihisa氏。

unite-everything