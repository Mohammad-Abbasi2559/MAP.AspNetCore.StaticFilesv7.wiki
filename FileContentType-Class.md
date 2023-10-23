# Feature of FileContentType class

This `static` class work with content type.

## Methods

### string? GetContentType(string name)

* Get Mime Type from file name

**Note :** This method return null when file extension is incorrect

### bool TryContentType(string fileName)

* Check file extension is correct or not.

### bool TryContentType(string fileName, out string? contentType)

* Check file extension is correct or not and return content type

#### [Back to Home wiki page](https://github.com/Mohammad-Abbasi2559/MAP.AspNetCore.StaticFilesv7/wiki)