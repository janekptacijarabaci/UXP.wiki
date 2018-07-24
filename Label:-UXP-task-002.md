## 1) Installer bustage (Basilisk, then Pale Moon)

* [UXP@tree#_testBranch_firefox_name_1_basilisk](https://github.com/janekptacijarabaci/UXP/tree/_testBranch_firefox_name_1_basilisk)
* [UXP@tree#_testBranch_firefox_name_1_palemoon](https://github.com/janekptacijarabaci/UXP/tree/_testBranch_firefox_name_1_palemoon)

---

- https://github.com/MoonchildProductions/UXP/pull/314

- https://github.com/MoonchildProductions/UXP/pull/314#issuecomment-385717916

---

Tags:
- https://github.com/MoonchildProductions/moebius/issues/227
- https://github.com/MoonchildProductions/moebius/pull/241
- https://github.com/MoonchildProductions/moebius/issues/228

- `Basilisk` and `Pale Moon` - where it has not yet been done:

  - `firefox.js`
  - `firefox-branding.js`
  - `firefox-l10n.js`
  - `firefox.ico`
  - `firefox.icns`

---

__I suggest to change this files:__
- http://xref.palemoon.org/uxp-trunk/source/browser/branding/unofficial/appname.bmp
- http://xref.palemoon.org/uxp-trunk/source/browser/branding/official/appname.bmp

__Also:__

* Are `Software\Mozilla\` and `Software\\Mozilla\\` correct?
  * [xref#"Software\\Mozilla\\"](http://xref.palemoon.org/uxp-trunk/search?string=Software%5C%5CMozilla%5C%5C&filter=%5E%5B%5E%5C0%5D*%24&tree=uxp-trunk)
  * [xref#"Software\\\\Mozilla\\\\"](http://xref.palemoon.org/uxp-trunk/search?string=Software%5C%5C%5C%5CMozilla%5C%5C%5C%5C&filter=%5E%5B%5E%5C0%5D*%24&tree=uxp-trunk)

---

- I've created the new build (x32, Windows) - `Basilisk` / `Pale Moon UXP` - and tested.

- Mac OS: __not tested__

## 2) Application/Toolkit, DevTools
* ~~[moebius#184](https://github.com/MoonchildProductions/moebius/pull/184) (Application/Toolkit: The profile - resetting)~~
  * ~~\+ [Bug 1122124](https://bugzilla.mozilla.org/show_bug.cgi?id=1122124)~~
  * ~~[moebius#205](https://github.com/MoonchildProductions/moebius/pull/205) (Application/Toolkit: The profile - resetting)~~
  * ~~[UXP#212](https://github.com/MoonchildProductions/UXP/pull/212)~~
    * ~~Basilisk~~
      * ~~Works~~
        * ~~cookies, history, bookmarks, form data, session (tabs), passwords~~
    * Currently not implemented: Pale Moon

## 3) WebExtensions

## 4) The core
* [UXP@tree#js_template_literals_1](https://github.com/janekptacijarabaci/UXP/tree/js_template_literals_1) (JS - support for `Template Literals Revision / Lifting Template Literal Restriction` [ECMAScript 2018])
  * [Bug 1317375](https://bugzilla.mozilla.org/show_bug.cgi?id=1317375)
    * \+ [Bug 1326454](https://bugzilla.mozilla.org/show_bug.cgi?id=1326454)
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
``` javascript
function assertEq(a, b) {
   if (a == b) {
     console.log(a + " == " + b + ": true");
   } else {
     throw a + " == " + b + ": false";
   }
}

function syntaxError (script) {
    try {
        Function(script);
    } catch (e) {
        if (e.name === "SyntaxError") {
            return;
        }
    }
    throw new Error('Expected syntax error: ' + script);
}

// function definitions
function check(actual, expected) {
    assertEq(actual.length, expected.length);
    for (var i = 0; i < expected.length; i++)
        assertEq(actual[i], expected[i]);
}

function cooked(cs) { return cs; }
function raw(cs) { return cs.raw; }
function args(cs, ...rest) { return rest; }


// TEST BEGIN

// Literals
check(raw``, [""]);
check(raw`${4}a`, ["","a"]);
check(raw`${4}`, ["",""]);
check(raw`a${4}`, ["a",""]);
check(raw`a${4}b`, ["a","b"]);
check(raw`a${4}b${3}`, ["a","b",""]);
check(raw`a${4}b${3}c`, ["a","b","c"]);
check(raw`a${4}${3}c`, ["a","","c"]);
check(raw`${4}${3}`, ["","",""]);
check(raw`${4}\r\r${3}`, ["","\\r\\r",""]);
check(raw`${4}${3}c`, ["","","c"]);
check(raw`zyx${4}wvut${3}c`, ["zyx","wvut","c"]);
check(raw`zyx${4}wvut${3}\r\n`, ["zyx","wvut","\\r\\n"]);

check(raw`hey`, ["hey"]);
check(raw`he\r\ny`, ["he\\r\\ny"]);
check(raw`he\ry`, ["he\\ry"]);
check(raw`he\r\ry`, ["he\\r\\ry"]);
check(raw`he\ny`, ["he\\ny"]);
check(raw`he\n\ny`, ["he\\n\\ny"]);

check(cooked`hey`, ["hey"]);
check(cooked`he\r\ny`, ["he\r\ny"]);
check(cooked`he\ry`, ["he\ry"]);
check(cooked`he\r\ry`, ["he\r\ry"]);
check(cooked`he\ny`, ["he\ny"]);
check(cooked`he\n\ny`, ["he\n\ny"]);

check(eval("raw`\r`"), ["\n"]);
check(eval("raw`\r\n`"), ["\n"]);
check(eval("raw`\r\r\n`"), ["\n\n"]);
check(eval("raw`he\r\ny`"), ["he\ny"]);
check(eval("raw`he\ry`"), ["he\ny"]);
check(eval("raw`he\r\ry`"), ["he\n\ny"]);
check(eval("raw`he\r\r\ny`"), ["he\n\ny"]);


check(eval("cooked`\r`"), ["\n"]);
check(eval("cooked`\r\n`"), ["\n"]);
check(eval("cooked`\r\r\n`"), ["\n\n"]);
check(eval("cooked`he\r\ny`"), ["he\ny"]);
check(eval("cooked`he\ry`"), ["he\ny"]);
check(eval("cooked`he\r\ry`"), ["he\n\ny"]);
check(eval("cooked`he\r\r\ny`"), ["he\n\ny"]);

// Expressions
check(args`hey${"there"}now`, ["there"]);
check(args`hey${4}now`, [4]);
check(args`hey${4}`, [4]);
check(args`${4}`, [4]);
check(args`${4}${5}`, [4,5]);
check(args`a${4}${5}`, [4,5]);
check(args`a${4}b${5}`, [4,5]);
check(args`a${4}b${5}c`, [4,5]);
check(args`${4}b${5}c`, [4,5]);
check(args`${4}${5}c`, [4,5]);

var a = 10;
var b = 15;
check(args`${4 + a}${5 + b}c`, [14,20]);
check(args`${4 + a}${a + b}c`, [14,25]);
check(args`${b + a}${5 + b}c`, [25,20]);
check(args`${4 + a}${a + b}c${"a"}`, [14,25,"a"]);
check(args`a${"b"}${"c"}${"d"}`, ["b","c","d"]);
check(args`a${"b"}${"c"}${a + b}`, ["b","c",25]);
check(args`a${"b"}`, ["b"]);

// Expressions - complex substitutions
check(args`${`hey ${b + a} there`}${5 + b}c`, ["hey 25 there",20]);
check(args`${`hey ${`my ${b + a} good`} there`}${5 + b}c`, ["hey my 25 good there",20]);

syntaxError("args`${}`");
syntaxError("args`${`");
syntaxError("args`${\\n}`");
// Bug 1390106
// syntaxError("args`${yield 0}`");
syntaxError("args`");
syntaxError("args`$");
syntaxError("args`${");
syntaxError("args.``");

// Template substitution tests in the context of tagged templates
// Extra whitespace inside a template substitution is ignored.
check(args`a${
0
}`, [0]);

// Extra whitespace between tag and template is ignored
check(args
`a
${
0
}`, [0]);


check(args`${5}${ // Comments work in template substitutions.
// Even comments that look like code:
// 0}`, "FAIL");   /* NOTE: This whole line is a comment.
0}`, [5,0]);

check(args // Comments work in template substitutions.
// Even comments that look like code:
// 0}`, "FAIL");   /* NOTE: This whole line is a comment.
`${5}${0}`, [5,0]);


// Template substitutions are expressions, not statements.
syntaxError("args`${0;}`");
check(args`${
    function f() {
        return "ok";
    }()
}`, ["ok"]);

// Template substitutions can have side effects.
var x = 0;
check(args`${x += 1}`, [1]);
assertEq(x, 1);

// The production for a template substitution is Expression, not
// AssignmentExpression.
x = 0;
check(args`${++x, "o"}k`, ["o"]);
assertEq(x, 1);


// --> is not a comment inside a template.
check(cooked`
--> this is text
`, ["\n--> this is text\n"]);

// reentrancy
function f(n) {
    if (n === 0)
        return "";
    var res = args`${n}${f(n - 1)}`;
    return res[0] + res[1] + "";
}
assertEq(f(9), "987654321");

// Template string substitutions in generator functions can yield.
function* g() {
    var res = args`${yield 1} ${yield 2}`;
    return res[0] + res[1] + "";
}

var it = g();
var next = it.next();
assertEq(next.done, false);
assertEq(next.value, 1);
next = it.next("hello");
assertEq(next.done, false);
assertEq(next.value, 2);
next = it.next("world");
assertEq(next.done, true);
assertEq(next.value, "helloworld");

// undefined
assertEq(args`${void 0}`[0] + "", "undefined");
assertEq(args`${Object.doesNotHaveThisProperty}`[0] + "", "undefined");

var callSiteObj = [];
callSiteObj[0] = cooked`aa${4}bb`;
for (var i = 1; i < 3; i++)
    callSiteObj[i] = cooked`aa${4}bb`;

// Same call site object behavior
assertEq(callSiteObj[1], callSiteObj[2]);
assertEq(callSiteObj[0] !== callSiteObj[1], true);
assertEq("raw" in callSiteObj[0], true);

// Array length
assertEq(callSiteObj[0].raw.length, 2);
assertEq(callSiteObj[0].length, 2);

// Frozen objects
assertEq(Object.isFrozen(callSiteObj[0]), true);
assertEq(Object.isFrozen(callSiteObj[0].raw), true);

// Raw not enumerable
assertEq(callSiteObj[0].propertyIsEnumerable(callSiteObj[0].raw), false);

// Allow call syntax
check(new ((cs, sub) => function(){ return sub }) `${[1, 2, 3]}`, [1,2,3]);

var a = [];
function test() {
    var x = callSite => callSite;
    for (var i = 0; i < 2; i++)
        a[i] = eval("x``");
}
test();
assertEq(a[0] !== a[1], true);

// Test that |obj.method`template`| works
var newObj = {
    methodRetThis : function () {
        return this;
    },
    methodRetCooked : function (a) {
        return a;
    },
    methodRetRaw : function (a) {
        return a.raw;
    },
    methodRetArgs : function (a, ...args) {
        return args;
    }
}

assertEq(newObj.methodRetThis`abc${4}`, newObj);
check(newObj.methodRetCooked`abc${4}\r`, ["abc","\r"]);
check(eval("newObj.methodRetCooked`abc${4}\r`"), ["abc","\n"]);
check(newObj.methodRetRaw`abc${4}\r`, ["abc","\\r"]);
check(eval("newObj.methodRetRaw`abc${4}\r`"), ["abc","\n"]);
check(eval("newObj.methodRetArgs`abc${4}${5}\r${6}`"), [4,5,6]);

// Chained calls
function func(a) {
    if (a[0] === "hey") {
        return function(a) {
            if (a[0] === "there") {
                return function(a) {
                    if (a[0] === "mine")
                        return "was mine";
                    else
                        return "was not mine";
                }
            } else {
                return function(a) {
                    return "was not there";
                }
            }
        }
    } else {
        return function(a) {
            return function(a) {
                return "was not hey";
            }
        }
    }
}

assertEq(func`hey``there``mine`, "was mine");
assertEq(func`hey``there``amine`, "was not mine");
assertEq(func`hey``tshere``amine`, "was not there");
assertEq(func`heys``there``mine`, "was not hey");

// String.raw
assertEq(String.raw`h\r\ney${4}there\n`, "h\\r\\ney4there\\n");
assertEq(String.raw`hey`, "hey");
assertEq(String.raw``, "");

// Invalid escape sequences
check(raw`\01`, ["\\01"]);
check(raw`\01${0}right`, ["\\01","right"]);
check(raw`left${0}\01`, ["left","\\01"]);
check(raw`left${0}\01${1}right`, ["left","\\01","right"]);
check(raw`\1`, ["\\1"]);
check(raw`\1${0}right`, ["\\1","right"]);
check(raw`left${0}\1`, ["left","\\1"]);
check(raw`left${0}\1${1}right`, ["left","\\1","right"]);
check(raw`\xg`, ["\\xg"]);
check(raw`\xg${0}right`, ["\\xg","right"]);
check(raw`left${0}\xg`, ["left","\\xg"]);
check(raw`left${0}\xg${1}right`, ["left","\\xg","right"]);
check(raw`\xAg`, ["\\xAg"]);
check(raw`\xAg${0}right`, ["\\xAg","right"]);
check(raw`left${0}\xAg`, ["left","\\xAg"]);
check(raw`left${0}\xAg${1}right`, ["left","\\xAg","right"]);
check(raw`\u0`, ["\\u0"]);
check(raw`\u0${0}right`, ["\\u0","right"]);
check(raw`left${0}\u0`, ["left","\\u0"]);
check(raw`left${0}\u0${1}right`, ["left","\\u0","right"]);
check(raw`\u0g`, ["\\u0g"]);
check(raw`\u0g${0}right`, ["\\u0g","right"]);
check(raw`left${0}\u0g`, ["left","\\u0g"]);
check(raw`left${0}\u0g${1}right`, ["left","\\u0g","right"]);
check(raw`\u00g`, ["\\u00g"]);
check(raw`\u00g${0}right`, ["\\u00g","right"]);
check(raw`left${0}\u00g`, ["left","\\u00g"]);
check(raw`left${0}\u00g${1}right`, ["left","\\u00g","right"]);
check(raw`\u000g`, ["\\u000g"]);
check(raw`\u000g${0}right`, ["\\u000g","right"]);
check(raw`left${0}\u000g`, ["left","\\u000g"]);
check(raw`left${0}\u000g${1}right`, ["left","\\u000g","right"]);
check(raw`\u{}`, ["\\u{}"]);
check(raw`\u{}${0}right`, ["\\u{}","right"]);
check(raw`left${0}\u{}`, ["left","\\u{}"]);
check(raw`left${0}\u{}${1}right`, ["left","\\u{}","right"]);
check(raw`\u{-0}`, ["\\u{-0}"]);
check(raw`\u{-0}${0}right`, ["\\u{-0}","right"]);
check(raw`left${0}\u{-0}`, ["left","\\u{-0}"]);
check(raw`left${0}\u{-0}${1}right`, ["left","\\u{-0}","right"]);
check(raw`\u{g}`, ["\\u{g}"]);
check(raw`\u{g}${0}right`, ["\\u{g}","right"]);
check(raw`left${0}\u{g}`, ["left","\\u{g}"]);
check(raw`left${0}\u{g}${1}right`, ["left","\\u{g}","right"]);
check(raw`\u{0`, ["\\u{0"]);
check(raw`\u{0${0}right`, ["\\u{0","right"]);
check(raw`left${0}\u{0`, ["left","\\u{0"]);
check(raw`left${0}\u{0${1}right`, ["left","\\u{0","right"]);
check(raw`\u{\u{0}`, ["\\u{\\u{0}"]);
check(raw`\u{\u{0}${0}right`, ["\\u{\\u{0}","right"]);
check(raw`left${0}\u{\u{0}`, ["left","\\u{\\u{0}"]);
check(raw`left${0}\u{\u{0}${1}right`, ["left","\\u{\\u{0}","right"]);
check(raw`\u{110000}`, ["\\u{110000}"]);
check(raw`\u{110000}${0}right`, ["\\u{110000}","right"]);
check(raw`left${0}\u{110000}`, ["left","\\u{110000}"]);
check(raw`left${0}\u{110000}${1}right`, ["left","\\u{110000}","right"]);

check(cooked`\01`, [void 0]);
check(cooked`\01${0}right`, [void 0,"right"]);
check(cooked`left${0}\01`, ["left",void 0]);
check(cooked`left${0}\01${1}right`, ["left",void 0,"right"]);
check(cooked`\1`, [void 0]);
check(cooked`\1${0}right`, [void 0,"right"]);
check(cooked`left${0}\1`, ["left",void 0]);
check(cooked`left${0}\1${1}right`, ["left",void 0,"right"]);
check(cooked`\xg`, [void 0]);
check(cooked`\xg${0}right`, [void 0,"right"]);
check(cooked`left${0}\xg`, ["left",void 0]);
check(cooked`left${0}\xg${1}right`, ["left",void 0,"right"]);
check(cooked`\xAg`, [void 0]);
check(cooked`\xAg${0}right`, [void 0,"right"]);
check(cooked`left${0}\xAg`, ["left",void 0]);
check(cooked`left${0}\xAg${1}right`, ["left",void 0,"right"]);
check(cooked`\u0`, [void 0]);
check(cooked`\u0${0}right`, [void 0,"right"]);
check(cooked`left${0}\u0`, ["left",void 0]);
check(cooked`left${0}\u0${1}right`, ["left",void 0,"right"]);
check(cooked`\u0g`, [void 0]);
check(cooked`\u0g${0}right`, [void 0,"right"]);
check(cooked`left${0}\u0g`, ["left",void 0]);
check(cooked`left${0}\u0g${1}right`, ["left",void 0,"right"]);
check(cooked`\u00g`, [void 0]);
check(cooked`\u00g${0}right`, [void 0,"right"]);
check(cooked`left${0}\u00g`, ["left",void 0]);
check(cooked`left${0}\u00g${1}right`, ["left",void 0,"right"]);
check(cooked`\u000g`, [void 0]);
check(cooked`\u000g${0}right`, [void 0,"right"]);
check(cooked`left${0}\u000g`, ["left",void 0]);
check(cooked`left${0}\u000g${1}right`, ["left",void 0,"right"]);
check(cooked`\u{}`, [void 0]);
check(cooked`\u{}${0}right`, [void 0,"right"]);
check(cooked`left${0}\u{}`, ["left",void 0]);
check(cooked`left${0}\u{}${1}right`, ["left",void 0,"right"]);
check(cooked`\u{-0}`, [void 0]);
check(cooked`\u{-0}${0}right`, [void 0,"right"]);
check(cooked`left${0}\u{-0}`, ["left",void 0]);
check(cooked`left${0}\u{-0}${1}right`, ["left",void 0,"right"]);
check(cooked`\u{g}`, [void 0]);
check(cooked`\u{g}${0}right`, [void 0,"right"]);
check(cooked`left${0}\u{g}`, ["left",void 0]);
check(cooked`left${0}\u{g}${1}right`, ["left",void 0,"right"]);
check(cooked`\u{0`, [void 0]);
check(cooked`\u{0${0}right`, [void 0,"right"]);
check(cooked`left${0}\u{0`, ["left",void 0]);
check(cooked`left${0}\u{0${1}right`, ["left",void 0,"right"]);
check(cooked`\u{\u{0}`, [void 0]);
check(cooked`\u{\u{0}${0}right`, [void 0,"right"]);
check(cooked`left${0}\u{\u{0}`, ["left",void 0]);
check(cooked`left${0}\u{\u{0}${1}right`, ["left",void 0,"right"]);
check(cooked`\u{110000}`, [void 0]);
check(cooked`\u{110000}${0}right`, [void 0,"right"]);
check(cooked`left${0}\u{110000}`, ["left",void 0]);
check(cooked`left${0}\u{110000}${1}right`, ["left",void 0,"right"]);

syntaxError("`\\01`");
syntaxError("`\\01${0}right`");
syntaxError("`left${0}\\01`");
syntaxError("`left${0}\\01${1}right`");
syntaxError("`\\1`");
syntaxError("`\\1${0}right`");
syntaxError("`left${0}\\1`");
syntaxError("`left${0}\\1${1}right`");
syntaxError("`\\xg`");
syntaxError("`\\xg${0}right`");
syntaxError("`left${0}\\xg`");
syntaxError("`left${0}\\xg${1}right`");
syntaxError("`\\xAg`");
syntaxError("`\\xAg${0}right`");
syntaxError("`left${0}\\xAg`");
syntaxError("`left${0}\\xAg${1}right`");
syntaxError("`\\u0`");
syntaxError("`\\u0${0}right`");
syntaxError("`left${0}\\u0`");
syntaxError("`left${0}\\u0${1}right`");
syntaxError("`\\u0g`");
syntaxError("`\\u0g${0}right`");
syntaxError("`left${0}\\u0g`");
syntaxError("`left${0}\\u0g${1}right`");
syntaxError("`\\u00g`");
syntaxError("`\\u00g${0}right`");
syntaxError("`left${0}\\u00g`");
syntaxError("`left${0}\\u00g${1}right`");
syntaxError("`\\u000g`");
syntaxError("`\\u000g${0}right`");
syntaxError("`left${0}\\u000g`");
syntaxError("`left${0}\\u000g${1}right`");
syntaxError("`\\u{}`");
syntaxError("`\\u{}${0}right`");
syntaxError("`left${0}\\u{}`");
syntaxError("`left${0}\\u{}${1}right`");
syntaxError("`\\u{-0}`");
syntaxError("`\\u{-0}${0}right`");
syntaxError("`left${0}\\u{-0}`");
syntaxError("`left${0}\\u{-0}${1}right`");
syntaxError("`\\u{g}`");
syntaxError("`\\u{g}${0}right`");
syntaxError("`left${0}\\u{g}`");
syntaxError("`left${0}\\u{g}${1}right`");
syntaxError("`\\u{0`");
syntaxError("`\\u{0${0}right`");
syntaxError("`left${0}\\u{0`");
syntaxError("`left${0}\\u{0${1}right`");
syntaxError("`\\u{\\u{0}`");
syntaxError("`\\u{\\u{0}${0}right`");
syntaxError("`left${0}\\u{\\u{0}`");
syntaxError("`left${0}\\u{\\u{0}${1}right`");
syntaxError("`\\u{110000}`");
syntaxError("`\\u{110000}${0}right`");
syntaxError("`left${0}\\u{110000}`");
syntaxError("`left${0}\\u{110000}${1}right`");

/*
Actual results:

Exception: SyntaxError: "0"-prefixed octal literals and octal escape sequences
are deprecated; for octal literals use the "0o" prefix instead

Expected results:

[no error]
*/
```
* [UXP@tree#js_promise_finally_1](https://github.com/janekptacijarabaci/UXP/tree/js_promise_finally_1) (JS - promise - support for finally method [ECMAScript 2018])
  * [Bug 1019116](https://bugzilla.mozilla.org/show_bug.cgi?id=1019116)
    * \+ [Bug 1336705](https://bugzilla.mozilla.org/show_bug.cgi?id=1336705)
      * \+ [Bug 1323324](https://bugzilla.mozilla.org/show_bug.cgi?id=1323324)
      * \+ [Bug 1317376](https://bugzilla.mozilla.org/show_bug.cgi?id=1317376)
      * \+ [Bug 1320408 - Part 20](https://hg.mozilla.org/mozilla-central/rev/906483bd4d5e)
``` javascript
// Bug 1317376
var resolve;

var p1 = new Promise(function(_resolve) { resolve = _resolve; });
var p2 = p1.then(function() {
    return p2;
});

p2.then(function() {
    console.log("Resolved");
}, function(reason) {
    console.log("Rejected");
});

resolve();
/*
Actual results:

Expected results:

"Rejected"
*/
```
``` javascript
// Go to: https://www.palemoon.org/
// 1. Then + Finally
var someUrl = "https://www.palemoon.org/";
// 2. Catch + Finally
// var someUrl = "https://www.basilisk-browser.org/";

var body = document.getElementsByTagName("body")[0];

var elmThen1 = document.createElement("span");
elmThen1.appendChild(document.createTextNode("Then:"));
var elmCatch1 = document.createElement("span");
elmCatch1.appendChild(document.createTextNode("Catch:"));
var elmFinally1 = document.createElement("span");
elmFinally1.appendChild(document.createTextNode("Finally:"));

var elmThen2 = document.createElement("div");
elmThen2.setAttribute("id", "idThen");
var elmCatch2 = document.createElement("div");
elmCatch2.setAttribute("id", "idCatch");
var elmFinally2 = document.createElement("div");
elmFinally2.setAttribute("id", "idFinally");

body.appendChild(elmThen1);
body.appendChild(elmThen2);
body.appendChild(elmCatch1);
body.appendChild(elmCatch2);
body.appendChild(elmFinally1);
body.appendChild(elmFinally2);

var fetchAndDisplay = ({ url }) => {
  fetch(url)
    .then((response) => response.text())
    .then((text) => {
      document.getElementById("idThen").textContent = text;
    })
    .catch((error) => {
      document.getElementById("idCatch").textContent = error.message;
    })
    .finally(() => {
      document.getElementById("idFinally").textContent = "finally";
    });
};

fetchAndDisplay({
  url: someUrl
});
```
* [UXP@tree#js_try_catch_binding_1](https://github.com/janekptacijarabaci/UXP/tree/js_try_catch_binding_1) (JS - support for optional catch binding [ECMAScript 2019 (Draft)])
  * [Bug 1380881](https://bugzilla.mozilla.org/show_bug.cgi?id=1380881)
``` javascript
function assertEq(a, b) {
  console.log(a + " == " + b + ": " + (a == b));
}

var state = 'initial';
try {
    throw new Error('caught');
    state = 'unreachable';
} catch { // Note the lack of a binding
    assertEq(state, 'initial');
    state = 'caught';
}
assertEq(state, 'caught');


var sigil1 = {};
try {
  throw sigil1;
} catch (e) {
  assertEq(e, sigil1);
}


var sigil2 = {};
var reached = false;
try {
  try {
    throw sigil1;
  } catch {
    reached = true;
  } finally {
    throw sigil2;
  }
} catch (e) {
  assertEq(e, sigil2);
}
assertEq(reached, true);
/*
Actual results:

Exception: SyntaxError: missing ( before catch

Expected results:

initial == initial: true
caught == caught: true
[object Object] == [object Object]: true
true == true: true
*/
```
* [UXP@tree#js_array_flat_flatMap_1](https://github.com/janekptacijarabaci/UXP/tree/js_array_flat_flatMap_1) (JS - support for `Array.prototype.flat` and `Array.prototype.flatMap` [ECMAScript Next])
  * [Bug 1421398](https://bugzilla.mozilla.org/show_bug.cgi?id=1421398)
  * \+ [Bug 1465039](https://bugzilla.mozilla.org/show_bug.cgi?id=1465039)
  * \+ [Bug 1443086](https://bugzilla.mozilla.org/show_bug.cgi?id=1443086)
  * \+ [Bug 1435813](https://bugzilla.mozilla.org/show_bug.cgi?id=1435813)
``` javascript
var arr1 = [1, 2, [3, 4]];
console.log(arr1.flat());
// [1, 2, 3, 4]

var arr2 = [1, 2, [3, 4, [5, 6]]];
console.log(arr2.flat());
// [1, 2, 3, 4, [5, 6]]

var arr3 = [1, 2, [3, 4, [5, 6]]];
console.log(arr3.flat(2));
// [1, 2, 3, 4, 5, 6]
```
``` javascript
var arr4 = [1, 2, , 4, 5];
console.log(arr4.flat());
// [1, 2, 4, 5]
```
``` javascript
var arr1 = [1, 2, [3, 4]];
console.log(arr1.flat());
// is equivalent to
console.log(arr1.reduce((acc, val) => acc.concat(val), []));
// [1, 2, 3, 4]
```
``` javascript
var arr1 = [1, 2, 3, 4];

console.log(arr1.map(x => [x * 2])); 
// [[2], [4], [6], [8]]

console.log(arr1.flatMap(x => [x * 2]));
// [2, 4, 6, 8]

// only one level is flated
console.log(arr1.flatMap(x => [[x * 2]]));
// [[2], [4], [6], [8]]
```
``` javascript
var arr1 = [1, 2, 3, 4];

console.log(arr1.flatMap(x => [x * 2]));
// is equivalent to
console.log(arr1.reduce((acc, x) => acc.concat([x * 2]), []));
// [2, 4, 6, 8]
```
* [UXP@tree#js_string_trimStart_trimEnd_1](https://github.com/janekptacijarabaci/UXP/tree/js_string_trimStart_trimEnd_1) (JS - support for `String.prototype.trimStart` and `String.prototype.trimEnd` [ECMAScript Next])
  * [Bug 1434007](https://bugzilla.mozilla.org/show_bug.cgi?id=1434007)
    * \+ [Bug 1320408 - Part 18](https://hg.mozilla.org/mozilla-central/rev/21048aea2793)
``` javascript
var str;

str = '   foo   ';

console.log(str.length);      // 9

str = str.trimStart();
console.log(str.length);      // 6
console.log('"' + str + '"'); // 'foo  '

str = '   foo   ';

console.log(str.length);      // 9

str = str.trimEnd();
console.log(str.length);      // 6
console.log('"' + str + '"'); // '  foo'

str = '   foo   ';

console.log(str.length);      // 9

str = str.trimLeft();
console.log(str.length);      // 6
console.log('"' + str + '"'); // 'foo  '

str = '   foo   ';

console.log(str.length);      // 9

str = str.trimRight();
console.log(str.length);      // 6
console.log('"' + str + '"'); // '  foo'
```
* [UXP@tree#svg_side_path_1](https://github.com/janekptacijarabaci/UXP/tree/svg_side_path_1) (SVG - support for `side` and `path` attributes for textPath [SVG2 (draft)])
  * [Bug 1446650](https://bugzilla.mozilla.org/show_bug.cgi?id=1446650)
    * \+ [Bug 1448774 - Part 2](https://hg.mozilla.org/mozilla-central/rev/dd2e77e4957e)
  * [Bug 1446617](https://bugzilla.mozilla.org/show_bug.cgi?id=1446617)
```
<!--
  side="left"
  side="right"
-->
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <!-- to hide the path, it is usually wrap into a <defs> element -->
  <!-- <defs -->
  <path id="MyPath1" fill="none" stroke="red"
          d="M10,90 Q90,90 90,45 Q90,10 50,10 Q10,10 10,40 Q10,70 45,70 Q70,70 75,50" />
  <!-- </defs> -->
  <text>
    <textPath href="#MyPath1" side="left">
      The quick brown fox jumps over the lazy dog.
    </textPath>
  </text>
</svg>
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <!-- to hide the path, it is usually wrap into a <defs> element -->
  <!-- <defs -->
  <path id="MyPath2" fill="none" stroke="red"
          d="M10,90 Q90,90 90,45 Q90,10 50,10 Q10,10 10,40 Q10,70 45,70 Q70,70 75,50" />
  <!-- </defs> -->
  <text>
    <textPath href="#MyPath2" side="right">
      The quick brown fox jumps over the lazy dog.
    </textPath>
  </text>
</svg>
```
```
<!--
  path="..."
-->
<svg xmlns="http://www.w3.org/2000/svg">
  <title>Testcase for path attribute on textPath</title>
  <defs>
    <path id="path" d="M 100 100 h 400"/>
  </defs>
  <text font-size="20">
    <textPath path="M 100 100 h 400">Text on path with path attribute</textPath>
  </text>
  <text transform="translate(0,50)" font-size="20">
    <textPath>Animate the path attribute into place
      <set attributeName="path" to="M 100 100 h 400"/>
    </textPath>
  </text>
  <text transform="translate(0,100)" font-size="20">
    <textPath path="M 400 100 h 400" href="#path">Ensure path is preferred over href
      <set attributeName="path" to=""/>
    </textPath>
  </text>
</svg>
```
* [UXP@tree#html_dialog_1](https://github.com/janekptacijarabaci/UXP/tree/html_dialog_1) (HTML - support for `<dialog>` element [HTML 5.1+])
  * [Bug 1322938](https://bugzilla.mozilla.org/show_bug.cgi?id=1322938)
    * \+ [Bug 1379728](https://bugzilla.mozilla.org/show_bug.cgi?id=1379728)
    * \+ [depends on]
```
<!--
dom.dialog_element.enabled = true

https://mdn.github.io/dom-examples/htmldialogelement-basic/
+ see also:
https://bug840640.bmoattachments.org/attachment.cgi?id=720266
-->
<html>
<head>
  <meta charset="utf-8">
  <title>HTMLDialogElement example</title>
</head>
<body>
  <!-- Simple pop-up dialog box, containing a form -->
  <dialog id="favDialog">
    <form method="dialog">
      <section>
        <p><label for="favAnimal">Favorite animal:</label>
        <select id="favAnimal" name="favAnimal">
          <option></option>
          <option>Brine shrimp</option>
          <option>Red panda</option>
          <option>Spider monkey</option>
        </select></p>
      </section>
      <menu>
        <button id="cancel" type="reset">Cancel</button>
        <button type="submit">Confirm</button>
      </menu>
    </form>
  </dialog>
  <menu>
    <button id="updateDetails">Update details</button>
  </menu>
  <script>
    (function() {
      var updateButton = document.getElementById('updateDetails');
      var cancelButton = document.getElementById('cancel');
      var dialog = document.getElementById('favDialog');
      dialog.returnValue = 'favAnimal';

      function openCheck(dialog) {
        if(dialog.open) {
          console.log('Dialog open');
        } else {
          console.log('Dialog closed');
        }
      }

      // Update button opens a modal dialog
      updateButton.addEventListener('click', function() {
        dialog.showModal();
        openCheck(dialog);
      });

      // Form cancel button closes the dialog box
      cancelButton.addEventListener('click', function() {
        dialog.close('animalNotChosen');
        openCheck(dialog);
      });

    })();
  </script>
</body>
</html>
```
* [UXP@tree#css_column-gap_percent_1](https://github.com/janekptacijarabaci/UXP/tree/css_column-gap_percent_1) (CSS - support for `column-gap:<percentage>` in multicol layout [CSS3 Align (Draft)])
  * [Bug 1398537](https://bugzilla.mozilla.org/show_bug.cgi?id=1398537)
    * \+ [Bug 1266268](https://bugzilla.mozilla.org/show_bug.cgi?id=1266268) - partially for `nsRuleNode.cpp`
* [UXP@tree#fetch_api_request_destination_1](https://github.com/janekptacijarabaci/UXP/tree/fetch_api_request_destination_1) (Fetch - API - support for `Request.destination` [Fetch - Live Standard])
  * [Bug 1402892](https://bugzilla.mozilla.org/show_bug.cgi?id=1402892)
```
// https://fetch.spec.whatwg.org/#concept-request-destination

// I have no example for the moment
```
* [UXP@tree#js_Reflect_defineProperty_set_typed-array-indexes_out-of-bounds_1](https://github.com/janekptacijarabaci/UXP/tree/js_Reflect_defineProperty_set_typed-array-indexes_out-of-bounds_1) (JS - `Reflect.defineProperty` and `Reflect.set` needs to be able to return `false` in some cases [Standards Compliance])
  * [Bug 1308735](https://bugzilla.mozilla.org/show_bug.cgi?id=1308735)
    * \+ [Bug 1329321](https://bugzilla.mozilla.org/show_bug.cgi?id=1329321)
``` javascript
"use strict";

var arr = new Uint8Array(0);

// Actual results: true
// Expected results: false
console.log(Reflect.defineProperty(arr, -1, {value:2}));
console.log(Reflect.defineProperty(arr, 1, {value:2}));
console.log(Reflect.set(arr, -1, 2));
console.log(Reflect.set(arr, 1, 2));

// 2
console.log(arr[1] = 2);
```
---

## 5) Build warnings

* `[drive]:/[path]/application/palemoon/base/content/autocomplete.xml: WARNING: no preprocessor directives found`
  * [UXP#300#issuecomment-385325335](https://github.com/MoonchildProductions/UXP/pull/300#issuecomment-385325335)
* `[drive]:/[path]/dom/inputmethod/Keyboard.jsm: WARNING: no preprocessor directives found`
* `[drive]:/[path]/services/sync/modules/service.js: WARNING: no preprocessor directives found`
* `[drive]:/[path]/toolkit/identity/FirefoxAccounts.jsm: WARNING: no preprocessor directives found`
* `[drive]:/[path]/toolkit/mozapps/webextensions/content/extensions.js: WARNING: no preprocessor directives found`
  * [UXP#161](https://github.com/MoonchildProductions/UXP/pull/161)

---

## 6) Pale Moon (frontend vs backend)

#### 6) - 1) Pale Moon - resetting

[UXP#212](https://github.com/MoonchildProductions/UXP/pull/212), 
[UXP#212#issuecomment-383033020](https://github.com/MoonchildProductions/UXP/pull/212#issuecomment-383033020)

[UXP#413](https://github.com/MoonchildProductions/UXP/issues/413)

- No manual migration from Places
- No migration from other browsers
- No the cmd: `-migration`

## 7) Old UXP-task
* ~~[Pale-Moon#588](https://github.com/MoonchildProductions/Pale-Moon/pull/588) (Print preview)~~
  * ~~Currently is implemented~~
* [Pale-Moon#669](https://github.com/MoonchildProductions/Pale-Moon/pull/669) (`about:licence`)
* [Pale-Moon#1278](https://github.com/MoonchildProductions/Pale-Moon/pull/1278) (Installer - style clean up)
