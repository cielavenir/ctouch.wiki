## cTouchのエディションについて
* cTouchはその性質上、コンテントスクリプトがHTMLのJavaScriptよりも先に実行されなければなりません。
* しかし、Chromeのコンテントスクリプトはバックグラウンドページと同期的に通信することができません。
* このため、以下の4つの方策を取っていました。
  * HTML5 FileSystemにjsonを書き込み、コンテントスクリプト内でXHRで読み込む (filesystem)
    * XHRは同期的に行える
  * localhostにウェブサーバーを立ててjsonを保存し、コンテントスクリプト内でXHRで読み込む (external)
  * --user-agentオプションか、デベロッパーツールでUAを設定し、コンテントスクリプトはnavigator.userAgentを読み出す (browserUA)
  * バックグラウンドページと同じUAをコンテントスクリプト内にハードコードする (fixed)
* 最も導入が楽なのが1番目なので、これを推奨しておりました。

## Chrome31について
* 11月15日にChrome 31がリリースされました。
* 上記4つの方策のうち1番目が封じられました。これはChromeの仕様によるものですので直接対処することは困難です。
* やれることは大きく分けて3つあります。
  * Chromeを起動するときに、<font color='red'>`--allow-file-access-from-files --disable-web-security`</font>をコマンドラインに付加する
  * Chromium / SRWareIron / ComodoDragon / Safari / Opera 15+のいずれかのブラウザに乗り換える
    * Safari版の場合、「開発」メニューからUAを変更すればcTouchの機能が有効になります。
  * 1番目以外の方策を使う

### cTouch (fixed)
* SourceForge内でのみの配布です。
* 現在Nexus S 2.3.7にハードコードされていますので、UAを変更したい場合はソースを編集して下さい。

### cTouch (external)
* 以下の2つをインストールします。
  * cTouch (external) https://chrome.google.com/webstore/detail/blebjmmceflglbgfanihlnlhjbbdpdkp
  * cTouch external daemon (Chrome) https://chrome.google.com/webstore/detail/abmbnealdnngelmgbiiblpcpbapmmlkd
* この状態でfilesystem版と同様に使えるようになっているはずです。
* ただしたまにWebサーバーが落ちるなど不安定になることがあるので、https://dl.dropbox.com/s/uammywfed6d2rgj/ctouch/index.html でcTouchの機能が有効になっているかを調べると良いでしょう。

### cTouch (browserUA)
* Chromeを起動するときに、`--user-agent=UA` (UAは適当に変更)をコマンドラインに付加すれば、そのUAに従ったcTouchの機能が有効になります。
* または、デベロッパーツールを用いてUAを設定することで、**タブごとに**cTouchを有効にすることができます。
  * まず、メニュー->ツール->デベロッパーツールを開きます。
  * 歯車アイコンをクリックします。
    * <font color='lightgray'>旧Chromeではアイコンは右下にありました。</font>
![http://i.imgur.com/X3bSL2R.png](http://i.imgur.com/X3bSL2R.png)
  * Overridesタブで、Show 'Emulation' view in console drawerをチェックします。
    * <font color='lightgray'>旧ChromeではここでUAの設定をします。</font>
![http://i.imgur.com/Z4h9YPB.png](http://i.imgur.com/Z4h9YPB.png)
  * コンソールドロワーを開きます。
![http://i.imgur.com/JvBmUln.png](http://i.imgur.com/JvBmUln.png)
  * User Agentタブに移動します。
![http://i.imgur.com/d5bk7KV.png](http://i.imgur.com/d5bk7KV.png)
  * Spoof user agentをチェックし、UAを選択します。
![http://i.imgur.com/hbolo5n.png](http://i.imgur.com/hbolo5n.png)

### 備考
* ソーシャルゲームビューア
* モバゲーforPC
* ソーシャルゲームPCブラウザ
以上の3拡張は基本的にはUA固定、すなわちfixed相当であることを確認しています。影響を受けないのは機能が少ない故のことです。