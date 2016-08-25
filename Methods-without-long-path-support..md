**The following AlphaFS methods do not support long paths, due to MAX_PATH limitation of the WIN 32 API functions.**


`Directory.GetCurrentDirectory()`
`Directory.SetCurrentDirectory()`

`File.CreateSymbolicLink()`

`Shell32.GetFileAssociation()`
`Shell32.GetFileIcon()`
`Shell32.GetFileInfo()`


<br /><br />**Differences compared to System.IO:**

(2016-08-25) `System.IO.Directory.Exists()` internally throws a `System.ArgumentException: Illegal characters in path` when encountering the long path notation: `\\?\` and returns `False` as a result, even if the folder exists.
AlphaFS returns `True` when the folder exists.