**Differences compared to System.IO**

A list of AlphaFS methods that behave slightly different than `System.IO`.

<br />**System.IO.Directory.Exists()**
<br />`System.IO.Directory.Exists()` internally throws a `System.ArgumentException: Illegal characters in path` when encountering the long path notation: `\\?\` and returns `False`, even if the folder exists.
AlphaFS returns `True` when the folder exists.
<br />This also applies to `System.IO.Path.GetFullPath()`


<br />**System.IO.Path.GetFullPath()**
<br />Input Path: `\\?\GLOBALROOT\device\harddisk0\partition1\`
<br />System.IO: `Caught [System.IO] System.ArgumentException: [Paths that begin with \\?\GlobalRoot are internal to the kernel and should not be opened by managed applications.`
<br />AlphaFS: Returns Input Path: `\\?\GLOBALROOT\device\harddisk0\partition1\`

