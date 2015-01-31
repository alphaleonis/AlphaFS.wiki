**Comparison AlphaFS vs `System.IO`**

    #001	Input Path: [.]
            System.IO : []
            AlphaFS   : []

    #002	Input Path: [.zip]
            System.IO : []
            AlphaFS   : []

    #003	Input Path: [C:\\test.txt]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #004	Input Path: [C:\/test.txt]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #005	Input Path: [\]
            System.IO : [\]
            AlphaFS   : [\]

    #006	Input Path: [\Program Files\Microsoft Office]
            System.IO : [\]
            AlphaFS   : [\]

    #007	Input Path: [\\?\GLOBALROOT\device\harddisk0\partition1\]
            Caught [System.IO] System.ArgumentException: [Paths that begin with \\?\GlobalRoot are internal to the kernel and should not be opened by managed applications.]
            System.IO : [null]
            AlphaFS   : [\\?\GLOBALROOT]

    #008	Input Path: [\\?\Volume{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}\Program Files\notepad.exe]
            System.IO : [\\?\Volume{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}]
            AlphaFS   : [\\?\Volume{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}]

    #009	Input Path: [Program Files\Microsoft Office]
            System.IO : []
            AlphaFS   : []

    #010	Input Path: [C]
            System.IO : []
            AlphaFS   : []

    #011	Input Path: [C:]
            System.IO : [C:]
            AlphaFS   : [C:]

    #012	Input Path: [C:\]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #013	Input Path: [C:\a]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #014	Input Path: [C:\a\]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #015	Input Path: [C:\a\b]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #016	Input Path: [C:\a\b\]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #017	Input Path: [C:\a\b\c]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #018	Input Path: [C:\a\b\c\]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #019	Input Path: [C:\a\b\c\f]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #020	Input Path: [C:\a\b\c\f.]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #021	Input Path: [C:\a\b\c\f.t]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #022	Input Path: [C:\a\b\c\f.tx]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #023	Input Path: [C:\a\b\c\f.txt]
            System.IO : [C:\]
            AlphaFS   : [C:\]

    #024	Input Path: [\\?\Program Files\Microsoft Office]
            System.IO : [\\?\Program Files]
            AlphaFS   : [\\?\Program Files]

    #025	Input Path: [\\?\C]
            System.IO : [\\?\C]
            AlphaFS   : [\\?\C]

    #026	Input Path: [\\?\C:]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #027	Input Path: [\\?\C:\]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #028	Input Path: [\\?\C:\a]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #029	Input Path: [\\?\C:\a\]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #030	Input Path: [\\?\C:\a\b]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #031	Input Path: [\\?\C:\a\b\]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #032	Input Path: [\\?\C:\a\b\c]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #033	Input Path: [\\?\C:\a\b\c\]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #034	Input Path: [\\?\C:\a\b\c\f]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #035	Input Path: [\\?\C:\a\b\c\f.]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #036	Input Path: [\\?\C:\a\b\c\f.t]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #037	Input Path: [\\?\C:\a\b\c\f.tx]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #038	Input Path: [\\?\C:\a\b\c\f.txt]
            System.IO : [\\?\C:]
            AlphaFS   : [\\?\C:]

    #039	Input Path: [\\SERVER001\Share]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #040	Input Path: [\\SERVER001\Share\]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #041	Input Path: [\\SERVER001\Share\d]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #042	Input Path: [\\SERVER001\Share\d1]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #043	Input Path: [\\SERVER001\Share\d1\]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #044	Input Path: [\\SERVER001\Share\d1\d]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #045	Input Path: [\\SERVER001\Share\d1\d2]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #046	Input Path: [\\SERVER001\Share\d1\d2\]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #047	Input Path: [\\SERVER001\Share\d1\d2\f]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #048	Input Path: [\\SERVER001\Share\d1\d2\fi]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #049	Input Path: [\\SERVER001\Share\d1\d2\fil]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #050	Input Path: [\\SERVER001\Share\d1\d2\file]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #051	Input Path: [\\SERVER001\Share\d1\d2\file.]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #052	Input Path: [\\SERVER001\Share\d1\d2\file.e]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #053	Input Path: [\\SERVER001\Share\d1\d2\file.ex]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #054	Input Path: [\\SERVER001\Share\d1\d2\file.ext]
            System.IO : [\\SERVER001\Share]
            AlphaFS   : [\\SERVER001\Share]

    #055	Input Path: [\\?\UNC\SERVER001\Share]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #056	Input Path: [\\?\UNC\SERVER001\Share\]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #057	Input Path: [\\?\UNC\SERVER001\Share\d]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #058	Input Path: [\\?\UNC\SERVER001\Share\d1]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #059	Input Path: [\\?\UNC\SERVER001\Share\d1\]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #060	Input Path: [\\?\UNC\SERVER001\Share\d1\d]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #061	Input Path: [\\?\UNC\SERVER001\Share\d1\d2]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #062	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #063	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\f]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #064	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\fi]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #065	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\fil]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #066	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #067	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #068	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.e]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #069	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.ex]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

    #070	Input Path: [\\?\UNC\SERVER001\Share\d1\d2\file.ext]
            System.IO : [\\?\UNC]
            AlphaFS   : [\\?\UNC\SERVER001\Share]

            *Duration: [1] ms. (00:00:00.0017152)
