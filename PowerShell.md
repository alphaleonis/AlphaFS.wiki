<br />**Unblock AlphaFS.dll**

Make sure that AlphaFS.dll is not blocked (due to archive download).
<br />Check: File Properties > Details and click button "Unblock" if shown.


<br />**Import Module**

    # Load AlphaFS (Method 1).
    PS C:\> Import-Module -Name 'C:\AlphaFS\AlphaFS.dll'

    # Load AlphaFS (Method 2).
    # Returns a System.Reflection.Assembly instance.
    PS C:\> $assembly = [Reflection.Assembly]::LoadFile('C:\AlphaFS\AlphaFS.dll')
    PS C:\> $assembly

    GAC    Version        Location
    ---    -------        --------
    False  v4.0.30319     C:\AlphaFS\AlphaFS.dll

<br />**AlphaFS Class**
<br />Some AlphaFS classes to use in PowerShell:

    (.NET) Alphaleonis.Win32.Filesystem.Directory
    (.NET) Alphaleonis.Win32.Filesystem.DirectoryInfo
    (.NET) Alphaleonis.Win32.Filesystem.File
    (.NET) Alphaleonis.Win32.Filesystem.FileInfo
    (.NET) Alphaleonis.Win32.Filesystem.Path
    (AlphaFS) Alphaleonis.Win32.Filesystem.Device
    (AlphaFS) Alphaleonis.Win32.Network.Host

