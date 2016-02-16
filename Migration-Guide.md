This is a guide to migrating old code to the newer APIs

# APIv1 -> APIv2

* `execFilePath` replaced by `execNode`:
  * `static execNode(filePath: String, args: Array<string> = [], options: Object = {stream: 'stdout'})`

* `findFile()` guaranteed available (added in v1.0.2)

# APIv2 -> APIv3

* `exec()` now throws an error when data is encountered on `stdout`, unless either `options.throwOnStdErr` (added in v2.0.5) is set to false, or stream is *not* set to `stdout`.

## Notable changes

* `stream: 'both'` added to `exec()`, allowing data to be gathered from `stdout` and `stderr` (added in v3.1.2)
* An optional third parameter `colStart` was added to `rangeFromLineNumber()` in v3.2.0, allowing a starting column for the range to be specified.
* The `parse()` method gained an optional fourth parameter `flags`, allowing modification of the RegEx flags used

# API v3 -> API v4

* `rangeFromLineNumber()` guaranteed available (added in v3.1.0)
* `tempFile()` guaranteed available (added in v3.1.3)
* `findFileAsync()` guaranteed available (added in v3.4.0)
* `findFile()` renamed to `find()`

# API v4

## Notable changes

* `findCached()` and `findCachedAsync()` added in v4.1.0
* `FindCache` exported, allowing `FindCache.clear()` to be called if necessary (v4.1.1)
* `tempFiles()` added in v4.3.0

----

## Notes
* `createElement` was added in v3.3.5 and removed in v4.3.1, apparently due to a complete lack of use.
