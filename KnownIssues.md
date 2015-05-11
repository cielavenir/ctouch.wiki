## KnownIssues

### If cTouch isn't working
* Make sure https://dl.dropbox.com/s/uammywfed6d2rgj/ctouch/index.html test is passed.
* If navigator.platform says "Linux armv7l" or "iPhone", cTouch itself is working. You can now try to disable other extensions such as Internet Security stuff.
  * **Norton Identity Protection** is a known extension which cannot coexist.

### Note
* Flash isn't working very well.
  * [NPAPIFlash](NPAPIFlash.md)
* 1.6.3.20720's fillText() fix is too nasty.
  * (By the way Safari 6 also requires this fix currently.)
  * Now that **I have found that is ExGame itself bug**, I have reported it as Android Chrome's bug.
  * mbga Developer said he will fix overall Android Chrome issues. I'll revert that line when he fix ExGame runtime.
    * I have confirmed that this issue has been fixed, but **12008259 declared it won't support iOS6. What the hell...**
* iOS Chrome isn't listed as Default UA list.
  * Since iOS Chrome has to use the same rendering engine as Safari's, there are no reasons to use Chrome particulary.
  * If you need, use <font color='purple'><code>Mozilla/5.0 (iPhone; CPU iPhone OS 5_1_1 like Mac OS X; en-us) AppleWebKit/534.46.0 (KHTML, like Gecko) CriOS/21.0.1180.77 Mobile/9B206 Safari/7534.48.3</code></font>
* From 1.8.5.20917, text-align is forced to center if Reel is used (in GREE).
  * This should fix graphic glitches.
  * mbga's ExGame uses canvas, so its support is also fine.

### Todo
* <font color='red'>Fix chrome standard edition's bug</font>
  * If only chrome.extension.getBackgroundPage() is available **on content script** (in read only), I could access localStorage synchronously...
  * You can use filesystem edition.
* <font color='red'>Fix google map's compatibility</font>
  * That's because google map receives both mouse and touch event **in capturing phase**. I'm wondering how to fix it...

### game specific
* Card frame is misaligned in mypage, on gree::2690.
  * This is also tied to text-align stuff, but this case is harder to fix.
* gree::54369's clicking is very hard. Since GREE has introduced new interface, I need to think of some solutions. umm...
* mbga::drgn's scout movie cannot be played. Thus it is unplayable.
  * I'm currently searching for the solution, but this seems quite difficult.
  * A workaround is to use Safari version.
* gree::2597's clicking isn't working well.
  * You can press Enter key as a workaround.
