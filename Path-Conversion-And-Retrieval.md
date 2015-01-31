Path retrieval/conversion results are always compared to System.IO
to ensure the highest compatibility with .NET.

In cases where System.IO fails, AlphaFS also fails, unless AlphaFS succeeds
in a successful conversion/retrieval.

[[Path.GetPathRoot()|Path.GetPathRoot()]]
