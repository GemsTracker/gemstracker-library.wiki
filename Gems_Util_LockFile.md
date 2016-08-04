Gems_Util_LockFile
===============

A simple file based locking mechanism.




* Class name: Gems_Util_LockFile
* Namespace: 





Properties
----------


### $lockFileName

    protected string $lockFileName





* Visibility: **protected**


Methods
-------


### __construct

    mixed Gems_Util_LockFile::__construct(string $lockFileName)





* Visibility: **public**


#### Arguments
* $lockFileName **string** - &lt;p&gt;The name of the lockfile&lt;/p&gt;



### getLockTime

    \MUtil_Date Gems_Util_LockFile::getLockTime()

Last time the lock was set.



* Visibility: **public**




### isLocked

    boolean Gems_Util_LockFile::isLocked()

Returns true if this lock exists.



* Visibility: **public**




### lock

    \Gems_Util_LockFile Gems_Util_LockFile::lock()

Lock this file and updates lock time.



* Visibility: **public**




### reverse

    \Gems_Util_LockFile Gems_Util_LockFile::reverse()

Switches from lock to unlocked state.



* Visibility: **public**




### unlock

    \Gems_Util_LockFile Gems_Util_LockFile::unlock()

Unlocks this lock file  by deleting it



* Visibility: **public**



