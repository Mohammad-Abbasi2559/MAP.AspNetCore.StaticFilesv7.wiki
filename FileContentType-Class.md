# Feature of FileContentType class

This `static` class work with content type.

## Methods

### `string? GetContentType(string name)`

* Get Mime Type from file name

### `bool TryContentType(string fileName)`

* Check file extension is correct or not.

### `bool TryContentType(string fileName, out string? contentType)`

* Check file extension is correct or not and return content type