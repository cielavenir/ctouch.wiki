## How to enable sound feature on Chromium / Iron

### English
* http://downloadsquad.switched.com/2010/06/24/play-embedded-mp3-audio-files-chromium/

### Japanese
* Google Chromeのオープンソース版であるChromiumおよびその派生ブラウザ(Iron)などでもcTouchは使うことができます。
* 特にcTouchZはChromium X2という独自環境を必要とします。
* GREEのアイドルマスターミリオンライブでは、アイドルの自己紹介を聞くことができますが、通常では、Google Chrome以外では正常に再生することができません。
* ところが、ここで述べる方法で、音声を再生することができるようになります。以下、当該ChromeのバージョンディレクトリをVERSIONと表記します。

#### Windows
1. C:\Users\USER\AppData\Local\Google\Chrome\Application\VERSION\ 配下の`av*.dll`をコピー
2. chrome.exeのApplication\VERSION\ 配下に貼り付け

#### OSX
1. /Applications/Google Chrome.app/Contents/Versions/VERSION/Google Chrome Framework.framework/Libraries/ffmpegsumo.so をコピー
2. Chromium.app/Contents/Versions/VERSION/Google Chrome Framework.framework/Libraries/ffmpegsumo.so に貼り付け

#### Linux (Debian系)
*Chromium X2は未提供
1. /opt/google/chrome/libffmpegsumo.so をコピー
2. /usr/lib/chromium/libffmpegsumo.so に貼り付け