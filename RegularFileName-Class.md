# Feature of RegularFileName class

This `static` class create unique file name

## Methods

### string SetNameWithOutExtension(string name, out string? extension, bool SetEnDigits = false)

This method creates a unique name for your file and short your file name to don't exception url

**Note :** This method set file name with out Extension

#### Variables

* name : File name
* extension : Extension that read from file name
* SetEnDigits : Set true if you want Persian/Arabic digits convert to English digits

### string SetNameWithExtension(string name, bool SetEnDigits = false)

This method creates a unique name for your file and short your file name to don't exception url

#### Variables

* name : File name
* SetEnDigits : Set true if you want Persian/Arabic digits convert to English digits

### string SetNameWithExtension(string name, string extension, bool SetEnDigits = false)

This method creates a unique name for your file and short your file name to don't exception url

#### Variables

* name : File name
* extension : Extension that read from file name
* SetEnDigits : Set true if you want Persian/Arabic digits convert to English digits

### string RemoveGuidFromNameWithOutExtension(string name, out string extension)

This method remove unique code from file name and remove extension

#### Variables

* name : File name
* extension : Extension that read from file name

### string RemoveGuidFromNameWithExtension(string name)

This method remove uniqe code from file name

### string ToEnDigits(string input)

This method change Persian/Arabic digits to English digits


#### [Back to Home wiki page](https://github.com/Mohammad-Abbasi2559/MAP.AspNetCore.StaticFilesv7/wiki)