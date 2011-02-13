ここでは、作者以外の手により作成されたsourceについて紹介を行う。

help
		https://github.com/tsukkee/unite-help
		ヘルプを検索するsourceである。
		作者はtsukkee氏。

		設定例:

		" Execute help.
		nnoremap <C-h>  :<C-u>Unite -start-insert help<CR>
		" Execute help by cursor keyword.
		nnoremap <silent> g<C-h>  :<C-u>UniteWithCursorWord help<CR>

tags	
		https://github.com/tsukkee/unite-tags
		タグファイルを検索するsourceである。
		作者はtsukkee氏。

outline		
		https://github.com/h1mesuke/unite-outline
		ソースファイルを解析し、アウトラインを表示するsourceである。
		標準で多数のファイルタイプに対応しており、ユーザーが自由に拡張
		できる。
		作者はh1mesuke氏。

colorscheme	
		https://github.com/ujihisa/unite-colorscheme
		colorschemeを変更するsourceである。previewに対応している。
		作者はujihisa氏。

font
		https://github.com/ujihisa/unite-font
		fontを変更するsourceである。
		作者はujihisa氏。

locate
		https://github.com/ujihisa/unite-locate
		locateコマンドを用いてファイルを検索するsourceである。
		locateコマンドがインストールされていない場合、動作しない。
		作者はujihisa氏。

everything
		https://github.com/sgur/unite-everything
		everythingを用いて検索するsourceである。
		当然Windows環境でしか動作しない。
		作者はsgur氏。
		
		導入記事(日本語)：
		http://sgur.posterous.com/vimuniteeverythingsource

mark
		https://github.com/tacroe/unite-mark
		対象のmarkにジャンプするsourceである。
		作者はtacroe氏。

alias
		https://github.com/tacroe/unite-alias
		sourceのargsを固定化したものをsourceとして登録する、特殊な
		sourceである。
		作者はtacroe氏。

script
		https://github.com/hakobe/unite-script
		Vim script以外のスクリプト言語で簡単なuniteのsourceを作成し、そ
		れを呼び出すことができるsourceである。
		作者はhakobe氏。

git_grep
		https://github.com/sgur/unite-git_grep
		git-grepでの検索をuniteで行うsourceである。
		作者はsgur氏。

remotefile
		https://github.com/mattn/unite-remotefile
		別のVimが開いているファイルを開くことができるsourceである。
		has('clientserver')が必須。
		作者はmattn氏。

neco
		unite上で猫を表示するためのsourceである。neocomplcacheに依存。
		作者はujihisa氏。彼の~/.vimrcにて存在する。
		https://github.com/ujihisa/config/commit/a1d5e08464f2679b4e156f6ddc406191dd2d90b4
		なお、Emacsのanythingにも移植された。

rake
		Make for Ruby; rakeを快適に使うためのsourceである。タスク一覧、オプションの確認など。
		作者はujihisa氏。現在プライベートβ版のみが存在する。

history
		https://github.com/thinca/vim-unite-history
		Vimのヒストリをunite.vimのインタフェースで実行できるsourceである。
		作者はthinca氏。

qflist
		https://github.com/soh335/unite-qflist
		VimのQuickFixをunite.vimのインタフェースで実行できるsourceである。
		作者はsoh335氏。

		:Unite qflist -no-quit

		とすると、選択してもuniteが終了しない。

grep
		https://github.com/Sixeight/unite-grep
		grepをunite.vimのインタフェースで実行できるsourceである。
		作者はSixeight氏。

gem
		https://github.com/ujihisa/unite-gem
		RubyGems のパッケージを検索やインストールすることのできるsourceである。
		作者はujihisa氏。

qf
		https://github.com/sgur/unite-qf
		VimのQuickFixをunite.vimのインタフェースで実行できるsourceである。
		unite-qflistと同様だが、こちらのほうが高機能。
		作者はsgur氏。
		
		導入記事(日本語)：
		http://sgur.posterous.com/quickfixunitevimsource

session
		https://github.com/tungd/unite-session
		Vimのsessionをunite.vimのインタフェースで操作できる。
		updateやdeleteといったアクションを実装する予定らしい。
		作者はTung Dao氏。外国の方が作成した、初めてのunite sourceであると思われる。

svn
                https://github.com/kmnk/vim-unite-svn
                uniteを用いて、Subversionの各種操作を行う。
                現在、diff, status, blameといったsourceがある。
                作者はkmnk氏。