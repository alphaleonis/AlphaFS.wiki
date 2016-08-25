**Differences compared to System.IO**

(2016-08-25) `System.IO.Directory.Exists()` internally throws a `System.ArgumentException: Illegal characters in path` when encountering the long path notation: `\\?\` and returns `False`, even if the folder exists.
AlphaFS returns `True` when the folder exists.