A plethora of functions (methods) is available, be sure to explore them all.

    # Show static methods from Directory class.
    PS C:\> [Alphaleonis.Win32.Filesystem.Directory] | gm -Static

    TypeName: Alphaleonis.Win32.Filesystem.Directory

    Name                             MemberType Definition
    ----                             ---------- ----------
    Compress                         Method     static void Compress(string path, Alphaleonis.Win32.Filesystem.Directory...
    Copy                             Method     static void Copy(string sourcePath, string destinationPath), static void...
    CountFileSystemObjects           Method     static long CountFileSystemObjects(string path, Alphaleonis.Win32.Filesy...
    CreateDirectory                  Method     static Alphaleonis.Win32.Filesystem.DirectoryInfo CreateDirectory(string...
    ...

<br />**AlphaFS References**

    # Call the CreateDirectory() method from the Directory class.
    PS C:\> [Alphaleonis.Win32.Filesystem.Directory]::CreateDirectory('C:\MyFolder')

    # If you prefer a shorter reference, assign the TypeName to a PowerShell variable.
    PS C:\> $AlphaFSDir = [Alphaleonis.Win32.Filesystem.Directory]

    # And then use the short form.
    # Created compressed directory.
    PS C:\> $AlphaFSDir::CreateDirectory('C:\MyCompressedFolder', $True)

<br />**Example: Get a FileSystemEntryInfo object of a file**

    # Get a FileSystemEntryInfo object of a file.
    PS C:\> $fsei = [Alphaleonis.Win32.Filesystem.File]::GetFileSystemEntryInfo($Env:WinDir + '\notepad.exe')
    
    PS C:\> $fsei.GetType()

    IsPublic IsSerial Name                                     BaseType
    -------- -------- ----                                     --------
    True     True     FileSystemEntryInfo                      System.Object

    
    PS C:\> $fsei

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

<br />**Example: Get a FileSystemEntryInfo object of a directory**

    # Get a FileSystemEntryInfo object of a directory.
    PS C:\> $fsei = [Alphaleonis.Win32.Filesystem.File]::GetFileSystemEntryInfo($Env:WinDir)
    PS C:\> $fsei

    AlternateFileName :
    Attributes        : Directory
    Created           : 22-8-2013 15:36:15
    FileName          : Windows
    FileSize          : 0
    FullPath          : C:\WINDOWS
    IsDirectory       : True
    IsMountPoint      : False
    IsReparsePoint    : False
    IsSymbolicLink    : False
    LastAccessed      : 28-12-2014 00:54:51
    LastModified      : 28-12-2014 00:54:51
    LongFullPath      : \\?\C:\WINDOWS

<br />**Example: Get a DirectoryInfo object of a directory**

    # Get a DirectoryInfo object of a directory.
    PS C:\> $dirInfo = New-Object -TypeName Alphaleonis.Win32.Filesystem.DirectoryInfo($Env:WinDir)
    
    PS C:\> $dirInfo.GetType()

    IsPublic IsSerial Name                                     BaseType
    -------- -------- ----                                     --------
    True     True     DirectoryInfo                            Alphaleonis.Win32.Filesystem.FileSystemInfo

    
    PS C:\> $dirInfo

    Exists            : True
    Name              : WINDOWS
    Parent            :
    Root              : C:\
    Attributes        : Directory
    CreationTime      : 22-8-2013 15:36:15
    CreationTimeUtc   : 22-8-2013 13:36:15
    Extension         :
    FullName          : C:\WINDOWS
    LastAccessTime    : 28-12-2014 00:54:51
    LastAccessTimeUtc : 27-12-2014 23:54:51
    LastWriteTime     : 28-12-2014 00:54:51
    LastWriteTimeUtc  : 27-12-2014 23:54:51
    EntryInfo         : None
    Transaction       :

<br />**Example: Enumerate files and directories**

     # Get all root folders from the Windows folder, starting with an 'a'
     PS C:\> [Alphaleonis.Win32.Filesystem.Directory]::EnumerateDirectories($Env:WinDir, 'a*')

     C:\Windows\addins
     C:\Windows\ADFS
     C:\Windows\AppCompat
     C:\Windows\apppatch
     C:\Windows\AppReadiness
     C:\Windows\assembly


     # Get all files and folders from a network share.
     PS C:\> $AlphaFSDir::EnumerateFileSystemEntries('\\server\share', '*', [System.IO.SearchOption]::AllDirectories)

     # For overall performance improvement, use the EnumerateXxx versions as much as possible
     # and avoid using Directory.GetFileSystemEntries/GetDirectories/GetFiles functions.
     # When you are working with many files and/or directories, EnumerateXxx can be more efficient.

<br />**Example: Copy a directory recursively**

     # Set copy options.
     PS C:\> $copyOptions = [Alphaleonis.Win32.Filesystem.CopyOptions]::FailIfExists

     # Set source and destination directories.
     PS C:\> $source = 'C:\sourceDir'
     PS C:\> $destination = 'C:\destinationDir'

     # Copy directory recursively.
     PS C:\> [Alphaleonis.Win32.Filesystem.Directory]::Copy($source, $destination, $copyOptions)


Copy directory recursively using a DirectoryInfo instance:

     PS C:\> $dirInfo.CopyTo($destination)
     PS C:\> $dirInfo.CopyTo($destination, $copyOptions)

Example Copy() Exception (missing source directory):

     Exception calling "Copy" with "3" argument(s): "(3) The system cannot find the path specified: [\\?\C:\sourceDir]"
     At line:1 char:2
     +  [Alphaleonis.Win32.Filesystem.Directory]::Copy($source, $destination, $copyOpt ...
     + ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
         + CategoryInfo          : NotSpecified: (:) [], MethodInvocationException
         + FullyQualifiedErrorId : DirectoryNotFoundException

<br />**Example: Copy a file**

     # Copy file.
     PS C:\> [Alphaleonis.Win32.Filesystem.File]::Copy('C:\Folder\oldFile.txt', 'D:\Folder\newFile.txt')

<br />**Example: Remove file with a trailing space in the file name**

     # Remove file, use path as is.
     # .NET does not allow for a file name to end with a space or a dot.
     # Use the [Alphaleonis.Win32.Filesystem.PathFormat]::FullPath parameter to bypass this.

     PS C:\> [Alphaleonis.Win32.Filesystem.File]::Delete('C:\Temp\file ', [Alphaleonis.Win32.Filesystem.PathFormat]::FullPath)

<br />**Example: Enumerate shares from local host**

     PS C:\> [Alphaleonis.Win32.Network.Host]::EnumerateShares($Env:COMPUTERNAME, $True)

     CurrentUses        : 0
     DirectoryInfo      : \\NL-DZ42KX1\ADMIN$
     NetFullPath        : \\NL-DZ42KX1\ADMIN$
     MaxUses            : 4294967295
     NetName            : ADMIN$
     Password           :
     Path               : C:\WINDOWS
     Permissions        : None
     Remark             : Remote Admin
     SecurityDescriptor : 0
     ServerName         : NL-DZ42KX1
     ShareType          : Special
     ResourceType       : None
     ShareLevel         : Info503

     ...

<br />**Example: Operating System information**

     PS C:\> [Alphaleonis.Win32.OperatingSystem]::IsServer
     False

     PS C:\> [Alphaleonis.Win32.OperatingSystem]::IsWow64Process
     False

     PS C:\> [Alphaleonis.Win32.OperatingSystem]::OSVersion
     Major  Minor  Build  Revision
     -----  -----  -----  --------
     6      3      9600   0

     PS C:\> [Alphaleonis.Win32.OperatingSystem]::ProcessorArchitecture
     X64

     PS C:\> [Alphaleonis.Win32.OperatingSystem]::ServicePackVersion
     Major  Minor  Build  Revision
     -----  -----  -----  --------
     0      0      -1     -1

     PS C:\> [Alphaleonis.Win32.OperatingSystem]::VersionName
     Windows81

     PS C:\> [Alphaleonis.Win32.OperatingSystem]::IsAtLeast([Alphaleonis.Win32.OperatingSystem+EnumOsName]::WindowsServer2003)
     True