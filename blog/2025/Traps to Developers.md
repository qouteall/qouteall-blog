---
date: 2025-08-03
tags:
  - Programming
---
# Traps to Developers

<!-- truncate -->

A summarization of some traps to developers. The purpose of this article is mainly "know this trap exists".

## HTML and CSS

- `min-width` is `auto` by default. Inside flexbox or grid, `min-width: auto` often makes min width determined by content. `min-width` has higher priority than `flex-shrink`, `width`, `max-width`, etc. It's recommended to set `min-width: 0`. Same for `min-height`. [See also](https://developer.mozilla.org/en-US/docs/Web/CSS/min-width)
- Horizontal and vertical are different in CSS:
  - Normally `width: auto` tries fill available space in parent. But `height: auto` normally tries to just expand to fit content.
  - For inline elements, inline-block elements and float elements, `width: auto` does not try to expand.
  - `margin: 0 auto` centers horizontally. But `margin: auto 0` normally become `margin: 0 0` which does not center vertically. But in a flexbox with `flex-direction: column`, `margin: auto 0` can center vertically. [^css_expand]
  - Percentage `margin-top` `margin-bottom` `padding-top` `padding-bottom` use parent width as base value, not height. [^use_parent_width]
  - Margin collapse happens vertically but not horizontally.
  - Some of the above behave differently when layout axis flips (e.g. `writing-mode: vertical-rl`). [See also](https://drafts.csswg.org/css-writing-modes-4/#abstract-box)
- Margin collapse.
  - Two vertically touching siblings can overlap vertial margin. Child vertical margin can "leak" outside of parent.
  - Margin collapse doesn't happen when `border` or `padding` spcified. Don't try to debug margin collapse by coloring border. Debug it using browser's devtools. 
  - Margin collpse doesn't happen in flexbox or grid. (If you want margin collapse in flexbox, use `gap` instead.)
  - Block formatting context (BFC) avoids child margin from leaking out of parent. `display: flow-root` creates a BFC. (Things like `overflow: hidden`, `overflow: auto`, `overflow: scroll`, `display: table` also create BFC but with side effects).[^margin_collapse_sibling] 
  - Related: margin can be negative. Negative margin can make elements overlap and make child leak outside of parent. BFC doesn't prevent negative margin from working.
- If a parent only contains floating children, the parent's height will collapse to 0, and the floating children will leak. Can be fixed by BFC.
- If the parent's `display` is `flex` or `grid`, then the child's `float` has no effect
- [Stacking context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Stacking_context):
  
  In these cases, it will start a new stacking context:
  
  - The attributes that give special rendering effects (`transform`, `filter`, `perspective`, `mask`, `opacity` etc.)
  - `position: fixed` or `position: sticky`
  - Specifies `z-index` and `position` is `absolute` or `relative`
  - Specifies `z-index` and the element is inside flexbox or grid
  - ......
  
   Stacking context can cause these behaviors: [^stacking_context_impl]
  
  - `z-index` only works within one stacking context.
  - `position: sticky` only works within one stacking context.
  - `overflow: visible` will still be clipped by stacking context.
  - `background-attachment: fixed` will position based on stacking context.
  - `opacity` is "relative" to parent. Child `opacity:1` in transparent parent won't make it more opaque than parent.
  - Stacking context can affect the coordinate system of `position: absolute` or `fixed`.

- On mobile browsers, the top address bar and bottom navigation bar can go out of screen when scrolling down. `100vh` correspond to the height when the two bars gets out of screen, which is larger than the height when the two bars are on screen. The modern solution is `100dvh`.
- In Windows/Linux, scrollbar takes space. (But in macOS or mobile it doesn't take space. [^macos_scrollbar_space]) Scrollbar can steal space from inner content. The `width: 200px` means content width plus scrollbar width is 200px, so scrollbar makes inner content's width is smaller than 200px (the same applies even with `box-sizing: content-box`). [^scrollbar_box_model]
- Scrollbar may appear/vanish if content height changes, which can cause layout shift. Use `scrollbar-gutter: stable` to avoid layout shift.
- About scrollbar styling: the [standard scroll bar styling](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Scrollbars_styling) supports color and width but doesn't support many other features (e.g. round corner scrollbar). The [`-webkit-scrollbar`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/::-webkit-scrollbar) non-standard pseudo-elements supports these features but FireFox doesn't support them. In modern browser, if standard scrollbar styling is used, then the  `-webkit-scrollbar` has no effect.
- `overflow-x` and `overflow-y` are not independent. If one is `scroll`, the other is `visible`, then `visible` becomes `auto`. [see also](https://www.brunildo.org/test/Overflowxy2.html).
- `position: absolute` is not based on its parent. It's based on its nearest positioned ancestor (the nearest ancestor that has `position` be `relative`, `absolute` or creates stacking context).
- `position: sticky` doesn't work if parent (or indirect parent) has `overflow: hidden`.
- [`backdrop-filter: blur` does not consider ambient things](https://www.joshwcomeau.com/css/backdrop-filter/#the-issue).
- If the parent's width/height is not pre-determined, then percent width/height (e.g. `width: 50%`, `height: 100%`) doesn't work. [^percent_width_height]
- CSS transition doesn't work between `height: 0` and `height: auto`. Solutions:
  - Use JS to set CSS height to `scrollHeight`. 
  - Put it in grid and transition from `grid-template-rows: 0fr` to `1fr`. 
  - Use `calc-size()`, [see also](https://developer.chrome.com/docs/css-ui/animate-to-height-auto) [^calc_size]. [^animate_height_auto]
  - Use [`interpolate-size`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/interpolate-size) [^interpolate_size]
- In JS, reading size-related value (e.g. `offsetHeight`) cause browser to reflow (re-compute layout) which may hurt performance (and it interferes with transition). [See also](https://gist.github.com/paulirish/5d52fb081b3570c81e3a#file-what-forces-layout-md).
- CSS transition doesn't work right when element is added. Modern solution is [`@starting-style`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@starting-style). Old solution is to cause reflow in initial state then set to animation finish state.
- `display: inline` ignores `width` `height` and `margin-top` `margin-bottom` [^img_inline]
- The `<img>`, `<svg>`, `<video>` and `<canvas>` have `display: inline` by default, which layouts them with text (can interfere with line height). In most cases they should have `display: block`. Also it's recommended to add `max-width: 100%` to avoid large image overflowing. (See also [A Modern CSS Reset](https://www.joshwcomeau.com/css/custom-css-reset/))
- Whitespace collapse. [See also](https://blog.dwac.dev/posts/html-whitespace/)
  - By default, newlines in html are treated as spaces. Multiple spaces together collapse into one. 
  - `<pre>` doesn't collapse whitespace. But HTML parser removes a line break in the beginning and end of `<pre>` content.
  - Often the spaces in the beginning and end of content are ignored, but this doesn't happen in `<a>`.
  - Any space or line break between two `display: inline-block` elements will be rendered as spacing. This doesn't happen in flexbox or grid.
- `text-align` aligns text and inline things, but doesn't align block elements (e.g. normal divs).
- `text-align: center` will not center when content is too wide. It will align left in that case. [See also](https://stackoverflow.com/questions/6618648/can-overflow-text-be-centered)
- By default `width` and `height` doesn't include padding and border. `width: 100%` with `padding: 10px` can still overflow the parent. `box-sizing: border-box` make the width/height include border and padding.
- The `<html>` and `<body>` and viewport are 3 different things.
  - Making web page height fill viewport requires both `html` and `body` to be `height: 100%`. (Another solution is `height: 100dvh`)
  - Viewport propagation. For background-related styles and `overflow`, applying to either `body` or `html` will all make them apply to viewport. But if both `html` and `body` specifies background, `<body>`'s background won't propagate to viewport and only cover `<body>` area. If both `html` and `body` have `overflow: scroll` then there will be two scrollbars.
  - The body with `width: 100vw` overflows horizontally if viewport has scrollbar that takes space. `width: 100%` can workaround that issue.
- About override:
  - CSS import order matters. The latter-imported ones can override the earlier ones.
  - The styles directly written in HTML are inline styles, which can be set by JS. Inline styles can override attributes in `.css` files (when both are not `!important`). `!important` attribute in `.css` files can override non `!important` inline style.
  - Browser puts some user agent styles to `<input>` and `<button>` (e.g. `color`, `font-family`). So `<input>` and `<button>` will not inherit some styles from parent.
  - See [CSS cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascade/Cascade) for complete details.
- About hiding:
  - Parent `visibility: hidden` doesn't enforce all children to be hidden. If child has `visibility: visible` it will still be shown. This don't apply to `opacity: 0` or `display: none`.
  - An element with `opacity: 0` can still be interacted (e.g. click button). This doesn't apply to `display: none` or `visibility: hidden`.
  - `display: none` removes element from layout. This doesn't apply to `visibility: hidden` or `opacity: 0`.
- There are [pseudo elements](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Pseudo-elements). They are not in DOM tree but can show things.
- Font size and line height. See [Deep dive CSS: font metrics, line-height and vertical-align](https://iamvdo.me/en/blog/css-font-metrics-line-height-and-vertical-align)
- The `<!DOCTYPE html>` in the beginning of html is important. Without it, browsers will use "quirks mode" which make many behaviors different. [See also](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Quirks_mode_and_standards_mode)
- [Cumulative Layout Shift](https://web.dev/articles/cls). 
  - It's recommended to specify `width` and `height` attribute in `<img>` tag to avoid layout shift due to image loading delay.
- JS-in-HTML may interfere with HTML parsing. For example `<script>console.log('</script>')</script>` makes browser treat the first `</script>` as ending tag. [See also](https://sirre.al/2025/08/06/safe-json-in-script-tags-how-not-to-break-a-site/)
- Virtual scrolling breaks browser's text search functionality.
- Trailing slash in URL. If current URL is `https://xxx.com/aaa/bbb`, then `<img src="image.png">` use image `https://xxx.com/aaa/image.png`. But if current URL is `https://xxx.com/aaa/bbb/` (with trailing slash), then image path is `https://xxx.com/aaa/bbb/image.png`
- Shadow dom does some isolation, but some things are not isolated. CSS variables are shared with shadow dom. The size of `1rem` is always based on `font-size` of `<html>` even in shadow dom.
- [XSS](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS) of `javascript:` URL. For `href` property, when it starts with `javascript:` followed by JS code, clicking it executes JS code. This needs to be sanitized when URL comes from user data.
- It's possible to receive multiple update messages between two frames. Not batching can re-draw canvas (or re-generate svg) multiple times between two frames, which hurts performance. It's recommended to do batching by flag and `requestAnimationFrame`, [see also](https://kciter.so/posts/the-expensive-main-thread/en/#batching).

[^margin_collapse_sibling]: If you make a child BFC, the margin collapse between siblings still remains. To prevent margin collapse between siblings, one way is to make container flexbox or grid.

[^macos_scrollbar_space]: In macOS it can be configured to make scrollbar take space like in Windows.

[^scrollbar_box_model]: The CSS box model includes content box, padding, border and margin, but doesn't mention scrollbar. Scrollbar is visually between border and padding. Scrollbar is conceptually in padding box. If the inner content is not intrinsically-sized, scrollbar occupies space from content box (there is padding between scrollbar and inner content, but scrollbar can steal space from inner content across padding). [See also](https://www.w3.org/TR/css-overflow-3/#scrollbar-sizing). When container is `width: 200px` it's not intrinsically-sized. The 200px width includes scrollbar. But with `width: min-content`, it is intrinsically-sized so scrollbar occupies space from outside.

[^css_expand]: CSS only try to expand if the available space is finite. In may cases it has infinite vertical space by default.

[^stacking_context_impl]: Browser will draw the stacking context into a seprate "image", then draw the image to web page (or parent stacking context). The weirdness of stacking context are caused by this separate drawing mechanism.

[^percent_width_height]: It avoids circular dependency where parent height is determined by content height, but content height is determined by parent height.

[^calc_size]: In Aug 2026 `calc-size` is not yet supported by FireFox or Safari. 

[^interpolate_size]: In Aug 2026 `interpolate-size` is not yet supported by FireFox or Safari, same as `calc-size`.

[^animate_height_auto]: Also, there is another solution for transition `height: auto`: transitioning `max-height` from 0 to a large value, but I don't recommend it as it will mess up animation timing.

[^use_parent_width]: This design aim to avoid circular dependency. If parent height depends on child height, then child padding determining on parent height creates circular dependency. When that rule was originally designed, CSS mostly follows the "width flows top-down, height flows bottom-up" pricinple (that principle is broken with later-added flexbox and grid etc.) (the "top-down" is in DOM tree, not in web page). Note that when writing axis flips (e.g. `writing-mode: vertical-rl`) the percentage is based on height, and the principle changes to "height flows top-down, width flows bottom up".

[^img_inline]: The `<img>` has `display: inline` by default. Normally setting `width` or `height` to `display: inline` element has no effect. But there is a special case: [replaced elements](https://developer.mozilla.org/en-US/docs/Glossary/Replaced_elements). So `<img>` works similar to `display: inline-block` by default.

## Unicode and text

- The concepts: code point, scalar value, grapheme cluster:
  - Grapheme cluster is the "unit of character" in GUI. An emoji is a grapheme cluster, but it may consist of many scalar values.
  - In UTF-8, code point and scalar value are the same thing. A code point can be 1, 2, 3 or 4 bytes.
  - In UTF-16, each UTF-16 code unit is 2 bytes. A scalar value can be 1 code unit (2 bytes) or 2 code units (4 bytes, surrogate pair [^scalar_value]).
  - JSON string `\u` escape uses surrogate pair. `"\uD83D\uDE00"` in JSON is only one scalar value.
- Strings in different languages:
  - Rust use UTF-8 for in-memory string. `s.len()` gives byte count. Rust does not allow directly indexing on a `str` (but allows subslicing). `s.chars().count()` gives code point count. Rust is strict in UTF-8 code point validity.
  - Java, C# and JS's string encoding is [WTF-16](https://simonsapin.github.io/wtf-8/#ill-formed-utf-16). WTF-16 is similar to UTF-16 but allows invalid surrogates. String length is code unit count. Indexing works on code units. Each code unit is 2 bytes. One scalar value can be 1 code unit or 2 code units. [^string_encoding]
  - In Python, `len(s)` gives scalar value count. Indexing gives a string that contains one scalar value.
  - C++ `std::string` and Golang `string` have no constraint of encoding and are similar to byte arrays.
  - No language mentioned above do string length and indexing based on grapheme cluster.
  - In SQL, `varchar(100)` limits 100 scalar values (not bytes).
- When reading text data in chunk, don't convert individual chunks to string then concat, as it may cut inside a UTF-8 code point.
- Some Windows text files have byte order mark (BOM) at the beginning. It's U+FEFF zero-width no-break space (it's normally invisible). FE FF means file is in big-endian UTF-16. EF BB BF means UTF-8. Some non-Windows software doesn't handle BOM.
- When converting binary data to string, often the invalid places are replaced by � (U+FFFD).
  - Directly putting binary data to string loses information, except in C++ and Golang. Even in C++ and Golang it will still lose information after serializing to JSON. Its recommended to use Base64 for binary data in JSON.
- [Confusable characters](https://github.com/unicode-org/icu/blob/main/icu4c/source/data/unidata/confusables.txt). Some common examples:
  - `"` and `“` `”`. Microsoft Word and Google Doc auto-replace former to latter.
  - – (en dash) and - (minus-hyphen). Google Doc auto-replace -- to en dash.
  - ......
- Normalization. For example é can be U+00E9 (one scalar value) or U+0065 U+0301 (two scalar values). String comparision works on binary data and don't consider normalization.
- [Zero-width characters](https://ptiglobal.com/the-beauty-of-unicode-zero-width-characters/), [Invisible characters](https://invisible-characters.com/)
  - For example, there are many spaces: Normal space U+0020, no-break space U+00A0, em space U+2003, etc. The normal space and no-break space looks the same except in line end.
- Line break. Windows often use CRLF `\r\n` for line break. Linux and macOS often use LF `\n` for line break.
- U+0000 is a valid code point. C++ `std::string` and Rust `str` can hold it. But C libraries often treat it as string terminator. [Null byte injection](https://cwe.mitre.org/data/definitions/158.html).
- Locale ([elaborated below](#locale)).

[^scalar_value]: The U+XXXX notation (XXXX is a hex value) represents a code point. In UTF-8, code point and scalar value are the same thing. But in UTF-16, it's not simple. You can understand scalar value as "real code point" that has semantic meaning. The "fake code point" is surrogate code point (U+D800 to U+DFFF). One surrogate code point itself has no semantic meaning. Two surrogate code units form a 4-byte scalar value, called surrogate pair. Note that a surrogate pair can both be seen as one code point or two code points. Because that UTF-8 is widely used, it's often that "code point" means scalar value ("real code point").

[^string_encoding]: The encoding in API is not necessarily the actual in-memory representation. For example, Java has an optimization that use Latin-1 encoding (1 byte per character) for in-memory string if possible.

## Floating point

- NaN. Floating point NaN is not equal to any number including itself. NaN == NaN is always false (even if the bits are same). NaN != NaN is always true. Computing on NaN usually gives NaN (it can "contaminate" computation)[^nan_not_contaminate]. NaN corresponds to many different binary values.
- There are +Infinity and -Infinity. They are not NaN.
- There is a negative zero -0.0 which is different to normal zero. The negative zero equals zero when using floating point comparision. Normal zero is treated as "positive zero". The two zeros behave differently in some computations (e.g. `1.0 / 0.0 == Inf`, `1.0 / -0.0 == -Inf`, `log(0.0) == -Inf`, `log(-0.0)` is NaN)
- JSON standard doesn't allow NaN or Infinity:
  - JS `JSON.stringify` turns NaN and Infinity to null.
  - Python `json.dumps(...)` will directly write `NaN`, `Infinity` into result, which is not compliant to JSON standard. `json.dumps(..., allow_nan=False)` will raise `ValueError` if has NaN or Inf.
  - Golang `json.Marshal` will give error if has NaN or Inf.
- Directly compare equality for floating point may fail due to precision loss. Compare equality by things like `abs(a - b) < epsilon`. For double-precision floating point, `epsilon` can be $10^{-12}$. [^epsilon]
- JS use floating point for all numbers. The max "safe" integer is $2^{53}-1$. Outside of the "safe" range, most integers cannot be accurately represented. For large integer it's recommended to use `BigInt`.
  
  If a JSON contains an integer larger than that, and JS deserializes it using `JSON.parse`, the number in result will be likely inaccurate. The workaround is to use other ways of deserializing JSON or use string for large integer. [^safe_int_timestamp]
  
- Floating-point is 2-based. It cannot accurately represent most decimals. 0.1+0.2 gets 0.30000000000000004 .[^excel_money]
- Associativity law and distribution law doesn't strictly hold because of precision loss. See also: [Defeating Nondeterminism in LLM Inference](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/), [Taming Floating-Point Sums](https://orlp.net/blog/taming-float-sums/) [^algebraic_float]
- Division is much slower than multiplication (except when divisor is constant, compiler optimizes it into multiplying reciprocal). Multiplying reciprocal is much faster. This also applies to integers.
- These things can make different hardware have different floating point computation results:
  - Hardware FMA (fused multiply-add) support. `fma(a, b, c) = a * b + c` (in some places `a + b * c`). Most modern hardware make intermediary result in FMA have higher precision. Some old hardware or embedded processors don't do that and treat it as normal multiply and add.
  - Floating point has a [Subnormal range](https://en.wikipedia.org/wiki/Subnormal_number) to make very-close-to-zero numbers more accurate. Some old hardware and embedded processors treat subnormals as zero. (Even in the processors that support subnormal, computing may be slow on subnormal, [see also](https://stackoverflow.com/questions/54937154/why-are-denormal-floating-point-values-slower-to-handle/54938328#54938328))
  - Rounding mode. The standard allows different rounding modes like round-to-nearest-ties-to-even (RNTE) or round-toward-zero (RTZ). In X86 and ARM, rounding mode is thread-local mutable state can be set by special instructions. It's not recommended to touch the rounding mode as it can affect other code.
  - Math functions (e.g. sin, log) may be less accurate in some embedded hardware or old hardware.
  - Legacy X86 FPU (80-bit floating point registers and per-core rounding mode state).
  - ......
- Floating point precision is low for values with very large absolute value or values very close to zero. It's recommended to avoid temporary result to have very large absolute value or be very close-to-zero.
- Iteration can cause error accumulation. For example, if something need to rotate 1 degree every frame, don't cache the matrix and multiply 1-degree rotation matrix every frame. Compute angle based on time then re-calculate rotation matrix from angle.

[^nan_not_contaminate]: There is an edge case where NaN is used in computation but result is not Nan: `pow(NaN, 0.0)` gives 1.0.

[^safe_int_timestamp]: Putting millisecond timestamp integer in JSON fine, as millisecond timestamp exceeds limit in year 287396. But nanosecond timestamp suffers from that issue.

[^excel_money]: It's recommended to NOT use floating point to store money value. Note that Microsoft Excel uses floating point to represent number, and many financial data are processed in Excel. Excel has rounding so that 0.30000000000000004 is displayed as 0.3 . Only use Excel for finance if you don't require high precision. Doing rough financial analyzing in Excel is fine.

[^epsilon]: That method is not good for large-magnitude numbers. For large numbers, the tolerance should be higher: `abs(a - b) <= max(relative_epsilon * max(abs(a), abs(b)), absolute_epsilon)`. Also note that equality-by-epsilon is not transitive. There are cases where A is close to B, B is close to C, but A is not close to C. Grid-based equality comparision is transitive. [Related](https://lisyarus.github.io/blog/posts/its-ok-to-compare-floating-points-for-equality.html).

[^algebraic_float]: The fact that floating point doesn't satisfy associativity hinders optimizations. If you want to enable these optimization in Rust, use [`algebraic_*`](https://doc.rust-lang.org/std/primitive.f32.html#algebraic-operators) operators. In C/C++ it requires compiler-specific options. See also [Beware of fast-math](https://simonbyrne.github.io/notes/fastmath/). When these optimizations are enabled, computing Nan or Infinity can lead to wrong results. Related: compiler assume integer addition/multiplication has associativity. For signed integer, overflow/underflow breaks the rules, but overflow/underflow is undefined behavior, so compiler assumes the rule still holds. For unsigned integer, associativity/distributivity holds because of the ring property.

## Time

- [Leap second](https://en.wikipedia.org/wiki/Leap_second). Unix timestamp is "transparent" to leap second. Converting between Unix timestamp and UTC time assumes leap second doesn't exist. It's used with leap smear: make the time "stretch" or "squeeze" near a leap second to "hide" existence of leap second.
- Time zone. UTC and Unix timestamp is globally uniform. But human-readable time is time-zone-dependent. It's recommended to store UTC timestamp in database and convert to human-readable time in UI, instead of storing human-readable time in database.
- Daylight Saving Time (DST): In some regions people adjust clock forward by one hour in warm seasons. When DST ends, 1:00 AM to 2:00 AM (in some regions 2:00 AM to 3:00 AM) will run twice, so converting human-readable time in this range to timestamp is ambiguous. [Python has `fold` to address this ambiguity](https://peps.python.org/pep-0495/).
- NTP sync may cause time to "jump backward" or "jump forward".
- It's recommended to configure the server's time zone as UTC. Different nodes having different time zones will cause trouble in distributed system. After changing system time zone, the database may need to be reconfigured or restarted.
- There are two clocks: hardware clock and system clock. The hardware clock itself doesn't care about time zone. Linux treats it as UTC by default. Windows treats it as local time by default.
- Verification of certificate uses time. If time is inaccurate, SSL/TLS may not work.
- The "timestamp" may be in seconds, milliseconds or nanoseconds.
- About `M` and `m` in date format: in Java date format, `M` is month, `m` is minute. But in Python `datetime`, `m` is month, `M` is minute. 
- In Java `Date` and JS `Date`, month number starts by 0, but day number starts by 1.
- In DuckDB, when importing a CSV, it guesses date format based on samples by default. There is ambiguity between `DD-MM-YYYY` and `MM-DD-YYYY`. If all day numbers \<\= 12, DuckDB may guess wrong. [See also](https://duckdb.org/docs/stable/data/csv/auto_detection#dates-and-timestamps)
- Storing time in SQL databases:
  - In PostgreSQL, `timestamp with time zone` (`timestamptz`) is recommended. Although it has "with time zone", it actually doesn't store the time zone. It stores timestamp in UTC. In SQL console, its shown value is auto-converted to session time zone. 
    - Avoid using any zone-less time values on `timestamptz`, such as `'2026-09-30 14:00:00'`, or java `LocalDateTime`. It may wrongly assume time zone is session time zone (or JVM default time zone).
    - Don't compare `timestamp with time zone` with `timestamp`.
  - In MySQL, it's recommended to store UTC time as `datetime`, or timestamp as `bigint`. 
    - The MySQL `timestamp` is 32-bit and cannot represent time after 2038-01-19 03:14:07.
  - Simply storing UTC timestamp in `bigint` avoids all implicit time zone conversion traps, and works across databases.

## Java

- `==` compares object reference. Should use `.equals` to compare object content (Use `Objects.equals` to handle null). 
- Forget to override `equals` and `hashcode` for data class. It will use object identity equality by default in map key and set.
- Mutate the content of map key object (or set element object) makes the container malfunciton (unless the mutation doesn't affect `equals` and `hashcode`).
- Not all `List<T>` are mutable. `Collection.emptyList()` gives immutable list. `Arrays.asList()` gives list that cannot add element.
- Map `get` accepts `Object`, passing a wrong type won't cause compile error.
- A method that returns `Optional<T>` may return `null`.
- Null is ambiguous. If `get()` on a map returns null, it may be either value is missing or value exists but it's null (can distinguish by `containsKey`). Null field and missing field in JSON are all mapped to null in Java object. [See also](https://committing-crimes.com/articles/2025-09-16-null-and-absence/). Similarily, privimtive value 0 can also be ambiguous.
- Implicitly converting `Integer` to `int` can cause `NullPointerException`, same for `Float`, `Long`, etc.
- Return in `finally` block swallows any exception thrown in the `try` or `catch` block. The method will return the value from `finally`.
- About interrupt: Some libraries do blocking IO but ignores interrupt. Some libraries wrap `InterruptedException` into other exceptions. 
- If a class's static initializer throws an exception, the class fails to load (using it gives `NoClassDefFoundError`) and it won't retry loading. Can only recover by restarting process. 
  - It's not recommended to do IO in class static initializer, except for reading resources in jar. The initialization that does IO should be retryable.
- Thread pool does not log exception of tasks sent by `.submit()` by default. You can only get exception from the future returned by `.submit()`. Don't discard the future. And `scheduleAtFixedRate` task silently stop if exception is thrown.
- When debugging, debugger will call `.toString()` to local variables. Some class' `.toString()` has side effect, which cause the code to run differently under debugger. This can be disabled in IDE.
- Before [Java24](https://openjdk.org/jeps/491) virtual thread can be "pinned" when blocking on `synchronized` lock, which may cause deadlock. It's recommended to upgrade to Java 24 if you use virtual thread.
- `finalize()` running too slow blocks GC and cause memory leak. Exceptions out of `finalize()` are not logged. A dead object can resurrect itself in `finalize()`. It's recommended to use [`Cleaner`](https://docs.oracle.com/javase/9/docs/api/java/lang/ref/Cleaner.html) rather than overriding `finalize`.
  - When using `Cleaner`, the registered cleanup callback should not (directly or indirectly) capture the target object.
- `SimpleDateFormat` is not thread-safe.
- `OmitStackTraceInFastThrow` optimization causes exception to have no stacktrace. [See also](https://stackoverflow.com/questions/58696093/when-does-jvm-start-to-omit-stack-traces). The first few exceptions have stacktrace, so the stacktrace may be in early logs.
- JVM has its own DNS cache in memory. It's independent to the operating system's DNS cache.
- Spring AOP doesn't work when directly invoking methods from `this`.
- Java built-in serialization has many issues (security vulnerability, cannot auto adapt adding fields, bypasses constructor, `transient final` is broken, etc.). It's not recommended to use it. Note that Flink still uses Java serialization for job graph[^java_serialize_lambda].
- A `final` field may be read before initialization, which reads the default value (0 for primitive type, null for ref type). Same applies to `static final` fields.
  - The default value of `final` field can be observed outside of constructor, if constructor throws exception and `this` escapes (e.g. by putting `this` to a static field). An object can be partially-initialzied.
- In `WeakHashMap`, if value strong-references key (directly or indirectly), the key is treated strong-referenced and won't be auto-removed. This different to JS `WeakMap`, where value referencing key doesn't prevent key collection.[^weak_hash_map]

[^java_serialize_lambda]: Java serialization can serialize lambdas without requiring extra user biolerplate code. So Flink still uses Java serialization for job graph despite the drawbacks.

[^weak_hash_map]: JS `WeakMap` uses ephemeron mechanism. When the GC scans entries in `WeakMap`, it only scans value if key object is scanned. The JVM GC doesn't have such feature. In `WeakHashMap` the GC will unconditionally scan the value.

## Golang

- `append()` reuses memory region if capacity allows. If a slice is shared, two places appening it may cause unwanted overwritten (or data race).
- `defer` executes when the function returns, not when the lexical scope exits.
- `defer` capture mutable variable's latest value.
- About `nil`:
  - There are nil slice and empty slice (the two are different). There are also nil map and empty map. The nil map can be read like an empty map, but nil map cannot be mutated. (There is no nil string, only empty string.)
  - Interface `nil` weird behavior. Interface pointer is a fat pointer containing type info and data pointer. If the data pointer is null but type info is not null, then it will not equal `nil`.
  - Receiving from or sending to `nil` channel hangs forever.
- Before Go 1.22, [loop variable capture issue](https://go.dev/blog/loopvar-preview).
- Different kinds of timeout. [The complete guide to Go net/http timeouts](https://blog.cloudflare.com/the-complete-guide-to-golang-net-http-timeouts/)
- Having interior pointer to an object keeps the whole object alive. This may cause memory leak.
- Forgetting to cancel context cause `<-ctx.Done()` to deadlock.
- For `WaitGroup`, `Add` must be called before `Wait`. Don't `Add` in a new goroutine (unless with proper synchronization).
- `sync.Mutex` should be passed by pointer not value. Same applies to `sync.WaitGroup` `sync.Cond` `net.Conn` etc. But slices, maps and channels can be passed by value.
- When using `go func() {...}`, should carefully avoid capturing outside `err` variable. Capturing outside `err` will cause data race. [See also](https://www.uber.com/us/en/blog/data-race-patterns-in-go/)
- If channel consumer exits, producing to channel will hang, causing goroutine leak. (Golang channels are unbuffered by default. If consumer exits producer will hang. Even if buffered, producer still hangs when buffer is full.) Debug using [Goroutine leak profiler](https://go.dev/blog/goroutine-leak-profiles).
  - Similarily, if producer early exits without telling consumer (e.g. close channel), and channel unbuffered or buffer is full, the consumer goroutine may leak.
- V1 JSON deserialization field matching is case-insensitive. The [v2 JSON API](https://go.dev/blog/jsonv2) is different.


## C/C++

- Storing a pointer to an element in `std::vector` and then grow the vector, vector may re-allocate content, making element pointer invalid. Same applies to other containers.
- If a function accepts `std::string&`, and literal string (e.g. `"x"`) is passed as argument, the `std::string` object will be short-lived.
- Directly pass-by-value can do implicit copy that hurts performance.
  - There is [copy elision](https://en.cppreference.com/cpp/language/copy_elision) that helps in many cases. But copy elision doesn't work when passing local variable (even it's the last use of local variable). For example, if function `g` accepts arg by value, then `g(f())` can have copy elision, but `auto x = f(); g(x);` cannot elide copy to g's argument. It's recommended to make functions accept object by reference not value.
  - `for (auto x: vec) { ... }` will copy each element in vec. It's recommended to use `for (auto& x: vec)`.
- [Iterator invalidation](https://learnmoderncpp.com/2024/09/04/understanding-iterator-invalidation/). Modifying a container when looping on it.
- `std::remove` doesn't remove but just rearrange elements. `erase` actually removes.
- Destructing a deep tree structure can stack overflow. Solution is to replace recursion with loop in destructor.
- `std::shared_ptr` itself is not atomic (although its reference count is atomic). Mutating a `shared_ptr` itself is not thread-safe. `std::atomic<std::shared_ptr<...>>` is atomic but uses locking.
- For std maps, `map[key]` is not a read-only operation. It will auto-insert default value if the corresponding entry doesn't exist. [See also](https://en.cppreference.com/w/cpp/container/map/operator_at.html)
- For `std::vector<bool>`, result of `operator[]` is a proxy object, not `bool&`.
- [Undefined behaviors](https://en.cppreference.com/cpp/language/ub). The compiler optimizations keep defined behavior the same, but can freely change undefined behavior. Triggering undefined behavior can make program break under optimization. [See also](https://russellw.github.io/undefined-behavior), [see also](https://blog.llvm.org/2011/05/what-every-c-programmer-should-know.html).
  - Accessing uninitialized memory is undefined behavior.
    - After converting binary data byte pointer to struct pointer, using it is treated as using uninitialized memory, even if the memory is initialized, because the object [lifetime](https://en.cppreference.com/w/cpp/language/lifetime.html) hasn't started[^cpp_lifetime] (and it also violates strict aliasing rule).
    - Using a local variable before initializing it is also accessing uninitialized memory.
    - (Before C++26) For a local variable without explicit initialization (e.g. `SomeType value;`), whether it initializes depend on many factors, [see also](https://gaultier.github.io/blog/the_production_bug_that_made_me_care_about_undefined_behavior.html). It's recommended to always initialize local variable (e.g. `SomeType value{};`). ([In C++ 26 it changed](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p2795r5.html))
  - Accessing using null pointer or dangling pointer is undefined behavior.
  - Signed integer overflow/underflow is undefined behavior. If `x` is signed integer, don't use `x > x + 1` to check overflow as it will be optimized to `false`. (But unsigned integer overflow/underflow is not undefined behavior.)
  - Integer dividing by 0 is undefined behavior. (But floating point dividing by 0 is not undefined behavior. It gives ±Infinity or NaN.)
  - Aliasing.
    - Strict aliasing rule. If there are two pointers with type `A*` and `B*`, and there is no subtyping relation between `A` and `B`, then if the two pointers equal, and both pointers are used for accessing memory, then it's undefined behavior. One exception is byte pointer. [^strict_aliasing]
    - Pointer provenance. Each heap allocation or local variable or global variable is a provenance. If two pointers from two different provenances equals, and both pointers are used for accessing memory, then it's undefined behavior. [See also](https://www.ralfj.de/blog/2020/12/14/provenance.html). [^pointer_provenance]
  - `const` can mean both read-only and immutable:
    - If the original object is `const` (e.g. `const SomeType someValue`, `new const SomeType()`), then it's deemed immutable. If you use `const_cast` to turn its pointer to `T*` then change content, it's undefined behavior. [^cpp_mutable]
    - If the original object is not `const`, you can turn pointer to it as `const T*`, in this case `const` means read-only [^readonly]. You can change the object without triggering undefined behavior.
    - `std::move` used on const object cannot avoid deep copying. [^cpp_move]
  - If `bool`'s binary value is neither 0 or 1, using it is undefined behavior. Similarily if an enum's binary value is not valid, using it is undefined behavior.
  - Unaligned memory access is undefined behavior.
  - Data race is undefined behavior.
  - Infinite loop without side effect (no write to shared memory, no IO, etc.) and without volatile load or atomic load is undefined behavior.[^infinite_loop_ub]
  - Using std wrongly can cause undefined behavior. 
    - The comparator passed to `std::sort` must satisfy [strict weak ordering](https://en.cppreference.com/cpp/concepts/strict_weak_order), otherwise it triggers undefined behavior. 
    - For map and set containers, mutating key object is undefined behavior, unless the mutation doesn't affect equality or order/hashcode.
    - For `std::find_if`, the predicate should not mutate the element, unless the mutation doesn't affect predicate results. Same applies to `std::views::filter`.  [Related](https://github.com/CppCon/CppCon2024/blob/main/Presentations/Taming_the_Cpp_Filter_View.pdf), [Related](https://github.com/philsquared/cpponsea2025-slides/blob/main/Presentations/Faster_Safer_Better_Ranges.pdf)
    - ......
  - Undefined behavior can "travel back in time". For `if (a) { b(); }`, if `b()` unconditionally triggers undefined behavior, then compiler can assume `a` is always false. If `a` is true then it triggers undefined behavior before executing `b()`. The deduction can go earlier: the inputs that cause `a` to be true can trigger undefined behavior before computing `a`.
- Global variable initialization runs before `main`. [Static Initialization Order Fiasco](https://en.cppreference.com/w/cpp/language/siof.html).
- Destructors have `noexcept` by default. If exception is thrown out of a `noexcept` function, whole process will crash.
- If destructor is implemented, then you should implement copy constructor or disable copy constructor. If not, it may implicitly copy then double free.
- If polymorphism is involved, base class destructor should be `virtual`. Otherwise freeing base-class-typed pointer won't run subclass fields' destructor.
- When using raw pointer instead of smart pointer, exception may cause delete to not run which causes memory leak.
- In signal handler, don't do any IO or locking, don't `printf` or `malloc`.
- Implicit conversion between signed and unsigned. If `a` is signed -1, `b` is unsigned 0, then `a > b` is true, because it auto-converts `a` into unsigned integer.
  - Note that `char` may be signed or unsigned, depending on platform. It's recommended to always use `signed char` or `unsigned char`, not `char`. [Apple ARM `char` is signed](https://developer.apple.com/documentation/xcode/writing-arm64-code-for-apple-platforms#Handle-data-types-and-data-alignment-properly), [gcc `char` is unsigned in Android, but signed in other platforms](https://stackoverflow.com/questions/2054939/is-char-signed-or-unsigned-by-default).
  - Unsigned overflow is not undefined behavior, but `unsigned short` (16-bit) may implicitly convert to `signed int` (32-bit). Given `unsigned short x = 65535;`, `x * x` will still tigger undedefined behavior. Safe way is `((unsigned int) x) * x`.
- In Windows 64-bit platform, `long` is 32-bit, and `long long` is 64-bit. In other 64-bit platforms, `long` and `long long` are 64-bit.
- Floating point number can implicitly convert to integer.
- The constructor that takes only one argument enables implicit conversion, except when that constructor is `explicit`.
- Constructor field initialization order is same as field declaration order. In `class MyType { int a; int b; MyType(): b(1), a(b + 1) {} }` the constructor will trigger undefined behavior because it firstly initializes `a` using `b + 1` before initializing `b`.
- If the same header file is included in two `.cpp` files with different macros, and the macro difference affect the content in `inline` thing or `template` thing or type definition, then it violates [ODR (one definiton rule)](https://en.cppreference.com/w/cpp/language/definition.html). There will be different compiled functions with the same symbol name, and linker nondeterministically chooses one.
- The dynamic library can bundle its own allocator[^cpp_allocator]. One allocator's allocation should not be freed in another allocator. Passing container (e.g. `vector`) is only safe when allocator matches (and ABI matches). When passing `unique_ptr` across dynamic libraries, it's recommended to use custom deleter.
- `malloc` may return null. When there is no OS overcommit, checking for null can gracefully handle out-of-memory. When overcommit is enabled (often enabled by default), `malloc` can succeed despite out-of-memory, then process get killed when accessing allocated memory. The same also happens in Linux containers. But under overcommit `malloc` can still return null[^malloc_return_null].
  - In C++, the equivalence of `malloc` returning null in `new` is `std::bad_alloc` exception. When exception is disabled, use `new (std::nothrow) TheType`, which may give null.
- C++ namespace pollution. It's not recommended to use `using namespace std;`. Including a header or `using` a namespace may change function overloading behavior.
- Alignment can cause padding in struct.
  - The padding may waste space. Reordering fields may save space.
  - Initializing a struct's fields doesn't reset the padding bytes. The padding bytes may contain the values of previous data in same address. If struct has padding, don't use `memcmp` to compare equality. Need to compare each field.[^padding_uninit]
- Macro is not [hygienic](https://en.wikipedia.org/wiki/Hygienic_macro). A macro-defined local variable could duplicate name with an outside local varaible. If a macro uses a global variable, the use-site local variable with same name could shadow it.
- Don't use `=` to compare equality.
- Don't forget `break` in switch, unless you want fallthrough.

[^padding_uninit]: The padding bytes can be uninitialized, but reading them via a byte pointer doesn't trigger undefined behavior.

[^cpp_lifetime]: Some exceptions: If the byte pointer comes from `malloc` then it's fine. If the object lifetime was started before (byte pointer was converted from valid object pointer), it's also fine. Explicitly calling `std::start_lifetime_as` will start lifetime, which is also fine. But the recommended way is to not do pointer convertion. The recommended way is to have local variable then memcpy into local variable, e.g. `T x; memcpy(&x, byte_pointer, size);`.

[^pointer_provenance]: It's ok to have two provenances' pointers equal, as long as you don't use both for memory access. For example, you can have the pointer-to-after-last-element-in-array, that pointer can equal to another pointer in another provenance, but using that pointer for comparision only is fine. Also, pointer provenance doesn't separately on fields within one allocation, and doesn't separate on different elements in one array. The [XOR linked list](https://en.wikipedia.org/wiki/XOR_linked_list) doesn't work with pointer provenance and should not be used (but if pointers are replaced by arena indexes, XOR linked list can work).

[^cpp_allocator]: The "allocator" here doesn't mean std allocator type. It means the allocator backing `malloc` and `free`, managing its own heap. For example, a dynamic library can static link a piece of jemalloc. And two such different jemalloc can co-exist in a process, and also co-exist with glibc allocator. Each allocator has its own machine code and static data.

[^strict_aliasing]: Using pointer type to hold integer is fine as long as you don't use it to access memory. About byte pointer: turning object pointer into byte pointer then use byte pointer to access memory is fine. But converting byte pointer to object pointer is not fine (exception: converting object pointer to byte pointer then back to object pointer is fine).

[^readonly]: The read-only here is in-language constraint. It should not be confused with read-only memory which is actually immutable.

[^cpp_mutable]: Exception: C++ has interior mutability. Changing `mutable` field of a `const` object is not undefined behavior. [See also](https://en.cppreference.com/w/cpp/language/cv.html). Also, even for const objects, it's mutable in constructor. Const only applies after construction.

[^cpp_move]: The `std::move` itself doesn't move. The `std::move` just converts reference to rvalue reference. When passed a `const T&` it gives `const T&&`. However, the move constructor takes `T&&`, not `const T&&`, so it cannot invoke the move constructor, instead it will invoke copy constructor which takes `const T&`(`const T&&` can convert to `const T&`). In C++, the "moved out" object is still alive and will be destructed. The "move" requires mutating the original object to make it "hollow". So moving cannot work with const object.

[^malloc_return_null]: When overcommit is enabled, `malloc` may still return null. For example, when size argument is too large. Also, when virtual address space size is limited ([RLIMIT_AS](https://man7.org/linux/man-pages/man2/getrlimit.2.html)), `malloc` will return null when the process' virtual address space is used up. However, the cgroup `memory.max` (this is how containers limit memory usage) doesn't make `malloc` fail when OOM, and will make process be OOM-killed when accessing allocated memory.

[^infinite_loop_ub]: Start from C++26, trivial infinite loop (e.g. `for(;;);`) is not undefined behavior.

## Python

- Default argument is a stored value that will not be re-created on every call.
- Be careful about indentation when copying and pasting Python code.
- In conditons, these things are "falsy": 0, `None`, empty string, empty container. Be careful if 0 or empty container represents valid value. Also it can be controlled by implementing `__bool__` method.
- GIL (global interpreter lock) doesn't protect against on-disk data race. Two concurrent threads reading and writing same file may cause data race in file. GIL releases during IO.
- ABI incompatibility. Python version doesn't follow semantic versioning. The native library that works with Python 3.13.x is likely incompatible with Python 3.14.x. Also, the debug version has different ABI to non-debug version. The free-threaded version has different ABI to non-free-threaded version.
- asyncio uses weak references to hold tasks. If a task is not referenced elsewhere it could be silently killed.

## Rust

- [Rust async traps](../2026/Rust%20async%20traps). Summarize:
  - Don't block scheduler thread. Don't use std mutex or any blocking IO in async code, unless it only blocks for very short time.
  - Async code can exit at any await point. Async cleanup should rely on drop (e.g. use [`DropGuard`](https://doc.rust-lang.org/std/mem/struct.DropGuard.html)). Spawning prevents cancellation propagation.
- Lock poisoning may cause outage, [see also](https://lucumr.pocoo.org/2026/11/25/poisoning/). It's recommended to make all important data invariant be protected by database transaction, use `DropGuard` to do cleanup, then use non-poision lock (e.g. [parking_lot](https://docs.rs/parking_lot/latest/parking_lot/)'s).

## SQL Databases

- Null is special:
  - `x = null` doesn't work. `x is null` works. Null does not equal itself, similar to NaN.
  - Unique index allows duplicating null (except in Microsoft SQL server). 
  - `select distinct` treat nulls as the same in some databases. 
  - `count(x)` and `count(distinct x)` ignore rows where `x` is null.
- Date implicit conversion can be timezone-dependent.
- About join:
  - Using multiple joins may cause overcounting. [See also](https://kb.databasedesignbook.com/posts/sql-joins/#understanding-the-problem-of-overcounting).
  - Using `distinct` to "fix" join often gives worse performance. [See also](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/dont-use-distinct-as-a-join-fixer/)
  - I recommend using subquery instead of join if appropriate, because join is "global" but subquery is "local".
- In MySQL (InnoDB), the `utf8` charset doesn't allow 4-byte UTF-8 scalar value. Use `character set utf8mb4`.
- MySQL (InnoDB) default to case-insensitive.
- MySQL (InnoDB) can do implicit conversion by default. `select '123abc' + 1;` gives 124.
- [MySQL (InnoDB) gap lock may cause deadlock](./About%20circular%20reference#mysql-gap-lock-deadlock).
- In MySQL, you can select a column and group by another column. It gives nondeterministic result. (this is disabled start from MySQL 5.7.5, [see also](https://dev.mysql.com/doc/refman/8.4/en/sql-mode.html#sqlmode_only_full_group_by)) 
- MySQL client charset can be different to server charset. Sometimes client charset default to Latin1 even if server charset default to UTF-8. Use `show variables like 'character_set%';` to check.
- Multi-column index `(x, y)` cannot be used when only filtering on `y`. (Except when there are very few different `x` values, database can do a skip scan that uses the index.) Similarily `like 'abc%'` can use index but `like '%abc'` cannot.
- In SQLite, when table is not `strict`, values are dynamically-typed, but it has "type affinity" that does implicit conversion [^sqlite_implicit_conversion] It's recommended to always use `strict` table.
- SQLite by default does not do vacuum. The file size only increases and won't shrink. To make it shrink you need to either manually `vacuum;` or enable `auto_vacuum`.
- In SQLite if you don't set `busy_timeout`, operations will fail directly if database is locked, without auto retry.
- [Foreign key implicit locking may cause deadlock](./About%20circular%20reference#mysql-foreign-key-deadlock).
- When loading database backup, if there is foreign key, child table cannot be loaded before parent table.
- Locking may break repeatable read isolation (it's database-specific).
- Distributed SQL database may doesn't support locking or have weird locking behaviors. It's database-specific.
- If the backend has N+1 query issue, the slowness may won't be shown in slow query log, because the backend does many small queries serially and each individual query is fast.
- Long-running transaction can cause problems (e.g. locking). It's recommended to make all transactions finish quickly.
- If a string column is used in index or primary key, it will have length limit. MySQL applies the limitation when changing table schema. PostgreSQL applies the limitation by erroring when inserting or updating data.
- PostgreSQL `notify` involves global locking if used within transaction, [see also](https://www.recall.ai/blog/postgres-listen-notify-does-not-scale). Also, `listen` malfunctions when used with connection pooling. It also has message size limit.
- In PostgreSQL, incrementally updating a large `jsonb` is slow, as it internally recreates whole `jsonb` data.
- Storing UUID as string in database wastes performance. It's recommended to use database's built-in UUID type.
  - Also, in some places UUID text doesn't have hyphen (e.g. `6cdd4753e57047259dd7024cb27b4c4f` instead of `6cdd4753-e570-4725-9dd7-024cb27b4c4f`). Need to consider it when parsing and comparing UUID.
- Don't treat auto-increment ID as "row number". Auto-increment id is not always contiguous. And auto-increment id order is not always same as transaction commit order (a transaction can allocate auto-increment id early but commit late). And the auto-increment id of firstly-inserted row is not always 1.
- Whole-table locks that can make the service temporarily unusable:
  - `mysqldump` used without `--single-transaction` cause whole-table read lock.
  - In PostgreSQL, `create unique index` or `alter table ... add foreign key` cause whole-table read-lock. To avoid that, use `create unique index concurrently` to add unique index. For foreign key, use `alter table ... add foreign key ... not valid;` then `alter table ... validate constraint ...`.
  - In MySQL (InnoDB) an `update` or `delete` that cannot use index may lock the whole table, not just targeted rows.
- Querying which range a point is in by `select ... from ranges where p >= start and p <= end` is inefficient, even when having composite index of `(start, end)`. [^about_ranges]
- In Microsoft SQL server, the trailing space(s) in string is ignored in comparision.
- Comparing two strings in different collations may cause error, or degrade performance because index cannot be used.
- Whether schema migration succeeds is data-dependent. For example, making a nullable column `not null` will fail if one null exists and column has no default value.
- SQL injection. Don't concat user data into SQL. Use parameter (`?`) for user data.

[^about_ranges]: It's recommended to use spatial index in MySQL and GiST in PostgreSQL for ranges. For non-overlappable ranges, it's possible to efficiently query using just B-tree index: `select * from (select ... from ranges where start <= p order by start desc limit 1) where end >= p` (only require index of `start` column). 

[^sqlite_implicit_conversion]: Some fun facts about Sqlite type affinity: The type `floating point` has integer affinity (because it includes `int`), and will auto-convert real number 1.0 to integer 1. The type `string` has numeric affinity and will auto-convert string "01234" to number 1234.

## Concurrency and Parallelism

- Race conditions related to cancelling. It's possible that the task finishes right after cancelling or right before cancelling.
- Race conditions related to cache. Right after querying from database and right before inserting cache, the data could become stale.
- Execution order may be different to spawn order. If you firstly spawn task A then spawn task B, B may start runnning before A.
  - It also applies to networking requests. If you firstly send request A then B (without waiting for A to finish), server may start processing B before A. Even if server processes A before B, B's response may come before A.
- Time-of-check to time-of-use ([TOCTOU](https://en.wikipedia.org/wiki/Time-of-check_to_time-of-use)).
- Data race. One common example is mutating a shared container.
- [Deadlock and lock-free deadlock](./About%20circular%20reference).
- [MySQL (InnoDB) gap lock may deadlock](./About%20circular%20reference#mysql-gap-lock-deadlock).
- PostgreSQL write skew. In repeatable read level, `select ... where ... for update` does NOT prevent another transaction from inserting new rows that satisfy the query condition, unlike in MySQL. [^pg_write_skew]
- About read-write lock: trying to write lock when holding read lock will deadlock. The correct way is to firstly release the read lock, then acquire write lock, and the conditions that were checked in read lock need to be re-checked.
  - SQL allows a transaction that hold read lock to upgrade to write lock. This mechanism is prone to deadlock.
- Reentrant lock:
  - Reentrant means one thread can lock twice (and unlock twice) without deadlocking. Java `synchronized` and C# `lock` are reentrant.
  - Non-reentrant means if one thread lock twice, it will deadlock. Rust `Mutex` and Golang `sync.Mutex` are not reentrant. Note that it also applies to read-write lock's read locking.
- [False sharing](https://en.wikipedia.org/wiki/False_sharing) of the same cache line costs performance.
- [Memory order](https://en.wikipedia.org/wiki/Memory_ordering). [^memory_order]
  - Release-acquire ordering only have synchronization effect when the acqurire load gets new value (loading old value does not mean it happens-before the store of new value).
- The meaning of `volatile` is different across languages. In Java it has sequential-consistent ordering, in C# it has release-acquire ordering, but in C/C++ it establishes no memory ordering, and doesn't prevent data race UB, just prevents some compiler optimizations.

[^memory_order]: Knowing memory order is only required for building new lock-free data structure, or some raw synchronization. It's recommended to use existing tools (locks, channels, existing lock-free maps) if applicable.

[^pg_write_skew]: It can be solved in serializable level. Without serializable level, it can also be solved by special constraints in schema. For conditional uniqueness constraint, use partial unique index. For range uniqueness constraint, use range type and exclude constraint. For uniqueness across two tables, insert redundant data into another table with unique constraint. (Related: in MySQL repeatable read level, `select ... for update` will do gap lock on index which can prevent write skew, but gap lock may cause deadlock.)

## Common in many languages

- Forget to check for null/None/nil.
- When for looping on a container, inserting to or removing from it (iterator invalidation).
- Unintended sharing of mutable data. For example in Python `[[0] * 10] * 10` does not create a proper 2D array.
- For non-negative integer `(low + high) / 2` may overflow. A safer way is `low + (high - low) / 2`.
- Short circuit. `a() || b()` will not run `b()` if `a()` returns true. `a() && b()` will not run `b()` when `a()` returns false.
- Operator precedence. `a||b && c` is actually `a || (b && c)`.
- Assertion should not be used for validating external data. Validating external data should use proper error handling. Assertion should check internal invariants.
- Confusing default value with missing value. For example, if the balence field is primitive integer, 0 can represent both "balance value not initialized" or "balance is really 0". In C and Python, 0 is treated as false in `if`. Also empty string and null string.
  - The same thing also applies to primitive values in protocolbuffer. To discriminate, field must be marked `optional` and app code must call generated `has*` method to check.
- Using a valid value as "sentinel value", confuse between "failed" and "not present".
  - One example: musl `crypt()` return "\*" on failure, but the "\*" can also represent "no password hash", thus causes vulnerability, [see also](https://sshhole.com/).
- When using profiler: the profiler may by default only include CPU time which excludes waiting time. If your app spends 90% time waiting (e.g. wait on database), the flamegraph may not include that 90% which is misleading.
- The order in hash map is non-deterministic (unless using linked hash map).
- IO buffering. 
  - If you don't flush, it may delay actual write. 
    - A CLI program that don't flush stdout works fine when directly running in terminal, but delays output when used with pipe `|`.
  - If program is force-killed (e.g. `kill -9`) some of its last log may not be written to log file because it's buffered.
  - Successfully writing file just ensures it's visible to other processes. The write may be lost under power loss. It's recommended to use transactional database (e.g. sqlite) for durability.
- Modulo of negative numbers. In Python,  `a % b` is `a - (floor(a / b) * b)`. But in C/C++/Java/C#/JS/Rust/Golang, `a % b` is `a - (roundTowardZero(a / b) * b)`. If `a` is negative then the behavior will be weird.
- Retrying without limit or requesting without timeout can leak resources.
- In C/C++ and Java, literal number starting with 0 will be treated as octal number. (`0123` is 83)
- In Java and Python, there are two kinds of threads: daemon and non-daemon. When main function exits, the program will still be running when a non-daemon thread is running. The thread pool threads are non-daemon by default.
- Using `+` to concat $n$ strings may be $O(n^2)$ because of copying and re-allocating temporary strings. Use mutable string buffer.
- Forget to check return value, proceed when failed.

## File-related

 - When list files in a folder programatically, the result order is not deterministic (may depend on inode order). It may behave differently on different machines even with same files. It's recommended to sort by filename then process if order matters.
  - Note that `ls` by default sorts results. Use `ls -f` to see raw file order.
- The `..` in file path could allow [directory traversal attack](https://en.wikipedia.org/wiki/Directory_traversal_attack).
  - For upload Restful API, it's recommended to make server generate file name (e.g. use UUID as filename), instead of letting client pass filename.
- Creating file doesn't auto create parent folder. It will fail if parent folder doesn't exist. You need to manually create parent folder.
- Leaving half-written file after program crashes. It's recommended to write file by writing to temp file then rename to target location. 
- In Linux file names are case-sensitive, different to Windows and macOS.
- In Linux, file name can contain `\n` `\r` `'` `"`, and file name can be invalid UTF-8.
- Path trailing slash:
  - If `/aaa/bbb` is a symbolic link to a folder, `rm /aaa/bbb` removes the symbolic link, but `rm /aaa/bbb/` may remove files in pointed folder.
  - For `mv x.txt /aaa/bbb`, if `/aaa/bbb` is a folder it will move file into the folder without changing name, but if `/aaa/bbb` doesn't exist it will rename file name to `bbb`. `mv x.txt /aaa/bbb/` ensures no renaming and fails when folder doesn't exist.

## Transitive dependency conflict

Indirectly use different versions of the same package (diamond dependency issue).

- In Java, maven will only pick one version. If there is incompatibility, may result in errors like `NoSuchMethodError` at runtime.
  - Shading can make two versions of the same package co-exist by renaming.
- In JS, mainstream package managers allow two versions of same package to co-exist. Their `let`, `const` global variables and classes will separately co-exist. But other global variables are shared.
  - If two versions of React are used together, it may give "invalid hook call" error.
  - If two versions of a React component library are used together, it may have context-related issues.
- Python doesn't allow two versions of same package to co-exist. (Sometimes this creates "dependency hell".)
- In C/C++ it may give "duplicate symbol" error in static linking.
- Rust allows two different major versions[^rust_semver_dedup] of same crate to co-exist. It de-duplicates according to semantic versioning ([See also](https://doc.rust-lang.org/cargo/reference/semver.html), [See also](https://effective-rust.com/dep-graph.html)). Their global variables also separately co-exist. [Having two major versions of Tokio causes problem](https://rust-lang.github.io/wg-async/vision/submitted_stories/status_quo/alan_creates_a_hanging_alarm.html#addendum-multiple-tokio-major-versions).

[^rust_semver_dedup]: An exception is that, if major versions are all zero, then same minor version dedups. The 0.1 don't dedup with 0.2, but 0.1.1 and 0.1.2 can.

## Linux and bash

- If the current directory is moved, `pwd` still shows the original path. `pwd -P` shows the real path.
- `cmd > file 2>&1` make both stdout and stderr go to file. But `cmd 2>&1 > file` only make stdout go to file but don't redirect stderr.
- There is a capability system for executables, apart from file permission sytem. Use `getcap` to see capability.
- Unset variables. If `DIR` is unset, `rm -rf "$DIR/"` becomes `rm -rf "/"`. Using `set -u` can make bash error when encountering unset variable. 
- Bash has caching between command name and file path of executable. If you move one file in `$PATH` then invoking it in command gives ENOENT. Refresh cache using `hash -r`
- Using a variable unquoted will make spaces separate it into different arguments. For example, if `DIR=/my experiment/`, `rm -rf $DIR` becomes `rm -rf /my experiment/` which will remove `/my` and `experiment/`, not `/my experiment` folder. Safe way is `rm -rf -- "$DIR"`.
  - Also it will make its line breaks treated as space.
- Confusion between option and file name. For `FILE=-rf`, `rm "$FILE"` becomes `rm -rf`. Safer way is `rm -- "$FILE"`.
- `set -e` can make the script exit immediately when a sub-command fails, but it doesn't work inside function whose result is condition-checked (e.g. the left side of `||`, `&&`, condition of `if`). [See also](https://stratus3d.com/blog/2019/11/29/bash-errexit-inconsistency/)
- Symbolic link can point to parent, forming cycle.
- glibc compatibility issue. A program that's build in a new Linux distribution dynamically links with a new version of glibc, then it may be incompatible with old versions of glibc in old systems. Can be workarounded by using containers.
- After a process exits, the same PID can be used by another process.
- When parent process dies, child process doesn't automatically die. This is different to terminal behavior. In terminal, closing terminal or doing Ctrl-C kills subprocesses because terminal kills the process group.


## Backend-related

- K8s `livenessProbe` used with debugger. Breakpoint debugger usually block the whole application, making it unable to respond health check request, thus killed by K8s.
- Don't use `:latest` image. They can change at any time.
- In Redis, getting keys by a prefix `KEYS prefix-*` is a slow operation that will traverse all keys. Use Redis hash map for that use case.
- For caching, null result should also be cached.
- Kafka's message size limit is 1MB by default.
- In Kafka, across partitions, consume order may be different to produce order. If key is null then message's partition is not deterministic.
- In Kafka, if a consumer processes too slow (no acknowledge within `max.poll.interval.ms`, default 5 min), the consumer will be treated as failed, then a rebalance occurs. That timeout is per-batch. If a batch contains too many messages it may reach that timeout even if individual message processing is not slow. Can fix by reducing batch size `max.poll.records`.
- Sending message to Kafka before committing transation, then consumer can read stale data from database.
- Nginx `proxy_buffering` delays SSE.
- If the backend behind Nginx initiates closing the TCP connection, Nginx passive health check treat it as backend failure and temporarly stop reverse proxying. [See also](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- Nginx configuration URL trailing slash. [See also](https://dev.to/danielkun/nginx-everything-about-proxypass-2ona)
- Elasticsearch doesn't allow removing mapping in an index. Dynamic mapping can auto-add mappings that you cannot remove, and it's enabled by default. 
- Elasticsearch terms aggregation result is inaccurate on large datasets. Increasing `shard_size` can alleviate but increase resource usage. Composite aggregation is more accurate.
- When building HTML, use an template engine that escapes text to avoid [XSS attack](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS).
- The database may become offline at any time. 
- When using broadcast to update in-memory state:
  - The Redis pub/sub may lose message if listener temporarily disconnects. One solution is to use Redis streams to avoid losing message. Another is to add periodic polling update.
  - If you use Kafka for broadcasting (using randomly-generated consumer group id), there is a race condition that the new consumer group's initial offset initializes later than initializing in-memory state, so it may miss an initial update message and in-memory state keeps being stale until next update.[^kafka_initial_offset]
- About logging:
  - Having false error logging in normal state. When investigating, the "normal" error log will be misleading.
  - Log spam cause old useful logs to be deleted due to log rolling size limit.
- Retrying without jitter(random delay) cause failure again.
- Initialization failed but exception caught, then it keeps being broken without restarting. Initialization failure should either be retriable within-process or cause process abort.

[^kafka_initial_offset]: In Kafka, a new consumer's offset initializes on first poll **asynchronously**. One workaround is to use `auto.offset.reset=earliest`, then add version check to avoid useless updates when consuming old messages. Another workaround is to synchnnously get end offsets (watermark offsets) then manually seek to the offset, then initialize the in-memory state. Another workaround is to just use periodic polling for update, and kafka message just triggers extra immeidate polling.

## React

- React compares equality using reference equality, not content equality.
  - The objects and arrays that are newly created directly in component function call are treated as always-new. Use `useMemo` to fix [^js_string_primitive].
  - The closure functions that are created directly in component function are also always-new. Use `useCallback` to fix. [^variable_amount_of_callbacks]
  - If an always-new thing is put into `useEffect` dependency array, the effect will run on every component function call. See also [Cloudflare indicent 2025 Sept-12](https://blog.cloudflare.com/deep-dive-into-cloudflares-sept-12-dashboard-and-api-outage/). 
  - Don't forget to include dependencies in the dependency array. And the dependencies also need to be memoed.
  - (If you are using [React compiler](https://react.dev/learn/react-compiler/introduction), no need to do explicit memoization in most cases.)
- About state:
  - State objects themselves should be immutable. Don't directly set fields of state objects. Always recreate whole object.
  - Don't set state directly in component function. State can only be set in callbacks. The same applies to the value in `useRef`.
- `useEffect` without dependency array runs on every component function call. But `useEffect` with empty dependency array `[]` runs only on component mounting.
- Forget clean up in `useEffect`.
- Closure trap (stale closure). Closure can capture a state. If the state changes, the closure still captures the old state. The modern solution is [`useEffectEvent`](https://react.dev/reference/react/useEffectEvent). The old workaround is `useRef`.
  - Note: simply adding state to dependency array may cause unwanted effect cleanup (for `setTimeout`, it can mess up timing, because change of dependency clears and re-adds timeout).
- `useEffect` firstly runs in next iteration of event loop, after browser renders[^react_rendering] the web page. Doing initialization in `useEffect` is not early enough and may cause visual flicker. Use `useLayoutEffect` for early initialization.
- Two effects trigger each other indefinitely. First effect changes dependency of second effect, second effect changes dependency of first effect.
- React server component security traps:
  - The server functions are public Restful APIs. Should do input validation. Don't trust passed user ID. Don't make return value contain secrets.
  - Don't pass secret to client component. Note that the secret may be captured in server function closure [^server_function_closure_capture].

[^variable_amount_of_callbacks]: The `useCallback` is a hook that cannot be called multiple times in a component. If there are variable amounts of callbacks, you can `useMemo` a data structure that contains many callbacks. Or you can just `useMemo` the array of React elements. The React elements (e.g. `<MyComponent x={y}/>`) are just data, not actual DOM.

[^js_string_primitive]: In JS, `string` is primitive type, not object type. In JS you don't need to worry about two strings with same content but different reference like in Java. However the `String` in JS is object and use refernce equality.

[^react_rendering]: Word "render" has ambiguity. The render here means drawing contents on web page. The React component rendering corresponds to calling the component function.

[^server_function_closure_capture]: Next.js encrypts captured values in server function closure, so this is mitigated. But the return value of server function is not encrypted. And the client component props are not encrypted.

## Git

- Rebasing and squashing rewrite history. If local already-pushed history is rewritten, normal push will give conflicts, need to use force push. If remote history is rewritten, normal pull will give conflicts, need to use `--rebase` pulling.
  - Force pushing with `--force-with-lease` can sometimes avoid overwriting other developers' commits. But if you fetch then don't pull, `--force-with-lease` cannot protect.
- Sometimes rebasing requires solving the same conflict many times (because multiple commits touch the same conflict line). Squashing changes before rebasing can avoid it.
- After commiting files, adding these files into `.gitignore` won't automatically exclude them from git. To exclude them, delete them.
  - You can also use `git rm --cached` to exclude them without deleting locally. However, after excluding and pushing, when another coworker pulls, these files will be deleted (not just excluded).
- Reverting a merge doesn't fully cancel the side effect of the merge. If you merge B to A and then revert, then merging B to A again has no effect. One solution is to revert the revert of merge.
  - If you can force push, you can cleanup it: 1. backup the branch, 2. hard reset to commit before merge, 3. cherry pick commits after merge, 4. force push.
- The `git merge upstream main` is often a mistake but may happen to work (it merges both `upstream/HEAD` and local `main` into current branch). The correct one is `git merge upstream/main`. 
- In GitHub, if you accidentally commited secret (e.g. API key) and pushed to public, even if you override it using force push, GitHub will still keep that secret public. [See also](https://trufflesecurity.com/blog/guest-post-how-i-scanned-all-of-github-s-oops-commits-for-leaked-secrets), [Example activity tab](https://github.com/SharonBrizinov/test-oops-commit/compare/e6533c7bd729957b2eb31e88065c5158d1317c5e...9eedfa00983b7269a75d76ec5e008565c2eff2ef)
- In GitHub, if there is a private repo A and you forked it as B (also private), then when A becomes public, the private repo B's content is also publicly accessible, even after deleting B. [See also](https://trufflesecurity.com/blog/anyone-can-access-deleted-and-private-repo-data-github).
- GitHub by default allows deleting a release tag, and adding a new tag with same name, pointing to another commit. It's not recommended to do that. It breaks build system caching. It can be disabled in rulesets configuration.
- In Windows, Git often auto-convert cloned text files to be CRLF line ending. But in WSL many software (e.g. bash) doesn't work with CRLF.
- macOS auto adds `.DS_Store` files into every folder. It's recommended to add `**/.DS_Store` into `.gitignore`.
- Renaming file that only changes letter case won't be tracked by git in Windows and macOS (because file name is case-insensitive). Renaming using `git mv` works normally.
- Git merge is not commutative or associative. Different merging order may give different results.
- About submodules:
  - A submodule's core is a gitlink, the gitlink stores a commit hash. (gitlink is not file, but it can be changed and the change can be commited like file. Checking out another commit within submodule repo is similar to "editing gitlink".)
  - Cloning by default doesn't clone submodules. The submodules will appear as empty folder, but the gitlink is valid.
  - After switching branch (or merging upstream), the commited gitlink can change, but the local gitlink doesn't auto update by default (submodule is similar to independent git repo). Then there is "fake change" of submodule gitlink. Don't accidentally commit the fake changes. Use `git submodule update --init --recursive` to update submodules.
  - You can make the submodule gitlink point to your private commit, then push parent repo. Other developers then cannot update the submodule, because content pointed by gitlink is not on server.
  - After changing `.gitmodules` config file, the submodules don't auto update by default.
  - Inconsistency between `.gitmodules` config file and submodule git repo config.
  - About the config `submodule.recurse`: it makes submodules auto update after switching branch. But it doesn't auto update submodules after merging, or after cloning. And if it's enabled, pushing in parent implicitly pushes in submodules.
  - In a shallow submodule, the `remote.origin.fetch` will hardcode the branch name, which breaks when branch name changes. Need to manually change fetch refspec (e.g. `git -C path/to/submodule config remote.origin.fetch "+refs/heads/*:refs/remotes/origin/*"`)
  - In a shallow submodule, pushing may fail because the remote server may now know about some history commits, and the shallow clone contains no such history.
  - The submodules are in detached HEAD mode by default, which means it's not in a specific branch. New commits based on detached HEAD is not referenced by any branch and may be lost. Switch to a real branch before committing in submodule. Note that after updating submodule it becomes detached HEAD again.



## Networking

- Some routers and firewall silently kill idle TCP connections without telling application. Some code (like HTTP client libraries, database clients) keep a pool of TCP connections for reuse, which can be silently invalidated (using these TCP connection will get RST). To solve it, configure system TCP keepalive. [See also](https://tldp.org/HOWTO/html_single/TCP-Keepalive-HOWTO/) [^keepalive]
- The result of `traceroute` is not reliable. [See also](https://gekk.info/articles/traceroute.htm). Sometimes [tcptraceroute](https://linux.die.net/man/1/tcptraceroute) is useful.
- TCP slow start can increase latency. Can be fixed by disabling `tcp_slow_start_after_idle`. [See also](https://ably.com/blog/optimizing-global-message-transit-latency-a-journey-through-tcp-configuration)
- TCP sticky packet. Nagle's algorithm delays packet sending. It will increase latency. Can be fixed by enabling `TCP_NODELAY`. [See also](https://brooker.co.za/blog/2024/05/09/nagle.html) 
- The HTTP protocol does not explicitly forbit GET and DELETE requests to have body. Some places do use body in GET and DELETE requests. But many libraries and HTTP servers does not support them.
- HTTP header doesn't support UTF-8. If a header may contain non-ASCII character, it should be encoded to ASCII (using urlencode etc.)
- HTTP GET request is cached by default (unless specified by `Cache-Control` header). Also, some frontend frameworks do prefetching, which sends GET request before user clicks it.
- One IP can host multiple websites, distinguished by domain name. The HTTP header `Host` and SNI in TLS handshake carries domain name, which are important. Some websites cannot be accessed via IP address.
- CORS (cross-origin resource sharing). For requests to another website (origin), the browser will prevent JS from getting response, unless the server's response contains header `Access-Control-Allow-Origin` and it matches client website. This requires configuring the backend. Passing cookie to another website involves more configuration. If your frontend and backend are in the same website then there is no CORS issue.
- [Reverse path filtering](https://en.wikipedia.org/wiki/Reverse-path_forwarding). When routing is asymmetric, packets from A to B use different interface than packets from B to A, then reverse path filtering rejects valid packets.
- In old versions of Linux, if `tcp_tw_recycle` is enabled, it aggressively recycles connection based on TCP timestamp. NAT and load balancer can make TCP timestamp not monotonic, so that feature can drop normal connections.
- When using SSL/TLS in private network unconnected to internet, the client may try to check certificate revocation status from internet, which will timeout.
- Certificate expire. Examples: [Starlink incident](https://www.appviewx.com/blogs/expired-certificate-causes-high-profile-service-outage-proving-certificate-automation-is-critical/), [LinkedIn incident](https://www.appviewx.com/blogs/linkedin-certificate-expiry-fiasco-third-times-a-charm/), [Microsoft Teams incident](https://www.exoprise.com/2020/02/04/teams-outage-expired-certificate/)
  - Auto certificate renewal may silently stop working. [Example](https://github.com/bazelbuild/bazel/issues/28101#issuecomment-3693346788)
- DNS caching. Changings related to DNS can take long time to take effect.
- Many TCP connetions in TIME_WAIT state can use up ephemeral port space, then new TCP connection cannot start. See also: [Bluesky incident](https://pckt.blog/b/jcalabro/april-2026-outage-post-mortem-219ebg2), [Thoughts on the Bluesky public incident write-up](https://surfingcomplexity.blog/2026/04/12/thoughts-on-the-bluesky-public-incident-write-up/)
- Domain name trailing dot. `example.com` and `example.com.` refers the the same domain name in most cases.
- URL-encoding multi-representation. For example, `/%61dmin/` is equivalent to `/admin/`. Checking URL prefix using `url.pathname.startsWith("/admin/")` is unsafe.
- Related: [Falsehoods programmers believe about networks](https://blog.erratasec.com/2012/06/falsehoods-programmers-believe-about.html)

[^keepalive]: Note that [HTTP/1.0 Keep-Alive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Keep-Alive) is different to TCP keepalive.

## Locale

- The upper case and lower case can be different in other natural languages. In Turkish (tr-TR) lowercase of `I` is `ı` and upper case of `i` is `İ`. The `\w` (word char) in regular expression can be locale-dependent.
- The upper case of German letter ß is SS (two characters, not one). But the lower case of SS is ss, not ß. 
- Letter ordering is different in some other natural languages. Regular expression `[a-z]` may malfunction in other locale. 
- PostgreSQL linguistic sorting (collation) depends on glibc by default. Upgrading glibc may cause index corruption due to changing of linguistic order. [See also](https://wiki.postgresql.org/wiki/Locale_data_changes). Related: [Docker Postgres Image issue](https://x.com/gwenshap/status/1990942970682749183)
- Text notation of floating-point number is locale-dependent. `1,234.56` in US correspond to `1.234,56` in Germany.
- CSV normally use `,` as spearator. But in Germany locale separator is `;`.
- [Han unification](https://en.wikipedia.org/wiki/Han_unification). The same scalar value may appear differently in different locales. Usually a font will contain variants for different locales. Correct localization requires choosing the correct font variant. [HTML code](https://github.com/qouteall/qouteall-blog/blob/main/blog/2025/unicode-unification-example.html) ![](unicode_unification_example.png)

## Regular expression

- Regular expression cannot parse the syntax that allows infinite nesting (because it uses finite state machine. Infinite nesting require infinite states). HTML allows infinite nesting. But it's ok to use regex to parse HTML of a specific website.
- Regular expression behavior can be locale-dependent (depending on which regular expression engine).
- There are many different "dialects" of regular expression. Don't assume a regular expression that works in JS can work in Java.
- A separate regular expression validation can be out-of-sync with actual data format. [Crowdstrike incident](https://www.crowdstrike.com/wp-content/uploads/2024/08/Channel-File-291-Incident-Root-Cause-Analysis-08.06.2024.pdf) was caused by a wrong separate regular expression validation. It's recommended to **avoid separate regular expression validation. Reuse parsing code for validation**. See also: [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
- Email validation is not easy. [See also](https://stackoverflow.com/questions/201323/how-can-i-validate-an-email-address-using-a-regular-expression)
- Backtracking performance issue. See also: [Cloudflare indicent 2019 July-2](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/), [Stack Exchange incident 2016 July-20](https://stackstatus.tumblr.com/post/147710624694/outage-postmortem-july-20-2016)
- Double escape. To match literal `\`, use regexp `\\`. And writing the string literal of that regexp in language is `"\\\\"`.

## Microsoft-related

- When using Microsoft Excel to open a CSV file, Excel will do a lot of conversions, such as date conversion (e.g. turn `1/2` and `1-2` into `2-Jan`) and Excel won't show you the original string. [The gene SEPT1 was renamed due to this Excel issue](https://en.wikipedia.org/wiki/SEPTIN1). Excel will also make large numbers inaccurate (e.g. turn `12345678901234567890` into `12345678901234500000`) and won't show you the original accurate number, because Excel internally use floating point for number. Related: [2010 British intelligence phone number issue](https://blog.statwolf.com/when-common-excel-mistakes-have-gotten-people-into-trouble-and-how-you-can-avoid-them).
- Windows limits command length to 32767 WTF-16 code units. [See also](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-createprocessw)
- In Windows the default stack size of main thread is 1MB, but in Linux and macOS it's often 8MB. It's easier to stack overflow in Windows by default.
- Windows limits path length to be 260 WTF-16 code units by default.
- [Windows file short name](https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file#short-vs-long-names). For example, `C:\PROGRA~1` can refer to `C:\Program Files`.
- The filesystem operations are often slower than Linux/macOS, especially when antimalware is involved.

## Other

- YAML:
  - YAML is space-sensitive, unlike JSON. `key:value` is wrong. `key: value` is correct.
  - YAML doesn't allow using tab for indentation.
  - [Norway country code `NO` become false if unquoted](https://www.bram.us/2022/01/11/yaml-the-norway-problem/).
  - [Git commit hash may become number if unquoted](https://tmendez.dev/posts/rng-git-hash-bug/).
  - Two different extensions of YAML file: `.yml` and `.yaml`. Some places only accept one of them.
  - See also: [The yaml document from hell](https://ruudvanasseldonk.com/2023/01/11/the-yaml-document-from-hell)
  - YAML template command injection, [see also](https://www.wiz.io/blog/red-agent-snowflake-copilot-cicd-bug).
- It's recommended to configure billing limit when using cloud services, especially serverless. See also: [ServerlessHorrors](https://serverlesshorrors.com/)
- [Big endian and little endian](https://en.wikipedia.org/wiki/Endianness) in binary file and net packet.
- The current working directory can be changed by system call (e.g. `chdir`).
- The formats `.zip` and `.mp4` are container formats. They can hold many different kinds of formats inside.
- Sorting number strings is different to sorting numbers. "10" is smaller than "9" in string comparision.
- Configuration override. Many frameworks have configuration override mechanisms. Sometimes one configuration is correct but it still malfunctions, because another higher-priority configuraiton overrides it. An env var, a command-line argument or some config file in a faraway folder can override your config (it's framework-specific).
- Duplicated configuration. When one place changes, another place must change accordingly. Forgeting changing one causes problem. It's recommended to make configurations have single-source-of-truth.
- String concat hurts [greppability](https://morizbuesing.com/blog/greppability-code-metric/). For example if there are two Kafka topics `admin-access-log` `guest-access-log`, don't use `userType + "-access-log"` to get topic name. Make full name exist in code, otherwise it cannot be text-searched. For constants like port number, don't use addition.

