In the AlphaFS unit tests, path conversion/retrieval results are always
compared to System.IO to ensure the highest compatibility with .NET.

AlphaFS should of course match with System.IO as much as possible.
<br />However, in some cases AlphaFS will not.

For example: `System.IO.Path.GetPathRoot()`

    Input Path: [\\?\UNC\SERVER001\Share]
    System.IO : [\\?\UNC]
    AlphaFS   : [\\?\UNC\SERVER001\Share]


[[Path.GetPathRoot()|Path.GetPathRoot()]]
