Gems_Task_CleanCache
===============

Cleans the cache during a batch job

Normally when performing certain upgrades you need to clean the cache. When you use
this task you can schedule this too. Normally using ->setTask('CleanCache', 'clean')
will be sufficient as we only need to run the cache cleaning once. for immidiate cache
cleaning, for example when the next task depends on it, perform the actions below
in your own task.


* Class name: Gems_Task_CleanCache
* Namespace: 
* Parent class: MUtil_Task_TaskAbstract





Properties
----------


### $cache

    protected \Zend_Cache_Core $cache





* Visibility: **protected**


Methods
-------


### execute

    mixed Gems_Task_CleanCache::execute($text)

Should handle execution of the task, taking as much (optional) parameters as needed

The parameters should be optional and failing to provide them should be handled by
the task

* Visibility: **public**


#### Arguments
* $text **mixed**


