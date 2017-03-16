## cTouch

* 2017 Mar 16:
  * We now support Edge!
  * But for a while only browserUA edition is supported.
    * Usage: https://github.com/cielavenir/ctouch/wiki/Chrome31#ctouch-browserua
  * Binary release: https://www.dropbox.com/s/25cn2phefx6x8x2/ctouch_browserua_edge.zip

* 2016 Aug 7:
  * cTouch (true) has been released finally!
  * Per-tab option will be added as a *paid* option...

* 2014 Oct 23:
  * Sound test: https://areweplayingyet.herokuapp.com/ (https://github.com/soundcloud/areweplayingyet/)
  * Mirror: https://cielavenir.github.io/areweplayingyet/
  * For example, gree::58737 uses aac(m4a) and gbf.mbga uses mp3.
* 2014 Sep 8: Migration done successfully.
  * As I said before, google code downloads stopped working. Further off-store release will be pushed to sourceforge.
* 2014 Aug 31: We are migrating to https://sourceforge.net/projects/ctouch/. I hope I can release next version (as binary) soon.
 
---
* Supported browsers: Chrome / Chromium / SRWareIron / ComodoDragon / MaxthonClassic / Safari / Opera 15+)
  * MaxthonClassic: Download crx (hosted on sf.net) to install cTouch.
  * Opera 15+: https://github.com/cielavenir/ctouch/wiki/OperaInstall
  * Safari: https://github.com/cielavenir/ctouch/wiki/SafariInstall
  * Others: https://github.com/cielavenir/ctouch/wiki/ChromeInstall
    * According to cTouch Test Suite, **gree::2826 is unplayable on Safari and Opera**

* This extension emulates some JavaScript properties to mimic iPhone/Android.
* They will think you are using smartphone **via Wi-Fi**...
* cTouch Test Suite
  * http://rawgit.com/cielavenir/ctouch/master/ctouch_test/index.html
* Japanese support
  * http://blog.livedoor.jp/ferias/archives/51754122.html
  * Or mention @cielavenir on twitter!

---
* 2014 May 7
  * Now Opera is supported officially.
* 2014 Mar 1
  * **Chrome 33 stable was released. If you are using Chrome 31 or 32, update ASAP.**
* 2014 Jan 12
  * cTouch (filesystem) support has been recovered on Chrome 33. Congratulations!
  * Thank you so much @scraped\_t for great information.
* 2013 Nov 15 about Chrome31/32 https://github.com/cielavenir/ctouch/wiki/Chrome31
* 2013 Nov 10
  * passing `--allow-file-access-from-files --disable-web-security` will revive cTouch (filesystem) on Chrome 31. But this is definitely a workaround.
* 2013 Oct 10
  * cTouch (filesystem) stopped working on Chrome 31. Use external/fixed edition, or use another browser.
* 2013 Aug 5
  * You need to use Chromium X2 ( https://code.google.com/p/ctouchz/downloads/list ) to play gree::1.
* 2013 Jul 31
  * ライセンスを変更します。cTouchの(GPLの定義の)派生物において、cTouch由来の部分が【従】である場合はCC0で利用できますが、cTouch由来の部分が【主】である場合はBSDLによる利用のみとします。
  * 本変更はcTouchクローンを抑制するためのものです。研究目的での利用の場合は「cTouch由来の部分が【主】となる」ことはまず起こらないでしょう。

* 2013 Jul 27
  * Chrome28以降であればcTouchZモードが有効になります。
  * 起動できるゲームの数も大幅に増えたのではないかなと思います。
  * cTouchZは保守状態に移行します。
  * なおBLEACHの不具合はまだ直せていません。難航しています。

* [Chromiumおよび派生ブラウザで音声を有効にする方法](EnableSound)
* [FAQJp](FAQJp)
* 2013 Apr 2
  * cTouchZ cannot touch ゆずぱら either. I'm fixing it with high priority!
  * ゆずぱら・アヴァロンの騎士はウィンドウ幅を狭くするとタッチ可能です。
* 2013 Mar 20
  * 私自身が時折忘れているので、cTouchとは何かについて記録しておきます(面接用の備忘録含む)。
  * [WhatIscTouch](WhatIscTouch)

---
* **cTouch (true) Recommended.** **Note: You need Chrome 39+. 54+ are also OK.**
  * https://chrome.google.com/webstore/detail/nandgdgkehbimcjgfnkcebjkidimenee

* cTouch (filesystem) Note: You need Chrome 20-30 or 33-53. Chrome 31/32/54+ are not working.
  * https://chrome.google.com/webstore/detail/iemofinbkpbpamdjljafoheiaamajgdn
* <font color='lightgray'>cTouch (browserUA)</font>
  * https://chrome.google.com/webstore/detail/mmdfdidopkacakhmchghgjdcfdnbhmej
* cTouch (external) You need cTouch external daemon (either Chrome or WEBrick)
  * https://chrome.google.com/webstore/detail/blebjmmceflglbgfanihlnlhjbbdpdkp
* cTouch external daemon (Chrome) **You need Chrome 24. If 23 or lower, consider using WEBrick.**
  * https://chrome.google.com/webstore/detail/abmbnealdnngelmgbiiblpcpbapmmlkd

* cTouch Safari/Firefox
  * https://sourceforge.net/projects/ctouch/files/


* POSTize (If there is password field, change the form method to POST)
  * パスワードフィールドがフォームに含まれる場合、リクエストをPOSTに変更します。
  * https://chrome.google.com/webstore/detail/lcfolddbfnhkofpflmelholfpbhflakm
* Unpassword (Add browser action to patch password field to text)
  * パスワードフィールドをテキストフィールドに切り替えるブラウザアクションを追加します。
  * https://chrome.google.com/webstore/detail/ngaafafbenmlgcjkgpfiihfpncjcolio
* LinkSource (Add context menu (link) to Open link with view-source)
  * リンクコンテキストメニューに「Open link with view-source」を追加します。
  * https://chrome.google.com/webstore/detail/aoadonecedgajokaahejhchadjjffloo
  * By the way, I also recommend Search by Image (by Google) https://chrome.google.com/webstore/detail/dajedkncpodkggklbegccjpmnglmnflm
* Undisposistion (ファイルをブラウザ内で閲覧したいのに意図せずダウンロードされるのを抑制します)
  * https://chrome.google.com/webstore/detail/hjfncfijclafkkfifjelofbeclipplfi
