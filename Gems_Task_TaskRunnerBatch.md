Gems_Task_TaskRunnerBatch
===============

Handles running tasks independent on the kind of task

Continues on the \MUtil_Batch_BatchAbstract, exposing some methods to allow the task
to interact with the batch queue.

Tasks added to the queue should be loadable via \Gems_Loader and implement the \MUtil_Task_TaskInterface


* Class name: Gems_Task_TaskRunnerBatch
* Namespace: 
* Parent class: MUtil_Task_TaskBatch





Properties
----------


### $extraPushPaddingKb

    public integer $extraPushPaddingKb = 5

The number of bytes to pad during push communication in Kilobytes.

This is needed as many servers need extra output passing to avoid buffering.

Also this allows you to keep the server buffer high while using this JsPush.

* Visibility: **public**


### $initialPushPaddingKb

    public integer $initialPushPaddingKb = 10

The number of bytes to pad for the first push communication in Kilobytes. If zero
$extraPushPaddingKb is used.

This is needed as many servers need extra output passing to avoid buffering.

Also this allows you to keep the server buffer high while using this JsPush.

* Visibility: **public**


### $taskLoaderDirs

    protected array $taskLoaderDirs = array('Gems_Task' => 'Gems/Task', 'MUtil_Task' => 'MUtil/Task')





* Visibility: **protected**



