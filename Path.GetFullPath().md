**Comparison AlphaFS vs `System.IO`**

    #001	Input Path: [.]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #002	Input Path: [.zip]
            System.IO : [C:\.zip]
            AlphaFS   : [C:\.zip]

    #003	Input Path: [C:\\test.txt]
            System.IO : [C:\test.txt]
            AlphaFS   : [C:\test.txt]

    #004	Input Path: [C:\/test.txt]
            System.IO : [C:\test.txt]
            AlphaFS   : [C:\test.txt]

    #005	Input Path: [\]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #006	Input Path: [\Program Files\Microsoft Office]
            System.IO : [C:\Program Files\Microsoft Office]
            AlphaFS   : [C:\Program Files\Microsoft Office]

    #007	Input Path: [\\?\GLOBALROOT\device\harddisk0\partition1\]
                Caught [System.IO] System.ArgumentException: [Paths that begin with \\?\GlobalRoot are internal to the kernel and should not be opened by managed applications.]
            System.IO : [null]
            AlphaFS   : [\\?\GLOBALROOT\device\harddisk0\partition1\]

    #008	Input Path: [\\?\Volume{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}\Program Files\notepad.exe]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\?\Volume{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}\Program Files\notepad.exe]

    #009	Input Path: [Program Files\Microsoft Office]
            System.IO : [C:\Program Files\Microsoft Office]
            AlphaFS   : [C:\Program Files\Microsoft Office]

    #010	Input Path: [C]
            System.IO : [C:\C]
            AlphaFS   : [C:\C]

    #011	Input Path: [C:]
            System.IO : [C:\Users\jjangli\Source\Repos]
            AlphaFS   : [C:\Users\jjangli\Source\Repos]

    #012	Input Path: [C:\]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #013	Input Path: [C:\a]
            System.IO : [C:\a]
            AlphaFS   : [C:\a]

    #014	Input Path: [C:\a\]
            System.IO : [C:\a\]
            AlphaFS   : [C:\a\]

    #015	Input Path: [C:\a\b]
            System.IO : [C:\a\b]
            AlphaFS   : [C:\a\b]

    #016	Input Path: [C:\a\b\]
            System.IO : [C:\a\b\]
            AlphaFS   : [C:\a\b\]

    #017	Input Path: [C:\a\b\c]
            System.IO : [C:\a\b\c]
            AlphaFS   : [C:\a\b\c]

    #018	Input Path: [C:\a\b\c\]
            System.IO : [C:\a\b\c\]
            AlphaFS   : [C:\a\b\c\]

    #019	Input Path: [C:\a\b\c\f]
            System.IO : [C:\a\b\c\f]
            AlphaFS   : [C:\a\b\c\f]

    #020	Input Path: [C:\a\b\c\f.]
            System.IO : [C:\a\b\c\f]
            AlphaFS   : [C:\a\b\c\f]

    #021	Input Path: [C:\a\b\c\f.t]
            System.IO : [C:\a\b\c\f.t]
            AlphaFS   : [C:\a\b\c\f.t]

    #022	Input Path: [C:\a\b\c\f.tx]
            System.IO : [C:\a\b\c\f.tx]
            AlphaFS   : [C:\a\b\c\f.tx]

    #023	Input Path: [C:\a\b\c\f.txt]
            System.IO : [C:\a\b\c\f.txt]
            AlphaFS   : [C:\a\b\c\f.txt]

    #024	Input Path: [\\?\Program Files\Microsoft Office]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [Program Files\Microsoft Office]

    #025	Input Path: [\\?\C]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C]

    #026	Input Path: [\\?\C:]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:]

    #027	Input Path: [\\?\C:\]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\]

    #028	Input Path: [\\?\C:\a]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a]

    #029	Input Path: [\\?\C:\a\]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\]

    #030	Input Path: [\\?\C:\a\b]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b]

    #031	Input Path: [\\?\C:\a\b\]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\]

    #032	Input Path: [\\?\C:\a\b\c]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\c]

    #033	Input Path: [\\?\C:\a\b\c\]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\c\]

    #034	Input Path: [\\?\C:\a\b\c\f]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\c\f]

    #035	Input Path: [\\?\C:\a\b\c\f.]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\c\f]

    #036	Input Path: [\\?\C:\a\b\c\f.t]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\c\f.t]

    #037	Input Path: [\\?\C:\a\b\c\f.tx]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\c\f.tx]

    #038	Input Path: [\\?\C:\a\b\c\f.txt]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [C:\a\b\c\f.txt]

    #039	Input Path: [\\SERVER001\Share]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #040	Input Path: [\\SERVER001\Share\]
            System.IO : [\\SERVER001\Share\]
            AlphaFS   : [\\SERVER001\Share\]

    #041	Input Path: [\\SERVER001\Share\d]
            System.IO : [\\SERVER001\Share\d]
            AlphaFS   : [\\SERVER001\Share\d]

    #042	Input Path: [\\SERVER001\Share\d1]
            System.IO : [\\SERVER001\Share\d1]
            AlphaFS   : [\\SERVER001\Share\d1]

    #043	Input Path: [\\SERVER001\Share\d1\]
            System.IO : [\\SERVER001\Share\d1\]
            AlphaFS   : [\\SERVER001\Share\d1\]

    #044	Input Path: [\\SERVER001\Share\d1\d]
            System.IO : [\\SERVER001\Share\d1\d]
            AlphaFS   : [\\SERVER001\Share\d1\d]

    #045	Input Path: [\\SERVER001\Share\d1\d2]
            System.IO : [\\SERVER001\Share\d1\d2]
            AlphaFS   : [\\SERVER001\Share\d1\d2]

    #046	Input Path: [\\SERVER001\Share\d1\d2\]
            System.IO : [\\SERVER001\Share\d1\d2\]
            AlphaFS   : [\\SERVER001\Share\d1\d2\]

    #047	Input Path: [\\SERVER001\Share\d1\d2\f]
            System.IO : [\\SERVER001\Share\d1\d2\f]
            AlphaFS   : [\\SERVER001\Share\d1\d2\f]

    #048	Input Path: [\\SERVER001\Share\d1\d2\fi]
            System.IO : [\\SERVER001\Share\d1\d2\fi]
            AlphaFS   : [\\SERVER001\Share\d1\d2\fi]

    #049	Input Path: [\\SERVER001\Share\d1\d2\fil]
            System.IO : [\\SERVER001\Share\d1\d2\fil]
            AlphaFS   : [\\SERVER001\Share\d1\d2\fil]

    #050	Input Path: [\\SERVER001\Share\d1\d2\file]
            System.IO : [\\SERVER001\Share\d1\d2\file]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file]

    #051	Input Path: [\\SERVER001\Share\d1\d2\file.]
            System.IO : [\\SERVER001\Share\d1\d2\file]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file]

    #052	Input Path: [\\SERVER001\Share\d1\d2\file.e]
            System.IO : [\\SERVER001\Share\d1\d2\file.e]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file.e]

    #053	Input Path: [\\SERVER001\Share\d1\d2\file.ex]
            System.IO : [\\SERVER001\Share\d1\d2\file.ex]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file.ex]

    #054	Input Path: [\\SERVER001\Share\d1\d2\file.ext]
            System.IO : [\\SERVER001\Share\d1\d2\file.ext]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file.ext]

    #055	Input Path: [\\?\UNC\SERVER001\Share]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share]

    #056	Input Path: [\\?\UNC\SERVER001\Share\]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\]

    #057	Input Path: [\\?\UNC\SERVER001\Share\d]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d]

    #058	Input Path: [\\?\UNC\SERVER001\Share\d1]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1]

    #059	Input Path: [\\?\UNC\SERVER001\Share\d1\]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\]

    #060	Input Path: [\\?\UNC\SERVER001\Share\d1\d]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d]

    #061	Input Path: [\\?\UNC\SERVER001\Share\d1\d2]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2]

    #062	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\]

    #063	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\f]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\f]

    #064	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\fi]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\fi]

    #065	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\fil]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\fil]

    #066	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file]

    #067	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file]

    #068	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.e]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file.e]

    #069	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.ex]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file.ex]

    #070	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.ext]
            Caught [System.IO] System.ArgumentException: [Illegal characters in path.]
            System.IO : [null]
            AlphaFS   : [\\SERVER001\Share\d1\d2\file.ext]

            *Duration: [14] ms. (00:00:00.0143359)