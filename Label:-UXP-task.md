## 0) Native in [moebius](https://github.com/MoonchildProductions/moebius)
* ~~[UXP@tree#_native_52ESR_http_events_1](https://github.com/janekptacijarabaci/UXP/tree/_native_52ESR_http_events_1)~~
  * ~~[Pale-Moon#1055](https://github.com/MoonchildProductions/Pale-Moon/pull/1055) (Core: Security - TLS 1.3 - base - 1/2)~~
    * ~~[Bug 1340164](https://bugzilla.mozilla.org/show_bug.cgi?id=1340164)~~
  * ~~[UXP@commit#b884cfd05e35ba96f26a864408d9cd67b913a13b](https://github.com/MoonchildProductions/UXP/commit/b884cfd05e35ba96f26a864408d9cd67b913a13b)~~
* [UXP@tree#_native_52ESR_instanceof_negations_1](https://github.com/janekptacijarabaci/UXP/tree/_native_52ESR_instanceof_negations_1)
  * [Pale-Moon#1173](https://github.com/MoonchildProductions/Pale-Moon/pull/1173) (Application/Toolkit: Unsafe `instanceof` negations)
* [UXP@tree#_native_52ESR_events_auxclick_1](https://github.com/janekptacijarabaci/UXP/tree/_native_52ESR_events_auxclick_1)
  * [Pale-Moon#1175](https://github.com/MoonchildProductions/Pale-Moon/pull/1175) (Core: UI Events - support for `auxclick`)
    * [Bug 1304044](https://bugzilla.mozilla.org/show_bug.cgi?id=1304044)
* [UXP@tree#_native_52ESR_xulWidgets_menulist_editable_1](https://github.com/janekptacijarabaci/UXP/tree/_native_52ESR_xulWidgets_menulist_editable_1)
  * [Pale-Moon#1203](https://github.com/MoonchildProductions/Pale-Moon/pull/1203) (Application/Toolkit: Places - livemarks - `menulist.xml`)
    * [Bug 1142224](https://bugzilla.mozilla.org/show_bug.cgi?id=1142224) - an example:
```
<?xml version="1.0"?>
<overlay xmlns="http://www.mozilla.org/keymaster/gatekeeper/there.is.only.xul">
<!-- dom.allow_XUL_XBL_for_file = true (temporary) -->
<menulist editable="true" oncommand="this.editable=false;"
          style="width: 300px; max-height: 50px;">
  <menupopup>
    <menuitem label="option 1" value="1"/>
    <menuitem label="option 2" value="2"/>
    <menuitem label="option 3" value="3"/>
    <menuitem label="option 4" value="4"/>
  </menupopup>
</menulist>
</overlay>
```
* [UXP@tree#_native_52ESR_html_input_datetime_1](https://github.com/janekptacijarabaci/UXP/tree/_native_52ESR_html_input_datetime_1) (HTML - input - support for `datetime` - 1/2)
  * [Bug 1317600](https://bugzilla.mozilla.org/show_bug.cgi?id=1317600)
    * A note - not implemented: [Bug 1282768](https://bugzilla.mozilla.org/show_bug.cgi?id=1282768)
      * `*.css`: `filter: url("chrome://global/skin/filters.svg#fill");`, `fill:`
  * [Bug 1283385](https://bugzilla.mozilla.org/show_bug.cgi?id=1283385)
  * [Bug 1323109](https://bugzilla.mozilla.org/show_bug.cgi?id=1323109)
  * [Bug 1314544](https://bugzilla.mozilla.org/show_bug.cgi?id=1314544)
  * [Bug 1286182](https://bugzilla.mozilla.org/show_bug.cgi?id=1286182)
  * [Bug 1325922](https://bugzilla.mozilla.org/show_bug.cgi?id=1325922)
    * A note - not implemented: [Bug 1282768](https://bugzilla.mozilla.org/show_bug.cgi?id=1282768)
      * `*.css`: `filter: url("chrome://global/skin/filters.svg#fill");`, `fill:`
  * [Bug 1320225](https://bugzilla.mozilla.org/show_bug.cgi?id=1320225)
  * [Bug 1341190](https://bugzilla.mozilla.org/show_bug.cgi?id=1341190)
* ~~[Bug 1323193](https://bugzilla.mozilla.org/show_bug.cgi?id=1323193) (DevTools: Inspector - `Markup View`)~~
  * ~~[UXP#5](https://github.com/MoonchildProductions/UXP/pull/5)~~
* ~~[Bug 1323700](https://bugzilla.mozilla.org/show_bug.cgi?id=1323700) (DevTools: Inspector - `CSS Path`)~~
  * ~~[UXP#6](https://github.com/MoonchildProductions/UXP/pull/6)~~
* ~~[Bug 1310681](https://bugzilla.mozilla.org/show_bug.cgi?id=1310681) (DevTools: Inspector - css-color-4)~~
  * ~~[UXP#7](https://github.com/MoonchildProductions/UXP/pull/7)~~
* [UXP@tree#js_dom_xmlhttprequest_abort_1](https://github.com/janekptacijarabaci/UXP/tree/js_dom_xmlhttprequest_abort_1)
  * [Bug 1311798](https://bugzilla.mozilla.org/show_bug.cgi?id=1311798) (Align XMLHttpRequest `abort()` with the spec)
``` javascript
function assert_equals(a, b, c) {
  console.log(
      "(" + ((c) ? (c + " - ") : "")
      + a.toString() + " == " + b.toString() + "): " + (a === b));
}

var xhr1 = new XMLHttpRequest();
xhr1.open("GET", "https://www.palemoon.org/");
assert_equals(xhr1.readyState, 1, "before abort()");
assert_equals(xhr1.status, 0);
assert_equals(xhr1.statusText, "");
xhr1.abort();
assert_equals(xhr1.readyState, 1, "after abort()");
assert_equals(xhr1.status, 0);
assert_equals(xhr1.statusText, "");

var xhr2 = new XMLHttpRequest();
xhr2.onreadystatechange = function () {
  if (xhr2.readyState == 1) {
    xhr2.abort();
    assert_equals(
        xhr2.readyState, 1,
        "abort() cannot change readyState"
        + " when readyState is 1 and send() flag is unset");
  }
};
// This should cause a readystatechange event that calls abort().
xhr2.open("GET", "...", true);
// Should not throw since abort() was a no-op.
xhr2.send();

/*
Actual results:

before abort() - (1 == 1): true
(0 == 0): true
( == ): true
after abort() - (0 == 1): false
(0 == 0): true
( == ): true
abort() cannot change readyState
when readyState is 1 and send() flag is unset - (0 == 1): false
InvalidStateError: XMLHttpRequest state must be OPENED.

Expected results:

before abort() - (1 == 1): true
(0 == 0): true
( == ): true
after abort() - (1 == 1): true
(0 == 0): true
( == ): true
abort() cannot change readyState
when readyState is 1 and send() flag is unset - (1 == 1): true
*/
```
* ~~[UXP@tree#js_variable_unicode_1](https://github.com/janekptacijarabaci/UXP/tree/js_variable_unicode_1)
(JS - Correctly tokenize valid JS names that use non-BMP code points)~~
  * ~~[Bug 1197230](https://bugzilla.mozilla.org/show_bug.cgi?id=1197230)~~
  * ~~[UXP#72](https://github.com/MoonchildProductions/UXP/issues/72)~~
* ~~[UXP@tree#js_function_new_1](https://github.com/janekptacijarabaci/UXP/tree/js_function_new_1)
(JS - `Function()` should use the parser's argument parsing code)~~
  * ~~[Bug 755821](https://bugzilla.mozilla.org/show_bug.cgi?id=755821)~~
    * ~~\+ [Bug 1318017](https://bugzilla.mozilla.org/show_bug.cgi?id=1318017)~~
  * ~~[UXP#75](https://github.com/MoonchildProductions/UXP/issues/75)~~
* ~~[UXP@tree#js_strict_arguments_caller_removed_1](https://github.com/janekptacijarabaci/UXP/tree/js_strict_arguments_caller_removed_1) (JS - `arguments.caller` removed)~~
  * ~~[Bug 1324208](https://bugzilla.mozilla.org/show_bug.cgi?id=1324208)~~
  * ~~[UXP#79](https://github.com/MoonchildProductions/UXP/issues/79)~~
* ~~[UXP@tree#js_error_ordinary-object_1](https://github.com/janekptacijarabaci/UXP/tree/js_error_ordinary-object_1) (JS - `Error.prototype` and .prototype should be ordinary objects)~~
  * ~~[Bug 1213341](https://bugzilla.mozilla.org/show_bug.cgi?id=1213341)~~
    * ~~\+ [Bug 1319952](https://bugzilla.mozilla.org/show_bug.cgi?id=1319952)~~
    * ~~\+ [Bug 1320198](https://bugzilla.mozilla.org/show_bug.cgi?id=1320198)~~
  * ~~[UXP#76](https://github.com/MoonchildProductions/UXP/issues/76)~~
* ~~[UXP@tree#js_regexp_ordinary-object_1](https://github.com/janekptacijarabaci/UXP/tree/js_regexp_ordinary-object_1) (JS - `RegExp.prototype` should be an ordinary object)~~
  * ~~[Bug 1192038](https://bugzilla.mozilla.org/show_bug.cgi?id=1192038)~~
    * ~~\+ [Bug 1323868](https://bugzilla.mozilla.org/show_bug.cgi?id=1323868)~~
  * ~~[UXP#77](https://github.com/MoonchildProductions/UXP/issues/77)~~
* ~~[UXP@tree#js_function_name_1](https://github.com/janekptacijarabaci/UXP/tree/js_function_name_1) (JS - Function `name` property)~~
  * ~~[Bug 883377](https://bugzilla.mozilla.org/show_bug.cgi?id=883377)~~
    * ~~\+ [Bug 1317309](https://bugzilla.mozilla.org/show_bug.cgi?id=1317309)~~
    * ~~\+ [Bug 1320388](https://bugzilla.mozilla.org/show_bug.cgi?id=1320388)~~
    * ~~\+ [Bug 1320042](https://bugzilla.mozilla.org/show_bug.cgi?id=1320042)~~
  * ~~[UXP#78](https://github.com/MoonchildProductions/UXP/issues/78)~~

## 1) Installer bustage (Basilisk, then Pale Moon)

* [moebius#227](https://github.com/MoonchildProductions/moebius/issues/227)
* [appname.bmp](http://xref.palemoon.org/uxp-trunk/find?string=appname.bmp)

* __\+__

* [UXP@tree#bustage_installer_1](https://github.com/janekptacijarabaci/UXP/tree/bustage_installer_1)
  * Are `Software\Mozilla\` and `Software\\Mozilla\\` correct?
    * [xref#"Software\\Mozilla\\"](http://xref.palemoon.org/uxp-trunk/search?string=Software%5C%5CMozilla%5C%5C&filter=%5E%5B%5E%5C0%5D*%24&tree=uxp-trunk)
    * [xref#"Software\\\\Mozilla\\\\"](http://xref.palemoon.org/uxp-trunk/search?string=Software%5C%5C%5C%5CMozilla%5C%5C%5C%5C&filter=%5E%5B%5E%5C0%5D*%24&tree=uxp-trunk)
  * ~~[UXP@commit#3bcc6548c41f96878c8d0e0c8efe8632fcce16ba#commitcomment-27489981](https://github.com/MoonchildProductions/UXP/commit/3bcc6548c41f96878c8d0e0c8efe8632fcce16ba#commitcomment-27489981)~~
    * ~~[UXP@commit#170b82c2e254d3aa9b4e5f31f26dc89283a472a6](https://github.com/MoonchildProductions/UXP/commit/170b82c2e254d3aa9b4e5f31f26dc89283a472a6#diff-096f7eaa9671b01708fe874bab3a25d8R15)~~

* __or__

* ~~[moebius#98](https://github.com/MoonchildProductions/moebius/issues/98)~~
  * ~~[moebius@commit#e1d8eea7a6f423c920324360eb54f61cb2cad363](https://github.com/MoonchildProductions/moebius/commit/e1d8eea7a6f423c920324360eb54f61cb2cad363)~~
  * ~~[UXP@commit#8723b9da9380cc50a3dbe946860eafe77b3541fe](https://github.com/MoonchildProductions/UXP/commit/8723b9da9380cc50a3dbe946860eafe77b3541fe)~~
* ~~[moebius#104](https://github.com/MoonchildProductions/moebius/issues/104)~~
  * ~~[moebius@commit#bdfbbe7916eaac5c52c79ccec93691312913e734](https://github.com/MoonchildProductions/moebius/commit/bdfbbe7916eaac5c52c79ccec93691312913e734)~~
  * ~~[UXP@commit#b6c2d5f6ae5dfbbafe7c5488942fe775bc617aaa](https://github.com/MoonchildProductions/UXP/commit/b6c2d5f6ae5dfbbafe7c5488942fe775bc617aaa)~~
* ~~[moebius#170](https://github.com/MoonchildProductions/moebius/issues/170)~~
  * ~~[moebius@commit#a1685e0e934c4cb1d6db29a030f6067608943e29](https://github.com/MoonchildProductions/moebius/commit/a1685e0e934c4cb1d6db29a030f6067608943e29)~~
  * ~~[UXP@commit#aa752bce480514310b04a8cb05fe0faa9de85a5c](https://github.com/MoonchildProductions/UXP/commit/aa752bce480514310b04a8cb05fe0faa9de85a5c)~~
* [moebius#271](https://github.com/MoonchildProductions/moebius/issues/271)
  * [moebius@commit#cdef1d75eabfe6927aa0f4e0c18869653c9f1955](https://github.com/MoonchildProductions/moebius/commit/cdef1d75eabfe6927aa0f4e0c18869653c9f1955)
    * [UXP@commit#bdf588d25c92813dd70d11952f0d0649613ac6cb](https://github.com/janekptacijarabaci/UXP/commit/bdf588d25c92813dd70d11952f0d0649613ac6cb#diff-d3260d0a1680923ce13d1073f6c99c61R8)
    * [UXP@commit#bdf588d25c92813dd70d11952f0d0649613ac6cb](https://github.com/janekptacijarabaci/UXP/commit/bdf588d25c92813dd70d11952f0d0649613ac6cb#diff-e8927c21532195b7e9a9cd82b7dc35ba)
    * [UXP@commit#bdf588d25c92813dd70d11952f0d0649613ac6cb](https://github.com/janekptacijarabaci/UXP/commit/bdf588d25c92813dd70d11952f0d0649613ac6cb#diff-36b5a4db76732243943b32b6eedf5668R393)
    * [UXP@commit#bdf588d25c92813dd70d11952f0d0649613ac6cb](https://github.com/janekptacijarabaci/UXP/commit/bdf588d25c92813dd70d11952f0d0649613ac6cb#diff-36b5a4db76732243943b32b6eedf5668R775)
    * [UXP@commit#bdf588d25c92813dd70d11952f0d0649613ac6cb](https://github.com/janekptacijarabaci/UXP/commit/bdf588d25c92813dd70d11952f0d0649613ac6cb#diff-36b5a4db76732243943b32b6eedf5668R779)
  * ~~[moebius@commit#a3dbd8e5b1da0277e6bee31d5ff560cd6645539e](https://github.com/MoonchildProductions/moebius/commit/a3dbd8e5b1da0277e6bee31d5ff560cd6645539e)~~
    * ~~[UXP@commit#a1aed76b5f709e4139f0165f3614b89fa1d93f0d](https://github.com/MoonchildProductions/UXP/commit/a1aed76b5f709e4139f0165f3614b89fa1d93f0d)~~
    * ~~[UXP@commit#3cdef72da397f3878dfb24a91281ddeaf0eece37](https://github.com/MoonchildProductions/UXP/commit/3cdef72da397f3878dfb24a91281ddeaf0eece37)~~
  * ~~[moebius@commit#2f2a5041bea1a9ebd17f0cc465ba10ae64267bd5](https://github.com/MoonchildProductions/moebius/commit/2f2a5041bea1a9ebd17f0cc465ba10ae64267bd5)~~
    * ~~[UXP@commit#afb673f1b21279c0b2dbe79cd8d738b029e6f376](https://github.com/MoonchildProductions/UXP/commit/afb673f1b21279c0b2dbe79cd8d738b029e6f376)~~

## 2) Application/Toolkit, DevTools
* [UXP@tree#ForgetAboutSite_1](https://github.com/janekptacijarabaci/UXP/tree/ForgetAboutSite_1)
  * [moebius#30](https://github.com/MoonchildProductions/moebius/pull/30) (Application/Toolkit: ForgetAboutSite; + fix: tests)
  * [moebius#37](https://github.com/MoonchildProductions/moebius/pull/37) (Application/Toolkit: ForgetAboutSite; + fix: `ReferenceError: httpsURI is not defined`)
* [moebius#40](https://github.com/MoonchildProductions/moebius/pull/40) (Application/Toolkit: Build - the updater)
  * [Pale-Moon@commit#61ce72d7ad1702a784960680e1f4bff16db53a04](https://github.com/MoonchildProductions/Pale-Moon/commit/61ce72d7ad1702a784960680e1f4bff16db53a04)
    * ~~[UXP@commit#0f99df52d5309158c7b916581c5a79496b1844db](https://github.com/MoonchildProductions/UXP/commit/0f99df52d5309158c7b916581c5a79496b1844db)~~
    * [Missing fix - `*`](https://github.com/MoonchildProductions/UXP/blob/Checkpoint_1/toolkit/content/jar.mn#L31)
* ~~[moebius#41](https://github.com/MoonchildProductions/moebius/pull/41) (Application/Toolkit: Places - bookmarks)~~
  * ~~[UXP@commit#442e2e04efa366a08f6b278e5241d53ba85d1d04](https://github.com/MoonchildProductions/UXP/commit/442e2e04efa366a08f6b278e5241d53ba85d1d04)~~
* ~~[moebius#42](https://github.com/MoonchildProductions/moebius/pull/42) (Application/Toolkit: `about:license`)~~
  * ~~[UXP@commit#31c0e9aa6891cdc0cbeb81f2277626aa1cc7235a](https://github.com/MoonchildProductions/UXP/commit/31c0e9aa6891cdc0cbeb81f2277626aa1cc7235a)~~
* ~~[moebius#43](https://github.com/MoonchildProductions/moebius/pull/43) (DevTools: Network - `Copy as cURL` (http version))~~
  * ~~[UXP@commit#814bfaddb9bd3d27bfb51e6229db9547177fe159](https://github.com/MoonchildProductions/UXP/commit/814bfaddb9bd3d27bfb51e6229db9547177fe159)~~
* [moebius#46](https://github.com/MoonchildProductions/moebius/pull/46) (Application/Toolkit: Notifications - Desktop Notifications)
* [moebius#47](https://github.com/MoonchildProductions/moebius/pull/47) (Application/Toolkit: Crypto Services (utils) - SHA224-512)
* ~~[moebius#50](https://github.com/MoonchildProductions/moebius/pull/50) (DevTools: Scratchpad - `Reload and Run`)~~
  * ~~Not fixed: [UXP@commit#a80b5f2728fdb0d2eaeace78528ea8c64427d39e](https://github.com/MoonchildProductions/UXP/commit/a80b5f2728fdb0d2eaeace78528ea8c64427d39e)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#54](https://github.com/MoonchildProductions/moebius/pull/54) (DevTools: Inspector - tooltip get element width/height)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#55](https://github.com/MoonchildProductions/moebius/pull/55) (DevTools: gcli commands - cookie; + fix typo: `gcli.` vs. `l10n.`)~~
  * ~~\+ [moebius@commit#dbfcdcda8a4fa44d066469543743f6371801664a](https://github.com/MoonchildProductions/moebius/commit/dbfcdcda8a4fa44d066469543743f6371801664a)~~
  * ~~\+ [UXP@commit#56bd82c6fce2bce285baeec700a1eb3ecee2c7c6](https://github.com/MoonchildProductions/UXP/commit/56bd82c6fce2bce285baeec700a1eb3ecee2c7c6)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#57](https://github.com/MoonchildProductions/moebius/pull/57) (Application/Toolkit: `about:support` - `Copy text to clipboard`)
* ~~[moebius#58](https://github.com/MoonchildProductions/moebius/pull/58) (DevTools: The cmd line - `-help`)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#63](https://github.com/MoonchildProductions/moebius/pull/63) (DevTools: Network - proxy - remoteAddress)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#64](https://github.com/MoonchildProductions/moebius/pull/64) (Application/Toolkit: `about:support` - style clean up)
* [moebius#65](https://github.com/MoonchildProductions/moebius/pull/65) (Application/Toolkit: `about:...` - throws an errors)
* ~~[moebius#68](https://github.com/MoonchildProductions/moebius/pull/68) (Application/Toolkit: Places - bookmarks - HTML export)~~
  * ~~[UXP@commit#8d709fbc81d3f2cbe285e0bba57b68f5d56732a1](https://github.com/MoonchildProductions/UXP/commit/8d709fbc81d3f2cbe285e0bba57b68f5d56732a1)~~
* ~~[moebius#69](https://github.com/MoonchildProductions/moebius/pull/69) (Application/Toolkit: Places - bookmarks - `0x80070057`)~~
  * ~~[UXP@commit#1275cfecf8608fd8724ba8ac94349f10e266582e](https://github.com/MoonchildProductions/UXP/commit/1275cfecf8608fd8724ba8ac94349f10e266582e)~~
* ~~[moebius#70](https://github.com/MoonchildProductions/moebius/pull/70) (Application/Toolkit: Places - livemarks - `0x80070057`)~~
  * ~~[UXP@commit#eda34d02aa8159def0d811846e9417c37cea15cd](https://github.com/MoonchildProductions/UXP/commit/eda34d02aa8159def0d811846e9417c37cea15cd)~~
* [moebius#72](https://github.com/MoonchildProductions/moebius/pull/72) (tests: Marionette's DateTimeValue)
* ~~[moebius#74](https://github.com/MoonchildProductions/moebius/pull/74) (DevTools: CSS - css-color-4 - fix typo)~~
  * ~~[UXP#7](https://github.com/MoonchildProductions/UXP/pull/7)~~
* ~~[moebius#93](https://github.com/MoonchildProductions/moebius/pull/93) (DevTools: Network - transferred size, `DOMContentLoaded` and `load`)~~
  * ~~\+ [Bug 1309194](https://bugzilla.mozilla.org/show_bug.cgi?id=1309194)~~
  * ~~\+ [Bug 1317205](https://bugzilla.mozilla.org/show_bug.cgi?id=1317205)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
  * ~~[UXP#36](https://github.com/MoonchildProductions/UXP/pull/36)~~
  * ~~[UXP#53](https://github.com/MoonchildProductions/UXP/pull/53)~~
* ~~[moebius#95](https://github.com/MoonchildProductions/moebius/pull/95) (DevTools: Inspector - `data:` URL source links)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#108](https://github.com/MoonchildProductions/moebius/pull/108) (Application/Toolkit: `about:preferences#general` homepage)~~
  * ~~[UXP@commit#cff4a7d0b65b9cfe272d72f7a26e3dcc33ea0a03](https://github.com/MoonchildProductions/UXP/commit/cff4a7d0b65b9cfe272d72f7a26e3dcc33ea0a03)~~
* ~~[moebius#111](https://github.com/MoonchildProductions/moebius/pull/111) (Application/Toolkit: Places - bookmarks - the context menu)~~
  * ~~Not fixed: [UXP@commit#f3f9b7b06e37f870463a5f2196457cca6b10d700](https://github.com/MoonchildProductions/UXP/commit/f3f9b7b06e37f870463a5f2196457cca6b10d700)~~
  * ~~[UXP@commit#7eb2c156ba826a0ebf05db56a9fccf46094478ea](https://github.com/MoonchildProductions/UXP/commit/7eb2c156ba826a0ebf05db56a9fccf46094478ea)~~
* ~~[moebius#112](https://github.com/MoonchildProductions/moebius/pull/112) (DevTools: Browser Console - restore sessions)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#113](https://github.com/MoonchildProductions/moebius/pull/113) (DevTools: Network - security)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#116](https://github.com/MoonchildProductions/moebius/pull/116) (DevTools: Network - the `secureConnectionStart`/the PerformanceTiming)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#117](https://github.com/MoonchildProductions/moebius/pull/117) (Application/Toolkit: Login Manager Prompter - auth)
* ~~[moebius#118](https://github.com/MoonchildProductions/moebius/pull/118) (DevTools: Network - security)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#124](https://github.com/MoonchildProductions/moebius/pull/124) (DevTools: Style editor - StyleSheetsActor)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#126](https://github.com/MoonchildProductions/moebius/pull/126) (typo: In a comment)
* ~~[moebius#127](https://github.com/MoonchildProductions/moebius/pull/127) (DevTools: Network - security)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#144](https://github.com/MoonchildProductions/moebius/pull/144) (Application/Toolkit: The cmd line - `-migration -p`)
* [moebius#154](https://github.com/MoonchildProductions/moebius/pull/154) (Application/Toolkit: Notifications - user settings)
* ~~[moebius#162](https://github.com/MoonchildProductions/moebius/pull/162) (DevTools: Throws an error - `String contains an invalid character`))~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#166](https://github.com/MoonchildProductions/moebius/pull/166) (DevTools: gcli commands - screenshot - the vertical mode)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#167](https://github.com/MoonchildProductions/moebius/pull/167) (DevTools: Network - `Copy as cURL` (POST))~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#184](https://github.com/MoonchildProductions/moebius/pull/184) (Application/Toolkit: The profile - resetting)
  * \+ [Bug 1122124](https://bugzilla.mozilla.org/show_bug.cgi?id=1122124)
* [moebius#205](https://github.com/MoonchildProductions/moebius/pull/205) (Application/Toolkit: The profile - resetting)
* [moebius#209](https://github.com/MoonchildProductions/moebius/pull/209) (typo: Throws an error - `CloudSync` is not defined)
  * [moebius@commit#7ff17a254ae8ebc0e05132670fb695ed9ab71c2e](https://github.com/MoonchildProductions/moebius/commit/7ff17a254ae8ebc0e05132670fb695ed9ab71c2e#diff-93a073116f214df77e256ba47aec2f3eL173)
* [moebius#228](https://github.com/MoonchildProductions/moebius/pull/228) (Application/Toolkit: [moebius#227](https://github.com/MoonchildProductions/moebius/issues/227) - above - Installer bustage)
* ~~[moebius#250](https://github.com/MoonchildProductions/moebius/pull/250) (DevTools: The cmd line - `-jsdebugger` - fix typo)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#255](https://github.com/MoonchildProductions/moebius/pull/255) (Application/Toolkit: Style clean up)
* ~~[moebius#256](https://github.com/MoonchildProductions/moebius/pull/256) (DevTools: The cmd line - `-help`)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#257](https://github.com/MoonchildProductions/moebius/pull/257) (DevTool: The cmd line - `-browserconsole`)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#290](https://github.com/MoonchildProductions/moebius/pull/290) (DevTools: Scratchpad - source-editor commands controller)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#302](https://github.com/MoonchildProductions/moebius/pull/302) (DevTools: Actors - tab - `NS_BINDING_ABORTED`)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* [moebius#304](https://github.com/MoonchildProductions/moebius/pull/304) (Application/Toolkit: ReaderMode - don't try to use `doc` reference)
* ~~[moebius#323](https://github.com/MoonchildProductions/moebius/pull/323) (DevTools: Network - raw headers - the Status Line)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#337](https://github.com/MoonchildProductions/moebius/pull/337) (DevTools: Storage - remove all session cookies)~~
  * ~~\+ [Bug 1146194](https://bugzilla.mozilla.org/show_bug.cgi?id=1146194)~~
  * ~~\+ [Bug 1276339](https://bugzilla.mozilla.org/show_bug.cgi?id=1276339)~~
  * ~~\+ [Bug 1320362](https://bugzilla.mozilla.org/show_bug.cgi?id=1320362)~~
  * ~~\+ [Bug 1334252](https://bugzilla.mozilla.org/show_bug.cgi?id=1334252)~~
  * ~~\+ [Bug 1321820](https://bugzilla.mozilla.org/show_bug.cgi?id=1321820)~~
  * ~~[UXP#36](https://github.com/MoonchildProductions/UXP/pull/36)~~
* ~~[moebius#339](https://github.com/MoonchildProductions/moebius/pull/339) (DevTools: Storage - add cookies, local and session storage)~~
  * ~~[UXP#36](https://github.com/MoonchildProductions/UXP/pull/36)~~
* ~~[moebius#342](https://github.com/MoonchildProductions/moebius/pull/342) (DevTools: Storage - not sorted correctly)~~
  * ~~[UXP#36](https://github.com/MoonchildProductions/UXP/pull/36)~~
* ~~[moebius#346](https://github.com/MoonchildProductions/moebius/pull/346) (DevTools: Storage - trim port from hosts)~~
  * ~~\+ [Bug 1321550](https://bugzilla.mozilla.org/show_bug.cgi?id=1321550)~~
    * ~~[UXP@commit#bba13e3d3404473373d9d2122608a90e0aa2ca9f](https://github.com/MoonchildProductions/UXP/commit/bba13e3d3404473373d9d2122608a90e0aa2ca9f)~~
  * ~~\+ [Bug 1302989](https://bugzilla.mozilla.org/show_bug.cgi?id=1302989)~~
  * ~~[UXP#40](https://github.com/MoonchildProductions/UXP/pull/40)~~
* ~~[moebius#348](https://github.com/MoonchildProductions/moebius/pull/348) (DevTools: gcli commands - `help cmd` and `cmd refresh`)~~
  * ~~Without this fix: [moebius#348#diff-553bde819621872559d21fda69c31ef1R94](https://github.com/MoonchildProductions/moebius/pull/348/files#diff-553bde819621872559d21fda69c31ef1R94) (FF53+ - does not apply)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius#350](https://github.com/MoonchildProductions/moebius/pull/350) (DevTools: Storage - don't display storage-sidebar)~~
  * ~~[UXP#36](https://github.com/MoonchildProductions/UXP/pull/36)~~
* ~~[moebius#352](https://github.com/MoonchildProductions/moebius/pull/352) (DevTools: Network - `Open in New Tab`)~~
  * ~~[UXP#34](https://github.com/MoonchildProductions/UXP/pull/34)~~
* ~~[moebius@tree#devtools_storage_refresh_1](https://github.com/janekptacijarabaci/moebius/tree/devtools_storage_refresh_1) (DevTools: Storage - refresh)~~
  * ~~[Bug 1305103](https://bugzilla.mozilla.org/show_bug.cgi?id=1305103)~~
  * ~~[UXP#47](https://github.com/MoonchildProductions/UXP/pull/47)~~
* ~~[Bug 1420982](https://bugzilla.mozilla.org/show_bug.cgi?id=1420982) (DevTools: Network - `Copy as cURL` (PATCH))~~
  * ~~[UXP#46](https://github.com/MoonchildProductions/UXP/pull/46)~~
* ~~[UXP#inspector.properties#L69](https://github.com/MoonchildProductions/UXP/blob/Checkpoint_1/devtools/client/locales/en-US/inspector.properties#L69) (DevTools: typo - in a comment)~~
  * ~~[UXP#48](https://github.com/MoonchildProductions/UXP/pull/48)~~
* [UXP@tree#places_error_1](https://github.com/janekptacijarabaci/UXP/tree/places_error_1) (Application/Toolkit:  Places - history - `0x80004005`)
  * [Bug 1349823](https://bugzilla.mozilla.org/show_bug.cgi?id=1349823)

## 3) WebExtensions
* [moebius#217](https://github.com/MoonchildProductions/moebius/pull/217) (`runtime.onMessageExternal/onConnectExternal`)
* [moebius#219](https://github.com/MoonchildProductions/moebius/pull/219) (`suggested_key` is null / missing)
* [moebius#221](https://github.com/MoonchildProductions/moebius/pull/221) (shortcuts with space or numbers)
* [moebius#234](https://github.com/MoonchildProductions/moebius/pull/234) (tests: `gecko` vs. `goanna`)
* [moebius#238](https://github.com/MoonchildProductions/moebius/pull/328) (a `sandboxName`)

## 4) The core
* ~~[moebius#45](https://github.com/MoonchildProductions/moebius/pull/45) (Build - error C2872: `ipc`: ambiguous symbol) (FF53+ - does not apply)~~
* [moebius#49](https://github.com/MoonchildProductions/moebius/pull/49) (JS - URL - support for `toJSON`)
* [moebius#52](https://github.com/MoonchildProductions/moebius/pull/52) (JS - `window.pageYOffset/pageXOffset/scrollX/scrollY` double)
* [moebius#53](https://github.com/MoonchildProductions/moebius/pull/53) (HTML - input - dynamic `maxlength`)
* [moebius#56](https://github.com/MoonchildProductions/moebius/pull/56) (DataTransfer - pasting image from clipboard)
* ~~[moebius#62](https://github.com/MoonchildProductions/moebius/pull/62) (Security - TLS 1.3 - base - 2/2)~~
  * ~~\+ [Bug 1420060](https://bugzilla.mozilla.org/show_bug.cgi?id=1420060)~~
    * ~~[UXP#15#issuecomment-364631782](https://github.com/MoonchildProductions/UXP/issues/15#issuecomment-364631782)~~
    * ~~[UXP@commit#8781f745556be5d7402d0f3adc67ecfe32fe04a0](https://github.com/MoonchildProductions/UXP/commit/8781f745556be5d7402d0f3adc67ecfe32fe04a0)~~
    * ~~[UXP@commit#f1a0f0a56fdd0fc39f255174ce08c06b91c66c94](https://github.com/MoonchildProductions/UXP/commit/f1a0f0a56fdd0fc39f255174ce08c06b91c66c94)~~
    * ~~[UXP@commit#a910f57af64271e391c1fb33cbdd97da1ddfe2d6](https://github.com/MoonchildProductions/UXP/commit/a910f57af64271e391c1fb33cbdd97da1ddfe2d6)~~
  * ~~[UXP@commit#b884cfd05e35ba96f26a864408d9cd67b913a13b](https://github.com/MoonchildProductions/UXP/commit/71119b4926181014e35094de9b8c48ed87be446c)~~
* [moebius#71](https://github.com/MoonchildProductions/moebius/pull/71) (DOM - Pointer Events)
* [moebius#73](https://github.com/MoonchildProductions/moebius/pull/73) (DOM - `window.requestIdleCallback`)
* [moebius#76](https://github.com/MoonchildProductions/moebius/pull/76) (JS - DOM - Selection API - crashes)
  * [Pale-Moon#1214](https://github.com/MoonchildProductions/Pale-Moon/pull/1214)
    * [Bug 1350972](https://bugzilla.mozilla.org/show_bug.cgi?id=1350972)
* ~~[moebius#77](https://github.com/MoonchildProductions/moebius/pull/77) (JS - DOM - `document.onvisibilitychange`)~~
  * ~~[UXP@commit#4577efd50f8361ffa787d7fcba5f5894438f826c](https://github.com/MoonchildProductions/UXP/commit/4577efd50f8361ffa787d7fcba5f5894438f826c)~~
* ~~[moebius#78](https://github.com/MoonchildProductions/moebius/pull/78) (SVG v2 - support for radialGradient `fr` attribute)~~
  * ~~[UXP@commit#b736f53a13af48de08026b7c7e64275122af66e2](https://github.com/MoonchildProductions/UXP/commit/b736f53a13af48de08026b7c7e64275122af66e2)~~
* ~~[moebius#79](https://github.com/MoonchildProductions/moebius/pull/79) (CSS - grid - fit-content unexpectedly reserves space)~~
  * ~~[UXP@commit#017797de494cffd76e31e62dbec3234ecabfb75b](https://github.com/MoonchildProductions/UXP/commit/017797de494cffd76e31e62dbec3234ecabfb75b)~~
* ~~[moebius#80](https://github.com/MoonchildProductions/moebius/pull/80) (CSS - linear-gradient - zero angle value)~~
  * ~~[UXP@commit#505edf1ba4f6907c236b4876eefea606fa7b9cd0](https://github.com/MoonchildProductions/UXP/commit/505edf1ba4f6907c236b4876eefea606fa7b9cd0)~~
* ~~[moebius#81](https://github.com/MoonchildProductions/moebius/pull/81) (JS - RegExp - match updated spec for `/\b/iu` and `/\B/iu`)~~
  * ~~\+ [Bug 1320121](https://bugzilla.mozilla.org/show_bug.cgi?id=1320121)~~
  * ~~[UXP@commit#b392e6d2ea60191615771900690b37b52b47bcd3](https://github.com/MoonchildProductions/UXP/commit/b392e6d2ea60191615771900690b37b52b47bcd3)~~
  * ~~[UXP@commit#70a4d7e010785cf1857510aed711282b25f0c659](https://github.com/MoonchildProductions/UXP/commit/70a4d7e010785cf1857510aed711282b25f0c659)~~
* ~~[moebius#82](https://github.com/MoonchildProductions/moebius/pull/82) (CSS - grid - intristic content with `overflow:auto` overlaps)~~
  * ~~[UXP@commit#920519e7c56a08f743e5230e8db30f635f5f7cf5](https://github.com/MoonchildProductions/UXP/commit/920519e7c56a08f743e5230e8db30f635f5f7cf5)~~
* ~~[moebius#83](https://github.com/MoonchildProductions/moebius/pull/83) (CSS - grid - transferred `min-size` contribution of percentage size grid item)~~
  * ~~[UXP@commit#76e1c016a32cb8cee6f5a0a0012fe512570da1eb](https://github.com/MoonchildProductions/UXP/commit/76e1c016a32cb8cee6f5a0a0012fe512570da1eb)~~
* ~~[moebius#84](https://github.com/MoonchildProductions/moebius/pull/84) (HTML - forms - CSS - inline-block with a `display:block` `<input>` child element)~~
  * ~~[UXP@commit#092c61f6e68971a62822532e12dc45ba54c9a713](https://github.com/MoonchildProductions/UXP/commit/092c61f6e68971a62822532e12dc45ba54c9a713)~~
* ~~[moebius#88](https://github.com/MoonchildProductions/moebius/pull/88) (HTML - support for the `labels` attribute)~~
  * ~~[UXP@commit#6be9e507077bfdd2b8c82c203cf70f010ecce086](https://github.com/MoonchildProductions/UXP/commit/6be9e507077bfdd2b8c82c203cf70f010ecce086)~~
  * ~~[UXP@commit#ea44e60b7ed5f674b6de65fad669ac43a45438cc](https://github.com/MoonchildProductions/UXP/commit/ea44e60b7ed5f674b6de65fad669ac43a45438cc)~~
  * [UXP#commitcomment-28047433](https://github.com/MoonchildProductions/UXP/commit/6be9e507077bfdd2b8c82c203cf70f010ecce086#commitcomment-28047433)
* [moebius#89](https://github.com/MoonchildProductions/moebius/pull/89) (JS - DOM - support for `animationcancel` event)
  * \+ [Bug 1202333](https://bugzilla.mozilla.org/show_bug.cgi?id=1202333)
  * \+ [Bug 1264125](https://bugzilla.mozilla.org/show_bug.cgi?id=1264125)
  * Currently not implemented: [UXP#55](https://github.com/MoonchildProductions/UXP/issues/55)
    * [UXP@tree#js_dom_animationcancel_1](https://github.com/janekptacijarabaci/UXP/tree/js_dom_animationcancel_1)
* [moebius#90](https://github.com/MoonchildProductions/moebius/pull/90) (CSS - support for `text-justify` property)
  * \+ [Bug 1321022](https://bugzilla.mozilla.org/show_bug.cgi?id=1321022)
  * \+ [Bug 1321512](https://bugzilla.mozilla.org/show_bug.cgi?id=1321512)
  * \+ [Bug 1321031](https://bugzilla.mozilla.org/show_bug.cgi?id=1321031)
  * \+ [Bug 1331683](https://bugzilla.mozilla.org/show_bug.cgi?id=1331683)
  * \+ [Bug 1342315](https://bugzilla.mozilla.org/show_bug.cgi?id=1342315)
* [moebius#92](https://github.com/MoonchildProductions/moebius/pull/92) (HTML - input - support for `datetime` - 2/2)
* ~~[moebius#97](https://github.com/MoonchildProductions/moebius/pull/97) (JS - Object - TypeError mentioning file and property name)~~
  * ~~[UXP@commit#c43c8f17629f2dde26f91d69f241fa7bd2165dab](https://github.com/MoonchildProductions/UXP/commit/c43c8f17629f2dde26f91d69f241fa7bd2165dab)~~
* ~~[moebius#99](https://github.com/MoonchildProductions/moebius/pull/99) (CSP 2 - ignore `(x-)frame-options` if CSP with frame-ancestors directive exists)~~
  * ~~[UXP@commit#62d535967977ea64884e4418d78f1dc245e682e1](https://github.com/MoonchildProductions/UXP/commit/62d535967977ea64884e4418d78f1dc245e682e1)~~
* ~~[moebius#100](https://github.com/MoonchildProductions/moebius/pull/100) (CSP - missing spec on `upgrade-insecure-requests`)~~
  * ~~[UXP@commit#a06ce3f03b260d59199dba7e01ea8afb3de1ef59](https://github.com/MoonchildProductions/UXP/commit/a06ce3f03b260d59199dba7e01ea8afb3de1ef59)~~
* ~~[moebius#101](https://github.com/MoonchildProductions/moebius/pull/101) (CSP 3 - `nonce` attribute applied to `<img>`)~~
  * ~~[UXP@commit#b4dac5093a75a024643b93aef88758770df73c55](https://github.com/MoonchildProductions/UXP/commit/b4dac5093a75a024643b93aef88758770df73c55)~~
* ~~[moebius#102](https://github.com/MoonchildProductions/moebius/pull/102) (CSP 2/3 - IDN in `connect-src`; CSP - `connect-src` `self` (`https:`, `wss:`))~~
  * ~~[UXP@commit#cdcfbde10dbcf0fab0630d5ee0146be45d7a6572](https://github.com/MoonchildProductions/UXP/commit/cdcfbde10dbcf0fab0630d5ee0146be45d7a6572)~~
  * ~~[UXP@commit#896e23c20eba71bffa77cb0874b9b341e1b6c264](https://github.com/MoonchildProductions/UXP/commit/896e23c20eba71bffa77cb0874b9b341e1b6c264)~~
* [moebius#106](https://github.com/MoonchildProductions/moebius/pull/106) (SVG - CanvasImageSource)
* ~~[moebius#109](https://github.com/MoonchildProductions/moebius/pull/109) (Plugins - cross-origin iframe hides Flash from `navigator.plugins` even)~~
  * ~~[UXP@commit#6bb68deb2a1de8e2a54ffb6cfefa2d6eebb883ef](https://github.com/MoonchildProductions/UXP/commit/6bb68deb2a1de8e2a54ffb6cfefa2d6eebb883ef)~~
* [moebius#110](https://github.com/MoonchildProductions/moebius/pull/110) (HTML - input - datetime - Datepicker shows incorrect month)
* [moebius#119](https://github.com/MoonchildProductions/moebius/pull/119) ((Windows) Security - Certificate Stores - NSSCertDBTrustDomain allows end-entities)
* [moebius#121](https://github.com/MoonchildProductions/moebius/pull/121) (JS - DOM - Selection API - `getSelection()`)
* [moebius#123](https://github.com/MoonchildProductions/moebius/pull/123) (JS - DOM - Events - support for createEvent(`FocusEvent`))
* [moebius#132](https://github.com/MoonchildProductions/moebius/pull/132) (URL parser - don't allow empty host name)
* [moebius#133](https://github.com/MoonchildProductions/moebius/pull/133) (URL parser - stop preserving empty passwords)
* [moebius#136](https://github.com/MoonchildProductions/moebius/pull/136) (URL parser - don't allow empty host name - follow up)
* [moebius#137](https://github.com/MoonchildProductions/moebius/pull/137) (URL parser - stop preserving empty passwords - follow up)
* [moebius#138](https://github.com/MoonchildProductions/moebius/pull/138) (DOM - elements - optimize operations on root of deeply-nested frame tree)
* [moebius#140](https://github.com/MoonchildProductions/moebius/pull/140) (Fetch - headers should sort and combine)
* [moebius#146](https://github.com/MoonchildProductions/moebius/pull/146) (Build - `--enable-debug` - some warnings)
* [moebius#157](https://github.com/MoonchildProductions/moebius/pull/157) (DOM - the Performance Observer)
* [moebius#158](https://github.com/MoonchildProductions/moebius/pull/158) (DOM - the Performance Resource Timing - 1/2)
* [moebius#159](https://github.com/MoonchildProductions/moebius/pull/159) (CSP - support for `frame-ancestors` in `Content-Security-Policy-Report-Only`)
* [moebius#161](https://github.com/MoonchildProductions/moebius/pull/161) (DOM - the Performance Resource Timing - 2/2)
* ~~[moebius#169](https://github.com/MoonchildProductions/moebius/pull/169) (CSP 3 - support for `worker-src`)~~
  * ~~[UXP@commit#c3039dadd95f5487e84311a9719604fa901aacd7](https://github.com/MoonchildProductions/UXP/commit/c3039dadd95f5487e84311a9719604fa901aacd7)~~
* [moebius#187](https://github.com/MoonchildProductions/moebius/pull/187) (DOM - `nsIContentPolicy` - context (document))
* [moebius#191](https://github.com/MoonchildProductions/moebius/pull/191) (HTML - table - editor (contenteditable))
* [moebius#195](https://github.com/MoonchildProductions/moebius/pull/195) (DOM - PointerEvent)
* ~~[moebius#211](https://github.com/MoonchildProductions/moebius/pull/211) (HTTP - two (and more) extensions together - http resume - crashes)~~
  * ~~[UXP@commit#83c4b04a70d2319d4c292e7aa0c8872e7c1cd7fa](https://github.com/MoonchildProductions/UXP/commit/83c4b04a70d2319d4c292e7aa0c8872e7c1cd7fa)~~
* [moebius#223](https://github.com/MoonchildProductions/moebius/pull/223) (DOM - consider blocking top level window data: URIs - 1/5)
* [moebius#224](https://github.com/MoonchildProductions/moebius/pull/224) (DOM - consider blocking top level window data: URIs - 2/5)
* [moebius#226](https://github.com/MoonchildProductions/moebius/pull/226) (DOM - consider blocking top level window data: URIs - 3/5)
* [moebius#230](https://github.com/MoonchildProductions/moebius/pull/230) (DOM - consider blocking top level window data: URIs - 4/5)
* [moebius#231](https://github.com/MoonchildProductions/moebius/pull/231) (DOM - consider blocking top level window data: URIs - 5/5)
* [moebius#243](https://github.com/MoonchildProductions/moebius/pull/243) (XPCOM - `exportFunction()` - wrong `.length` attribute)
* [UXP@tree#js_location_hash_1](https://github.com/janekptacijarabaci/UXP/tree/js_location_hash_1) (JS - location.hash - no escape single quote)
  * [Bug 1386683](https://bugzilla.mozilla.org/show_bug.cgi?id=1386683)
* [UXP@tree#js_array_values_1](https://github.com/janekptacijarabaci/UXP/tree/js_array_values_1) (JS - support for `Array.prototype.values()`)
  * [Bug 1420101](https://bugzilla.mozilla.org/show_bug.cgi?id=1420101)
* [ECMAScript 6 - Iterator closing; Bug 1147371: Implement IteratorClose](https://bugzilla.mozilla.org/show_bug.cgi?id=1147371)
  * \+ [Bug 1204028](https://bugzilla.mozilla.org/show_bug.cgi?id=1204028)
    * \+ [Bug 1322314](https://bugzilla.mozilla.org/show_bug.cgi?id=1322314)
``` javascript
({a: (console.log("lhs"), {}).a} = {get a(){console.log("rhs")}})

/*
Actual results:

`rhs - lhs`

Expected results:

`lhs - rhs`
*/
```
  * \+ [Bug 1310155](https://bugzilla.mozilla.org/show_bug.cgi?id=1310155)
    * ...dependencies
  * \+ [Bug 1286505](https://bugzilla.mozilla.org/show_bug.cgi?id=1286505)
    * ...dependencies
  * \+ [Bug 1331444](https://bugzilla.mozilla.org/show_bug.cgi?id=1331444)
  * \+ [Bug 1332155](https://bugzilla.mozilla.org/show_bug.cgi?id=1332155)
  * \+ [Bug 1332881](https://bugzilla.mozilla.org/show_bug.cgi?id=1332881)
``` javascript
function assertEq(a, b) {
  console.log(a.toString() + " == " + b + ": " + (a == b));
}

var a = (function () {
    for (var x in [0]) {
        try {} finally {
            return 11;
        }
    }
})();
assertEq(a, 11);

var b = (function () {
    for (var x of [0]) {
        try {} finally {
            return 12;
        }
    }
})();
assertEq(b, 12);

var c = (function () {
    for (var x in [0]) {
        for (var y of [0]) {
            try {} finally {
                return 13;
            }
        }
    }
})();
assertEq(c, 13);

var d = (function () {
    for (var x in [0]) {
        for (var y of [0]) {
            try {} finally {
                for (var z in [0]) {
                    for (var w of [0]) {
                        try {} finally {
                            return 14;
                        }
                    }
                }
            }
        }
    }
})();
assertEq(d, 14);

/*
Actual results:

[crash]

Expected results:

11 == 11: true
12 == 12: true
13 == 13: true
14 == 14: true
*/
```
  * \+ [Bug 1334799](https://bugzilla.mozilla.org/show_bug.cgi?id=1334799)
``` javascript
function assertEq(a, b) {
  console.log(a.toString() + " == " + b + ": " + (a == b));
}

var called = 0;
function reset() {
  called = 0;
}
var obj = {
  [Symbol.iterator]() {
    return {
      next() {
        return { value: 10, done: false };
      },
      return() {
        called++;
        return {};
      }
    };
  }
};

var a = (function () {
    for (var x in [0]) {
        try {} finally {
            return 11;
        }
    }
})();
assertEq(a, 11);

reset();
var b = (function () {
    for (var x of obj) {
        try {} finally {
            return 12;
        }
    }
})();
assertEq(called, 1);
assertEq(b, 12);

reset();
var c = (function () {
    for (var x in [0]) {
        for (var y of obj) {
            try {} finally {
                return 13;
            }
        }
    }
})();
assertEq(called, 1);
assertEq(c, 13);

reset();
var d = (function () {
    for (var x in [0]) {
        for (var y of obj) {
            try {} finally {
                for (var z in [0]) {
                    for (var w of obj) {
                        try {} finally {
                            return 14;
                        }
                    }
                }
            }
        }
    }
})();
assertEq(called, 2);
assertEq(d, 14);

/*
Actual results:

[crash]

Expected results:

11 == 11: true
1 == 1: true
12 == 12: true
1 == 1: true
13 == 13: true
2 == 2: true
14 == 14: true
*/
```
  * \+ [Bug 1322069](https://bugzilla.mozilla.org/show_bug.cgi?id=1322069)
  * \+ [Bug 1333946](https://bugzilla.mozilla.org/show_bug.cgi?id=1333946)
  * \+ [Bug 1335996](https://bugzilla.mozilla.org/show_bug.cgi?id=1335996)
  * \+ [Bug 1338796](https://bugzilla.mozilla.org/show_bug.cgi?id=1338796)
``` javascript
var iterable = {
    [Symbol.iterator]() {
        return {
            next(x) {
                console.log("NEXT called");
                return { done: false };
            },
            return(x) {
                console.log("RETURN called");
                return { done: true };
            },
            throw(e) {
                console.log("THROW called");
                throw e;
            },
        };
    }
};

function* y() {
    yield* iterable;
}

var g1 = y();
g1.next();
try { g1.throw(); } catch (e) { }

/*
Actual results:

NEXT called
THROW called
RETURN called

Expected results:

NEXT called
THROW called
*/
```
  * \+ [Bug 1341339](https://bugzilla.mozilla.org/show_bug.cgi?id=1341339)
  * \+ [Bug 1346862](https://bugzilla.mozilla.org/show_bug.cgi?id=1346862)
    * \+ [Bug 1344753](https://bugzilla.mozilla.org/show_bug.cgi?id=1344753)
    * \+ [Bug 1343072](https://bugzilla.mozilla.org/show_bug.cgi?id=1343072)
    * \+ [Bug 1342553](https://bugzilla.mozilla.org/show_bug.cgi?id=1342553)
      * \+ [Bug 1331585](https://bugzilla.mozilla.org/show_bug.cgi?id=1331585)
      * \+ [Bug 1334314](https://bugzilla.mozilla.org/show_bug.cgi?id=1334314)
``` javascript
// 1331585
function assertEq(a, b) {
  console.log(a.toString() + " == " + b + ": " + (a == b));
}

function assertThrowsValue(a, b) {
  try {
    a();
  } catch (e) {
    console.log(e + " == " + b + ": " + (e == b));
  }
}

function throwlhs() {
  throw "in lhs";
}

function makeIterator(overrides) {
  var iterator = {
    next: function() {
      if (overrides && overrides.next)
        return overrides.next();
      return { done: false };
    },
    return: function() {
      if (overrides && overrides.ret)
        return overrides.ret();
      return { done: true };
    }
  };

  return function() { return iterator; };
};

    var returnCalled = 0;
    var returnCalledExpected = 0;
    var iterable = {};    
    // throw in lhs ref calls IteratorClose with falsy "done".
    iterable[Symbol.iterator] = makeIterator({
        next: function() {
            // "done" is undefined.
            return {};
        },
        ret: function() {
            returnCalled++;
            return {};
        }
    });
    assertThrowsValue(function() {
        0, [...{}[throwlhs()]] = iterable;
    }, "in lhs");
    assertEq(returnCalled, ++returnCalledExpected);

/*
Actual results:
Expected results:

in lhs == in lhs: true
3 == 3: true
*/
```
``` javascript
// 1346862
function assertEq(a, b) {
  console.log(a.toString() + " == " + b + ": " + (a == b));
}

function assertThrowsValue(a, b) {
  try {
    a();
  } catch (e) {
    console.log(e + " == " + b + ": " + (e == b));
  }
}

function makeIterator(overrides) {
  var iterator = {
    next: function() {
      if (overrides && overrides.next)
        return overrides.next();
      return { done: false };
    },
    return: function() {
      if (overrides && overrides.ret)
        return overrides.ret();
      return { done: true };
    }
  };

  return function() { return iterator; };
};

    var returnCalled = 0;
    var returnCalledExpected = 0;
    var catchEntered = 0;
    var finallyEntered = 0;
    var finallyEnteredExpected = 0;
    var iterable = {};
    iterable[Symbol.iterator] = makeIterator({
        ret: function() {
            returnCalled++;
            throw 42;
        }
    });

    // inner try cannot catch IteratorClose throwing
    assertThrowsValue(function() {
        for (var x of iterable) {
            try {
                return;
            } catch (e) {
                catchEntered++;
            } finally {
                finallyEntered++;
            }
        }
    }, 42);
    assertEq(returnCalled, ++returnCalledExpected);
    assertEq(catchEntered, 0);
    assertEq(finallyEntered, ++finallyEnteredExpected);

/*
Actual results:
Expected results:

42 == 42: true
1 == 1: true
0 == 0: true
1 == 1: true
*/
```
  * \+ [Bug 1357075](https://bugzilla.mozilla.org/show_bug.cgi?id=1357075)
``` javascript
var iterable = {};
var iterator = {
  return: 1
};
iterable[Symbol.iterator] = function() {
  return iterator;
};
for ([ class get {} ().iterator ] of [iterable]) {}

/*
Actual results:

[crash]

Expected results:

TypeError: 1 is not a function
*/
```
  * \+ [Bug 1360839](https://bugzilla.mozilla.org/show_bug.cgi?id=1360839)
``` javascript
function* wrap() {
  let iter = {
    [Symbol.iterator]() {
      return this;
    },
    next() {
      return { value: 10, done: false };
    },
    return() {
      console.log("return is called");
      return {};
    }
  };
  for (const i of iter) {
    yield i;
  }
}
for (const i of wrap()) {
  break;
}

/*
Actual results:
Expected result:

"return is called"
*/
```
``` javascript
// ALL
function assertEq(a, b) {
  console.log(a.toString() + " == " + b + ": " + (a == b));
}

function assertThrowsInstanceOf(a, b) {
  try {
    a();
    console.log(a + " - " + b + ": false");
  } catch (e) {
    console.log(a + " - " + b + "?: " + e.name);
  }
}

function assertThrowsValue(a, b) {
  try {
    a();
  } catch (e) {
    console.log(e + " == " + b + ": " + (e == b));
  }
}

function makeIterator(overrides) {
  var iterator = {
    next: function() {
      if (overrides && overrides.next)
        return overrides.next();
      return { done: false };
    },
    return: function() {
      if (overrides && overrides.ret)
        return overrides.ret();
      return { done: true };
    }
  };

  return function() { return iterator; };
};

    var returnCalled = 0;
    var returnCalledExpected = 0;
    var iterable = {};
    iterable[Symbol.iterator] = makeIterator({
        ret: function() {
            returnCalled++;
            return {};
        }
    });

    // break calls iter.return
    for (var x of iterable)
        break;
    assertEq(returnCalled, ++returnCalledExpected);

    // throw in body calls iter.return
    assertThrowsValue(function() {
        for (var x of iterable)
            throw "in body";
    }, "in body");
    assertEq(returnCalled, ++returnCalledExpected);

    // throw in lhs ref calls iter.return
    function throwlhs() {
        throw "in lhs";
    }
    assertThrowsValue(function() {
        for ((throwlhs()) of iterable)
            continue;
    }, "in lhs");
    assertEq(returnCalled, ++returnCalledExpected);

    // throw in iter.return doesn't re-call iter.return
    iterable[Symbol.iterator] = makeIterator({
        ret: function() {
            returnCalled++;
            throw "in iter.return";
        }
    });
    assertThrowsValue(function() {
        for (var x of iterable)
            break;
    }, "in iter.return");
    assertEq(returnCalled, ++returnCalledExpected);

    // throw in iter.next doesn't call IteratorClose
    iterable[Symbol.iterator] = makeIterator({
        next: function() {
            throw "in next";
        }
    });
    assertThrowsValue(function() {
        for (var x of iterable)
            break;
    }, "in next");
    assertEq(returnCalled, returnCalledExpected);

    // "return" must return an Object.
    iterable[Symbol.iterator] = makeIterator({
        ret: function() {
            returnCalled++;
            return 42;
        }
    });
    assertThrowsInstanceOf(function() {
        for (var x of iterable)
            break;
    }, TypeError);
    assertEq(returnCalled, ++returnCalledExpected);

    // continue doesn't call iter.return for the loop it's continuing
    var i = 0;
    iterable[Symbol.iterator] = makeIterator({
        next: function() {
            return { done: i++ > 5 };
        },
        ret: function() {
            returnCalled++;
            return {};
        }
    });
    for (var x of iterable)
        continue;
    assertEq(returnCalled, returnCalledExpected);

    // continue does call iter.return for loops it skips
    i = 0;
    L: do {
        for (var x of iterable)
            continue L;
    } while (false);
    assertEq(returnCalled, ++returnCalledExpected);

/*
Actual results:

0 == 1: false
in body == in body: true
0 == 2: false
in lhs == in lhs: true
0 == 3: false
0 == 4: false
in next == in next: true
0 == 4: false
function () {
        for (var x of iterable)
            break;
    } - function TypeError() {
    [native code]
}: false
0 == 5: false
0 == 6: false

Expected results:

1 == 1: true
in body == in body: true
2 == 2: true
in lhs == in lhs: true
3 == 3: true
in iter.return == in iter.return: true
4 == 4: true
in next == in next: true
4 == 4: true
function () {
        for (var x of iterable)
            break;
    } - function TypeError() {
    [native code]
}?: TypeError
5 == 5: true
6 == 6: true
*/
```
* [UXP@tree#js_regexp_lastindex_1](https://github.com/janekptacijarabaci/UXP/tree/js_regexp_lastindex_1) (JS - Implement RegExp.lastIndex changes)
  * [Bug 1317397](https://bugzilla.mozilla.org/show_bug.cgi?id=1317397)
    * [Bug 1343375](https://bugzilla.mozilla.org/show_bug.cgi?id=1343375)
``` javascript
function assertEq(a, b) {
  console.log(a.toString() + " == " + b + ": " + (a == b));
}

function assertThrowsInstanceOf(a, b) {
  try {
    a();
    console.log(a + " - " + b + ": false");
  } catch (e) {
    console.log(a + " - " + b + "?: " + e.name);
  }
}

// RegExp.prototype[Symbol.search]: Test lastIndex changes for ES2017.

// RegExp-like class to test the RegExp method slow paths.
class DuckRegExp extends RegExp {
    constructor(pattern, flags) {
        return Object.create(DuckRegExp.prototype, {
            regExp: {
                value: new RegExp(pattern, flags)
            },
            lastIndex: {
                value: 0, writable: true, enumerable: false, configurable: false
            }
        });
    }

    exec(...args) {
        this.regExp.lastIndex = this.lastIndex;
        try {
            return this.regExp.exec(...args);
        } finally {
            if (this.global || this.sticky)
                this.lastIndex = this.regExp.lastIndex;
        }
    }

    get source() { return this.regExp.source; }

    get global() { return this.regExp.global; }
    get ignoreCase() { return this.regExp.ignoreCase; }
    get multiline() { return this.regExp.multiline; }
    get sticky() { return this.regExp.sticky; }
    get unicode() { return this.regExp.unicode; }
}

// Test various combinations of:
// - Pattern matches or doesn't match
// - Global and/or sticky flag is set.
// - lastIndex exceeds the input string length
// - lastIndex is +-0
const testCasesNotPositiveZero = [
    { regExp: /a/,  lastIndex: -1, input: "a" },
    { regExp: /a/g, lastIndex: -1, input: "a" },
    { regExp: /a/y, lastIndex: -1, input: "a" },

    { regExp: /a/,  lastIndex: 100, input: "a" },
    { regExp: /a/g, lastIndex: 100, input: "a" },
    { regExp: /a/y, lastIndex: 100, input: "a" },

    { regExp: /a/,  lastIndex: -1, input: "b" },
    { regExp: /a/g, lastIndex: -1, input: "b" },
    { regExp: /a/y, lastIndex: -1, input: "b" },

    { regExp: /a/,  lastIndex: -0, input: "a" },
    { regExp: /a/g, lastIndex: -0, input: "a" },
    { regExp: /a/y, lastIndex: -0, input: "a" },

    { regExp: /a/,  lastIndex: -0, input: "b" },
    { regExp: /a/g, lastIndex: -0, input: "b" },
    { regExp: /a/y, lastIndex: -0, input: "b" },
];

const testCasesPositiveZero = [
    { regExp: /a/,  lastIndex: 0, input: "a" },
    { regExp: /a/g, lastIndex: 0, input: "a" },
    { regExp: /a/y, lastIndex: 0, input: "a" },

    { regExp: /a/,  lastIndex: 0, input: "b" },
    { regExp: /a/g, lastIndex: 0, input: "b" },
    { regExp: /a/y, lastIndex: 0, input: "b" },
];

const testCases = [...testCasesNotPositiveZero, ...testCasesPositiveZero];

for (let Constructor of [RegExp, DuckRegExp]) {
    // Basic test.
    for (let {regExp, lastIndex, input} of testCases) {
        let re = new Constructor(regExp);
        re.lastIndex = lastIndex;
        re[Symbol.search](input);
        assertEq(re.lastIndex, lastIndex);
    }

    // Test when lastIndex is non-writable and not positive zero.
    for (let {regExp, lastIndex, input} of testCasesNotPositiveZero) {
        let re = new Constructor(regExp);
        Object.defineProperty(re, "lastIndex", { value: lastIndex, writable: false });
        assertThrowsInstanceOf(() => re[Symbol.search](input), "TypeError");
        assertEq(re.lastIndex, lastIndex);
    }

    // Test when lastIndex is non-writable and positive zero.
    for (let {regExp, lastIndex, input} of testCasesPositiveZero) {
        let re = new Constructor(regExp);
        Object.defineProperty(re, "lastIndex", { value: lastIndex, writable: false });
        if (re.global || re.sticky) {
            assertThrowsInstanceOf(() => re[Symbol.search](input), "TypeError");
        } else {
            re[Symbol.search](input);
        }
        assertEq(re.lastIndex, lastIndex);
    }
}

/*
Actual results:

Exception: TypeError: "lastIndex" is read-only

Expected results:

-1 == -1: true
100 == 100: true
-1 == -1: true
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
100 == 100: true
() => re[Symbol.search](input) - TypeError?: TypeError
100 == 100: true
() => re[Symbol.search](input) - TypeError?: TypeError
100 == 100: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
Scratchpad/3:2:3
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
Scratchpad/3:2:3
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
-1 == -1: true
100 == 100: true
-1 == -1: true
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
100 == 100: true
() => re[Symbol.search](input) - TypeError?: TypeError
100 == 100: true
() => re[Symbol.search](input) - TypeError?: TypeError
100 == 100: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
-1 == -1: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
() => re[Symbol.search](input) - TypeError?: TypeError
0 == 0: true
*/
```
* [ECMAScript 2018 (Draft); Bug 1317375: Implement "Template Literals Revision / Lifting Template Literal Restriction" ECMAScript proposal](https://bugzilla.mozilla.org/show_bug.cgi?id=1317375)
``` javascript
function latex(str) { 
  return { "cooked": str[0], "raw": str.raw[0] }
} 
console.log(latex`\unicode`);

/*
Actual results:

Exception: SyntaxError: malformed Unicode character escape sequence

Expected results:

{ cooked: undefined, raw: "\\unicode" }
*/
```
* [ECMAScript 2018 (Draft); Bug 1019116: Add finally method to Promises](https://bugzilla.mozilla.org/show_bug.cgi?id=1019116)
* [ECMAScript Next; Bug 1380881: Implement optional catch binding proposal](https://bugzilla.mozilla.org/show_bug.cgi?id=1380881)
* [ECMAScript Next; Bug 1421398: Implement `Array.prototype.flatten` and `Array.prototype.flatMap`](https://bugzilla.mozilla.org/show_bug.cgi?id=1421398)
* [ECMAScript Next; Bug 1434007: Implement `String.prototype.trimStart` and `String.prototype.trimEnd`](https://bugzilla.mozilla.org/show_bug.cgi?id=1434007)

---

## 5) Build warnings

* `[drive]:/[path]/browser/components/BrowserComponents.manifest: WARNING: no useful preprocessor directives found`
  * [UXP#moz.build](http://xref.palemoon.org/uxp-trunk/source/browser/components/moz.build#41)
* `[drive]:\[path]\toolkit\mozapps\webextensions\content/extensions.js: WARNING: no preprocessor directives found`
  * [UXP#jar.mn](https://github.com/MoonchildProductions/UXP/blob/TLS-1.3/toolkit/mozapps/webextensions/jar.mn#L10)
* `warning: interface 'nsISelectionPrivate' is scriptable but derives from non-scriptable 'nsISelection', ../../../dist/idl/nsISelectionPrivate.idl`
  * [Bug 1216885](https://bugzilla.mozilla.org/show_bug.cgi?id=1216885)
  * [Bug 338865](https://bugzilla.mozilla.org/show_bug.cgi?id=338865)

---

## 6) Old UXP-task
* [Pale-Moon#335](https://github.com/MoonchildProductions/Pale-Moon/pull/335) (Download API)
* [Pale-Moon#583](https://github.com/MoonchildProductions/Pale-Moon/pull/583) (Plugin placeholder image/text)
* [Pale-Moon#588](https://github.com/MoonchildProductions/Pale-Moon/pull/588) (Print preview)
* [Pale-Moon#645](https://github.com/MoonchildProductions/Pale-Moon/pull/645) (DevTools: Storage)
* [Pale-Moon#669](https://github.com/MoonchildProductions/Pale-Moon/pull/669) (`about:licence`)
* ~~[Pale-Moon#736](https://github.com/MoonchildProductions/Pale-Moon/pull/736) (DevTools: Telemetry)~~
  * ~~Currently not implemented: [UXP#21](https://github.com/MoonchildProductions/UXP/issues/21)~~
* ~~[Pale-Moon#873](https://github.com/MoonchildProductions/Pale-Moon/pull/873) (Navigator - the useragent)~~
  * ~~[UXP@commit#3458dde44f5693ef2c1c2ff8b056fc1f4022701d](https://github.com/MoonchildProductions/UXP/commit/3458dde44f5693ef2c1c2ff8b056fc1f4022701d)~~
* [Pale-Moon#903](https://github.com/MoonchildProductions/Pale-Moon/pull/903) (Customizable toolbars)
* [Pale-Moon#975](https://github.com/MoonchildProductions/Pale-Moon/pull/975) (Customizable toolbars)
* [Pale-Moon#1049](https://github.com/MoonchildProductions/Pale-Moon/pull/1049) (`about:permissions`; ForgetAboutSite)
* [Pale-Moon#1069](https://github.com/MoonchildProductions/Pale-Moon/pull/1069) (`about:addons` - category icon)
* [Pale-Moon#1071](https://github.com/MoonchildProductions/Pale-Moon/pull/1071) (Plugins - CSS)
* ~~[Pale-Moon#1164](https://github.com/MoonchildProductions/Pale-Moon/pull/1164) (JS - `SourceMap` header)~~
  * ~~[moebius@commit#f4ea3af0c881dd9242d1c21dd2e83b9c8b0b6b0e](https://github.com/MoonchildProductions/moebius/commit/f4ea3af0c881dd9242d1c21dd2e83b9c8b0b6b0e)~~
  * ~~[UXP@commit#d795f4c2c2dfee7d6c1f86116e3213c8cd7c109f](https://github.com/MoonchildProductions/UXP/commit/d795f4c2c2dfee7d6c1f86116e3213c8cd7c109f)~~
