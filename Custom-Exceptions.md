AlphaFS implements a few custom Exceptions:

**Inherited from `System.IO.IOException`**

    AlreadyExistsException
    DeviceNotReadyException
    DirectoryNotEmptyException
    NotAReparsePointException
    UnrecognizedReparsePointException


**Inherited from `System.IO.UnauthorizedAccessException`**

    DirectoryReadOnlyException
    FileReadOnlyException


**Inherited from `System.IO.SystemException`**

    InvalidTransactionException
    TransactionalConflictException
    TransactionAlreadyAbortedException
    TransactionAlreadyCommittedException
    UnsupportedRemoteTransactionException