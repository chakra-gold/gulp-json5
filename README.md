# gulp-json5

A gulp plugin to convert [JSON5](http://json5.org/) files to JSON.

## Recap (2014–2023)

- **Aug 2014:** first release (0.0.1, then 0.0.2 with a new package description): the plugin, the `beautify`
  option and a working example in `example/`.
- **2015–2016:** two community pull requests merged: output paths follow the input glob (PR #1) and `json5` is
  required in lower case, so the plugin works on case-sensitive file systems (PR #4).
- **Sep 2023:** README license line updated. Kept as an archive of old work.
- Still open: PR #2 (better error messages) and PR #7 (output strict JSON).

**Status:** inactive, no commits since 29 Sep 2023. History in [`CHANGELOG.md`](CHANGELOG.md).

## Information

<table>
<tr>
<td>Package</td><td>gulp-json5</td>
</tr>
<tr>
<td>Description</td>
<td>Convert <a href="http://json5.org/">JSON5</a> to JSON with gulp.</td>
</tr>
<tr>
<td>Node Version</td>
<td>>= 0.10</td>
</tr>
</table>

## Installation

```
npm install --save-dev gulp-json5
```

## Usage

```js
var gulp = require('gulp');
var json5 = require('gulp-json5');

gulp.task('default', function() {
  return gulp.src('src/**/*.json5')
    .pipe(json5({
      beautify: true // default
    }))
    .pipe(gulp.dest("./build"));
});

```

#### You can view more examples in the [example folder](example/).

### Options
* `beautify` - Causes the resulting file to be pretty-printed.

## LICENSE

(MIT License)

▲ 2014 Diogo Karma <dnechtan@gmail.com> ▲ https://karmas.digital

Permission is hereby granted, free of charge, to any person obtaining
a copy of this software and associated documentation files (the
"Software"), to deal in the Software without restriction, including
without limitation the rights to use, copy, modify, merge, publish,
distribute, sublicense, and/or sell copies of the Software, and to
permit persons to whom the Software is furnished to do so, subject to
the following conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE
LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION
OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION
WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
