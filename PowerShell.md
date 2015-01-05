Make sure that AlphaFS.dll is not blocked (because of archive download).
<br />Check file Properties > Details and click button "Unblock" if shown.

<br />
Minimal usage would be something like:


    #Load AlphaFS, method 1
    Import-Module -Name 'C:\AlphaFS\AlphaFS.dll'

    #Load AlphaFS, method 2
    [Reflection.Assembly]::LoadFile('C:\AlphaFS\AlphaFS.dll')

    #Use AlphaFS function
    [Alphaleonis.Win32.Filesystem.Directory]::EnumerateDirectories('C:\')


If you'd prefer a shorter reference, assign the full namespace to a PowerShell variable:

    #Assign namespace to a variable
    $AlphaFSDir = Alphaleonis.Win32.Filesystem.Directory

    And then use the short form:
    $AlphaFSDir::EnumerateDirectories('C:\')


Example File.GetFileSystemEntryInfo():

    $fsei = [Alphaleonis.Win32.Filesystem.File]::GetFileSystemEntryInfo($Env:WinDir + '\notepad.exe')
    $fsei

    AlternateFileName :
    Attributes        : Archive
    Created           : 2-12-2014 18:33:10
    FileName          : notepad.exe
    FileSize          : 221184
    FullPath          : C:\WINDOWS\notepad.exe
    IsDirectory       : False
    IsMountPoint      : False
    IsReparsePoint    : False
    IsSymbolicLink    : False
    LastAccessed      : 2-12-2014 18:33:10
    LastModified      : 29-10-2014 03:16:10
    LongFullPath      : \\?\C:\WINDOWS\notepad.exe