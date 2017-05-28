**Long Path Usage**

AlphaFS automatically enables long path support for its methods.
<br />This means you never have to fiddle again with long path prefixes such as : `\\?\` or `\\?\UNC\`

Most AlphaFS methods support long paths, please look here to see [methods without long path support](https://github.com/alphaleonis/AlphaFS/wiki/Methods-without-long-path-support.).


<br/>**C#**

AlphaFS is a **true** drop-in replacement, this means that replacing the statement: `using System.IO` with:
<br />`using Alphaleonis.Win32.Filesystem` is sufficient to use AlphaFS!

    // Will all be handled as a long path by AlphaFS.
    Alphaleonis.Win32.Filesystem.File.Delete("C:\Data\test.txt");
    Alphaleonis.Win32.Filesystem.File.Delete("\\?\C:\Data\test.txt");
    Alphaleonis.Win32.Filesystem.File.Delete("\\host\c$\Data\test.txt");
    Alphaleonis.Win32.Filesystem.File.Delete("\\?\UNC\host\c$\Data\test.txt");


<br />**PowerShell**

To enable AlphaFS from PowerShell, an: `Import-Dll -Name 'C:\Path-to-AlphaFS.dll'` is needed first.
<br />AlphaFS methods can be accessed in the following manner:

    PS C:\> [Alphaleonis.Win32.Filesystem.File]::Delete('C:\Data\test.txt')
    PS C:\> [Alphaleonis.Win32.Filesystem.File]::Delete('\\?\UNC\host\c$\Data\test.txt')


<br />**Minimize Get FullPath and Path Validation**
<br />When a method is executed, the given path to the file or directory is first resolved to get the full path.
<br />After that, numerous checks are applied to make sure that the supplied path is a valid path that can be used by the method.
<br />Of course this all happens in the blink of an eye and you will never notice any delays. You can however reduce these checks and thus increase the overall speed of your script or application.

If you are going to apply multiple actions on a file or directory, (create, get attributes, copy, delete, ...)
you can either create a `FileInfo()` or `DirectoryInfo()` object and use this instance to do most of the processing, or you can make use of the `PathFormat` parameter.

Some methods support the [PathFormat](http://alphafs.alphaleonis.com/doc/2.1/api/html/5E9EE47E.htm) parameter,
to see if a method supports the `PathFormat`, simple do this:

    PS C:\> [Alphaleonis.Win32.Filesystem.File]::Delete

    OverloadDefinitions
    -------------------
    static void Delete(string path)
    static void Delete(string path, bool ignoreReadOnly, Alphaleonis.Win32.Filesystem.PathFormat pathFormat)
    static void Delete(string path, bool ignoreReadOnly)

We see that the second overload supports the `PathFormat` parameter, now let's use it.
<br />First, we create a long path string and store it in a variabele:

    PS C:\> $longPath = [Alphaleonis.Win32.Filesystem.Path]::GetLongPath('\\host\c$\Data\test.txt')`
    PS C:\> $longPath
    \\?\UNC\host\c$\Data\test.txt

Second, we supply the long path variable to the AlphaFS method:

    PS C:\> [Alphaleonis.Win32.Filesystem.File]::Delete($longPath, $True, [Alphaleonis.Win32.Filesystem.PathFormat]::LongFullPath)

And that's it! AlphaFS sees the `LongFullPath` parameter and automatically skips full path resolving and
path validation checks. Note that these have already been applied when using the `[Alphaleonis.Win32.Filesystem.Path]::GetLongPath()` method.


<br />**Prefer Directory.EnumerateXxx() methods instead of Directory.GetXxx() methods**

The `EnumerateDirectories()` and `GetDirectories()` methods differ as follows: When you use `EnumerateDirectories()`, you can start enumerating the collection of names
before the whole collection is returned; when you use `GetDirectories()`, you must wait for the whole array of names to be returned before you can access the array.

So, the big real-life difference: `GetXxx()` methods will fill up your memory with the entire array!
Therefore, when you are working with many files and directories, `EnumerateXxx()` can be more efficient.


<br />**Example of using Transactions (TxF)**

    using (var ts = new TransactionScope(TransactionScopeOption.RequiresNew))
    {
        // KernelTransaction is in AlphaFS.
        var kt = new KernelTransaction(Transaction.Current);

        // Append "hello" to text file named "text.txt"
        Alphaleonis.Win32.Filesystem.File.WriteAllText(kt, "text.txt", "hello");

        // No text appended because exception will be thrown.
        throw new Exception("oops");

        ts.Complete();
    }