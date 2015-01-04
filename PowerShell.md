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

    And then use the "short" form:
    $AlphaFSDir::EnumerateDirectories('C:\')