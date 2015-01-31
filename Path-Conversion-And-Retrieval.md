In the AlphaFS unit tests, path conversion/retrieval results are always
compared to `System.IO` to ensure the highest compatibility with .NET.

AlphaFS should of course match with `System.IO` as much as possible, although in some cases it will not.
<br />This is due to `System.IO` not being able to handle the *long path format* in a consistent way.

For example: `System.IO.Path.GetPathRoot()`

    Input Path: [\\SERVER001\Share]
    System.IO : [\\SERVER001\Share]
    AlphaFS   : [\\SERVER001\Share]

    // Use UNC long path notation.
    Input Path: [\\?\UNC\SERVER001\Share]
    System.IO : [\\?\UNC]
    AlphaFS   : [\\?\UNC\SERVER001\Share]


[[Path.GetPathRoot()|Path.GetPathRoot()]]
