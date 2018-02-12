## 0) Native in [moebius](https://github.com/MoonchildProductions/moebius)
* [Pale-Moon#1055](https://github.com/MoonchildProductions/Pale-Moon/pull/1055) (Core: Security - TLS 1.3 - base)
  * [Bug 1340164](https://bugzilla.mozilla.org/show_bug.cgi?id=1340164)
* [Pale-Moon#1173](https://github.com/MoonchildProductions/Pale-Moon/pull/1173) (Application/Toolkit: Unsafe "instanceof" negations)
* [Pale-Moon#1175](https://github.com/MoonchildProductions/Pale-Moon/pull/1175) (Core: UI Events - auxclick)
  * [Bug 1304044](https://bugzilla.mozilla.org/show_bug.cgi?id=1304044)
* [Pale-Moon#1203](https://github.com/MoonchildProductions/Pale-Moon/pull/1203) (Application/Toolkit: Places - livemarks - menulist.xml)
  * [Bug 1142224](https://bugzilla.mozilla.org/show_bug.cgi?id=1142224)
* ~~[Bug 1323193](https://bugzilla.mozilla.org/show_bug.cgi?id=1323193) (DevTools: Inspector - Markup View)~~
  * ~~[UXP#5](https://github.com/MoonchildProductions/UXP/pull/5)~~
* ~~[Bug 1323700](https://bugzilla.mozilla.org/show_bug.cgi?id=1323700) (DevTools: Inspector - CSS Path)~~
  * ~~[UXP#6](https://github.com/MoonchildProductions/UXP/pull/6)~~
* ~~[Bug 1310681](https://bugzilla.mozilla.org/show_bug.cgi?id=1310681) (DevTools: Inspector - css-color-4)~~
  * ~~[UXP#7](https://github.com/MoonchildProductions/UXP/pull/7)~~

## 1) Installer bustage

* [moebius#227](https://github.com/MoonchildProductions/moebius/issues/227)

* __\+__

* [UXP@tree#bustage_installer_1](https://github.com/janekptacijarabaci/UXP/tree/bustage_installer_1)
  * Are `Software\Mozilla\` and `Software\\Mozilla\\` correct?
    * [xref#"Software\\Mozilla\\"](http://xref.palemoon.org/uxp-trunk/search?string=Software%5C%5CMozilla%5C%5C&filter=%5E%5B%5E%5C0%5D*%24&tree=uxp-trunk)
    * [xref#"Software\\\\Mozilla\\\\"](http://xref.palemoon.org/uxp-trunk/search?string=Software%5C%5C%5C%5CMozilla%5C%5C%5C%5C&filter=%5E%5B%5E%5C0%5D*%24&tree=uxp-trunk)
  * [UXP@commit#3bcc6548c41f96878c8d0e0c8efe8632fcce16ba#commitcomment-27489981](https://github.com/MoonchildProductions/UXP/commit/3bcc6548c41f96878c8d0e0c8efe8632fcce16ba#commitcomment-27489981)

* __or__

* [moebius#98](https://github.com/MoonchildProductions/moebius/issues/98)
  * [moebius@commit#e1d8eea7a6f423c920324360eb54f61cb2cad363](https://github.com/MoonchildProductions/moebius/commit/e1d8eea7a6f423c920324360eb54f61cb2cad363)
* [moebius#104](https://github.com/MoonchildProductions/moebius/issues/104)
  * [moebius@commit#bdfbbe7916eaac5c52c79ccec93691312913e734](https://github.com/MoonchildProductions/moebius/commit/bdfbbe7916eaac5c52c79ccec93691312913e734)
* [moebius#170](https://github.com/MoonchildProductions/moebius/issues/170)
  * [moebius@commit#a1685e0e934c4cb1d6db29a030f6067608943e29](https://github.com/MoonchildProductions/moebius/commit/a1685e0e934c4cb1d6db29a030f6067608943e29)
* [moebius#271](https://github.com/MoonchildProductions/moebius/issues/271)
  * [moebius@commit#cdef1d75eabfe6927aa0f4e0c18869653c9f1955](https://github.com/MoonchildProductions/moebius/commit/cdef1d75eabfe6927aa0f4e0c18869653c9f1955)
  * [moebius@commit#a3dbd8e5b1da0277e6bee31d5ff560cd6645539e](https://github.com/MoonchildProductions/moebius/commit/a3dbd8e5b1da0277e6bee31d5ff560cd6645539e)
  * [moebius@commit#2f2a5041bea1a9ebd17f0cc465ba10ae64267bd5](https://github.com/MoonchildProductions/moebius/commit/2f2a5041bea1a9ebd17f0cc465ba10ae64267bd5)

## 2) Application/Toolkit, DevTools
* https://github.com/MoonchildProductions/moebius/pull/30 (Application/Toolkit: ForgetAboutSite; + fix: tests)
* https://github.com/MoonchildProductions/moebius/pull/37 (Application/Toolkit: ForgetAboutSite)
* https://github.com/MoonchildProductions/moebius/pull/40 (Application/Toolkit: Build - the updater)
  * https://github.com/MoonchildProductions/Pale-Moon/commit/61ce72d7ad1702a784960680e1f4bff16db53a04
* https://github.com/MoonchildProductions/moebius/pull/41 (Application/Toolkit: Places - bookmarks)
* https://github.com/MoonchildProductions/moebius/pull/42 (Application/Toolkit: about:license)
* https://github.com/MoonchildProductions/moebius/pull/43 (DevTools: Network - "Copy as cURL")
* https://github.com/MoonchildProductions/moebius/pull/46 (Application/Toolkit: Notifications - Desktop Notifications)
* https://github.com/MoonchildProductions/moebius/pull/47 (Application/Toolkit: Crypto Services (utils) - SHA224-512)
* https://github.com/MoonchildProductions/moebius/pull/50 (DevTools: Scratchpad - "Reload and Run")
* https://github.com/MoonchildProductions/moebius/pull/54 (DevTools: Inspector - tooltip get element width/height)
* https://github.com/MoonchildProductions/moebius/pull/55 (DevTools: gcli commands - cookie; + fix typo: `gcli.` vs. `l10n.`)
  * ~~\+ https://github.com/MoonchildProductions/moebius/commit/dbfcdcda8a4fa44d066469543743f6371801664a~~
  * ~~\+ https://github.com/MoonchildProductions/UXP/commit/56bd82c6fce2bce285baeec700a1eb3ecee2c7c6~~
* https://github.com/MoonchildProductions/moebius/pull/57 (Application/Toolkit: about:support - Copy text to clipboard)
* https://github.com/MoonchildProductions/moebius/pull/58 (DevTools: The cmd line - "-help")
* https://github.com/MoonchildProductions/moebius/pull/63 (DevTools: Network - proxy - remoteAddress)
* https://github.com/MoonchildProductions/moebius/pull/64 (Application/Toolkit: about:support - style clean up)
* https://github.com/MoonchildProductions/moebius/pull/65 (Application/Toolkit: about:... - throws an errors)
* https://github.com/MoonchildProductions/moebius/pull/68 (Application/Toolkit: Places - bookmarks - HTML export)
* https://github.com/MoonchildProductions/moebius/pull/69 (Application/Toolkit: Places - bookmarks - 0x80070057)
* https://github.com/MoonchildProductions/moebius/pull/70 (Application/Toolkit: Places - livemarks - 0x80070057)
* https://github.com/MoonchildProductions/moebius/pull/72 (tests: Marionette's DateTimeValue)
* ~~https://github.com/MoonchildProductions/moebius/pull/74 (DevTools: CSS - css-color-4 - fix typo)~~
* https://github.com/MoonchildProductions/moebius/pull/93 (DevTools: Network - transferred size, DOMContentLoaded and load)
* https://github.com/MoonchildProductions/moebius/pull/95 (DevTools: Inspector - data URL source links)
* https://github.com/MoonchildProductions/moebius/pull/108 (Application/Toolkit: about:preferences#general homepage)
* https://github.com/MoonchildProductions/moebius/pull/111 (Application/Toolkit: Places - bookmarks - the context menu)
* https://github.com/MoonchildProductions/moebius/pull/112 (DevTools: Browser Console - restore sessions)
* https://github.com/MoonchildProductions/moebius/pull/113 (DevTools: Network - security)
* https://github.com/MoonchildProductions/moebius/pull/116 (DevTools: Network - the secureConnectionStart/the PerformanceTiming)
* https://github.com/MoonchildProductions/moebius/pull/117 (Application/Toolkit: Login Manager Prompter - auth)
* https://github.com/MoonchildProductions/moebius/pull/118 (DevTools: Network - security)
* https://github.com/MoonchildProductions/moebius/pull/124 (DevTools: Style editor - StyleSheetsActor)
* https://github.com/MoonchildProductions/moebius/pull/126 (typo: In a comment)
* https://github.com/MoonchildProductions/moebius/pull/127 (DevTools: Network - security)
* https://github.com/MoonchildProductions/moebius/pull/144 (Application/Toolkit: The cmd line - "-migration -p")
* https://github.com/MoonchildProductions/moebius/pull/154 (Application/Toolkit: Notifications - user settings)
* https://github.com/MoonchildProductions/moebius/pull/162 (DevTools: Throws an error - "String contains an invalid character"))
* https://github.com/MoonchildProductions/moebius/pull/166 (DevTools: gcli commands - screenshot - the vertical mode)
* https://github.com/MoonchildProductions/moebius/pull/167 (DevTools: Network - "Copy as cURL")
* https://github.com/MoonchildProductions/moebius/pull/184 (Application/Toolkit: The profile - resetting)
  * https://bugzilla.mozilla.org/show_bug.cgi?id=1122124
* https://github.com/MoonchildProductions/moebius/pull/205 (Application/Toolkit: The profile - resetting)
* https://github.com/MoonchildProductions/moebius/pull/209 (typo: Throws an error - CloudSync is not defined)
* https://github.com/MoonchildProductions/moebius/pull/228 (Application/Toolkit: 227 - above - Installer bustage)
* https://github.com/MoonchildProductions/moebius/pull/250 (DevTools: The cmd line - "-jsdebugger" - fix typo)
* https://github.com/MoonchildProductions/moebius/pull/255 (Application/Toolkit: Style clean up)
* https://github.com/MoonchildProductions/moebius/pull/256 (DevTools: The cmd line - "-help")
* https://github.com/MoonchildProductions/moebius/pull/257 (DevTool: The cmd line - "-browserconsole")
* https://github.com/MoonchildProductions/moebius/pull/290 (DevTools: Scratchpad - source-editor commands controller)
* https://github.com/MoonchildProductions/moebius/pull/302 (DevTools: Actors - tab - NS_BINDING_ABORTED)
* https://github.com/MoonchildProductions/moebius/pull/304 (Application/Toolkit: ReaderMode - don't try to use "doc" reference)
* https://github.com/MoonchildProductions/moebius/pull/323 (DevTools: Network - raw headers - the Status Line)
* https://github.com/MoonchildProductions/moebius/pull/337 (DevTools: Storage - remove all session cookies)
* https://github.com/MoonchildProductions/moebius/pull/339 (DevTools: Storage - add cookies, local and session storage)
* https://github.com/MoonchildProductions/moebius/pull/342 (DevTools: Storage - not sorted correctly)
* https://github.com/MoonchildProductions/moebius/pull/346 (DevTools: Storage - trim port from hosts)
* https://github.com/MoonchildProductions/moebius/pull/348 (DevTools: gcli commands - "help cmd" and "cmd refresh")
* https://github.com/MoonchildProductions/moebius/pull/350 (DevTools: Storage - don't display storage-sidebar)
* https://github.com/MoonchildProductions/moebius/pull/352 (DevTools: Network - "Open in New Tab")
* devtools_storage_refresh_1 (DevTools: Storage - refresh)
* https://bugzilla.mozilla.org/show_bug.cgi?id=1420982 (DevTools: Network - "Copy as cURL")

## 3) WebExtensions
* [moebius#217](https://github.com/MoonchildProductions/moebius/pull/217) (runtime.onMessageExternal/onConnectExternal)
* [moebius#219](https://github.com/MoonchildProductions/moebius/pull/219) (suggested_key is null / missing)
* [moebius#221](https://github.com/MoonchildProductions/moebius/pull/221) (shortcuts with space or numbers)
* [moebius#234](https://github.com/MoonchildProductions/moebius/pull/234) (tests: gecko vs. goanna)
* [moebius#238](https://github.com/MoonchildProductions/moebius/pull/328) (a sandboxName)

## 4) The core
* https://github.com/MoonchildProductions/moebius/pull/45
* https://github.com/MoonchildProductions/moebius/pull/49
* https://github.com/MoonchildProductions/moebius/pull/52
* https://github.com/MoonchildProductions/moebius/pull/53
* https://github.com/MoonchildProductions/moebius/pull/56
* https://github.com/MoonchildProductions/moebius/pull/62
  * \+ https://bugzilla.mozilla.org/show_bug.cgi?id=1420060
    * https://github.com/MoonchildProductions/UXP/issues/15#issuecomment-364631782
* https://github.com/MoonchildProductions/moebius/pull/71
* https://github.com/MoonchildProductions/moebius/pull/73
* https://github.com/MoonchildProductions/moebius/pull/76
  * https://github.com/MoonchildProductions/Pale-Moon/pull/1214
  * https://bugzilla.mozilla.org/show_bug.cgi?id=1350972
* https://github.com/MoonchildProductions/moebius/pull/77
* https://github.com/MoonchildProductions/moebius/pull/78
* https://github.com/MoonchildProductions/moebius/pull/79
* https://github.com/MoonchildProductions/moebius/pull/80
* https://github.com/MoonchildProductions/moebius/pull/81
* https://github.com/MoonchildProductions/moebius/pull/82
* https://github.com/MoonchildProductions/moebius/pull/83
* https://github.com/MoonchildProductions/moebius/pull/84
* https://github.com/MoonchildProductions/moebius/pull/88
* https://github.com/MoonchildProductions/moebius/pull/89
* https://github.com/MoonchildProductions/moebius/pull/90
* https://github.com/MoonchildProductions/moebius/pull/92
* https://github.com/MoonchildProductions/moebius/pull/97
* https://github.com/MoonchildProductions/moebius/pull/99
* https://github.com/MoonchildProductions/moebius/pull/100
* https://github.com/MoonchildProductions/moebius/pull/101
* https://github.com/MoonchildProductions/moebius/pull/102
* https://github.com/MoonchildProductions/moebius/pull/106
* https://github.com/MoonchildProductions/moebius/pull/109
* https://github.com/MoonchildProductions/moebius/pull/110
* https://github.com/MoonchildProductions/moebius/pull/119
* https://github.com/MoonchildProductions/moebius/pull/121
* https://github.com/MoonchildProductions/moebius/pull/123
* https://github.com/MoonchildProductions/moebius/pull/132
* https://github.com/MoonchildProductions/moebius/pull/133
* https://github.com/MoonchildProductions/moebius/pull/136
* https://github.com/MoonchildProductions/moebius/pull/137
* https://github.com/MoonchildProductions/moebius/pull/138
* https://github.com/MoonchildProductions/moebius/pull/140
* https://github.com/MoonchildProductions/moebius/pull/146
* https://github.com/MoonchildProductions/moebius/pull/157
* https://github.com/MoonchildProductions/moebius/pull/158
* https://github.com/MoonchildProductions/moebius/pull/159
* https://github.com/MoonchildProductions/moebius/pull/161
* https://github.com/MoonchildProductions/moebius/pull/169
* https://github.com/MoonchildProductions/moebius/pull/187
* https://github.com/MoonchildProductions/moebius/pull/191
* https://github.com/MoonchildProductions/moebius/pull/195
* https://github.com/MoonchildProductions/moebius/pull/223
* https://github.com/MoonchildProductions/moebius/pull/224
* https://github.com/MoonchildProductions/moebius/pull/226
* https://github.com/MoonchildProductions/moebius/pull/230
* https://github.com/MoonchildProductions/moebius/pull/231
* https://github.com/MoonchildProductions/moebius/pull/211
* https://github.com/MoonchildProductions/moebius/pull/243
* https://bugzilla.mozilla.org/show_bug.cgi?id=1386683

---

## 5) Old UXP-task
* [Pale-Moon#335](https://github.com/MoonchildProductions/Pale-Moon/pull/335) (Download API)
* [Pale-Moon#583](https://github.com/MoonchildProductions/Pale-Moon/pull/583) (Plugin placeholder image/text)
* [Pale-Moon#588](https://github.com/MoonchildProductions/Pale-Moon/pull/588) (Print preview)
* [Pale-Moon#645](https://github.com/MoonchildProductions/Pale-Moon/pull/645) (DevTools: Storage)
* [Pale-Moon#669](https://github.com/MoonchildProductions/Pale-Moon/pull/669) (about:licence)
* [Pale-Moon#736](https://github.com/MoonchildProductions/Pale-Moon/pull/736) (DevTools: Telemetry)
* [Pale-Moon#873](https://github.com/MoonchildProductions/Pale-Moon/pull/873) (Navigator - the useragent)
* [Pale-Moon#903](https://github.com/MoonchildProductions/Pale-Moon/pull/903) (Customizable toolbars)
* [Pale-Moon#975](https://github.com/MoonchildProductions/Pale-Moon/pull/975) (Customizable toolbars)
* [Pale-Moon#1049](https://github.com/MoonchildProductions/Pale-Moon/pull/1049) (about:permissions; ForgetAboutSite)
* [Pale-Moon#1069](https://github.com/MoonchildProductions/Pale-Moon/pull/1069) (about:addons - category icon)
* [Pale-Moon#1071](https://github.com/MoonchildProductions/Pale-Moon/pull/1071) (Plugins - CSS)
* ~~[Pale-Moon#1164](https://github.com/MoonchildProductions/Pale-Moon/pull/1164)~~ (JS - "SourceMap" header)
  * ~~[moebius@commit#f4ea3af0c881dd9242d1c21dd2e83b9c8b0b6b0e](https://github.com/MoonchildProductions/moebius/commit/f4ea3af0c881dd9242d1c21dd2e83b9c8b0b6b0e)~~
  * ~~[UXP@commit#d795f4c2c2dfee7d6c1f86116e3213c8cd7c109f](https://github.com/MoonchildProductions/UXP/commit/d795f4c2c2dfee7d6c1f86116e3213c8cd7c109f)~~
