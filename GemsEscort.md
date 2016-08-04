GemsEscort
===============

Project Application Core code




* Class name: GemsEscort
* Namespace: 
* Parent class: MUtil_Application_Escort



Constants
----------


### RECEPTION_OK

    const RECEPTION_OK = 'OK'





Properties
----------


### $_instanceOfSelf

    private self $_instanceOfSelf

Static instance



* Visibility: **private**
* This property is **static**.


### $_copyDestinations

    private array $_copyDestinations

Targets for _updateVariable



* Visibility: **private**


### $_loaderDirs

    private array $_loaderDirs

The prefix / directory paths where the Gems Loaders should look



* Visibility: **private**


### $_projectLoader

    private \MUtil_Loader_PluginLoader $_projectLoader

The project loader



* Visibility: **private**


### $_startFirebird

    private boolean $_startFirebird

Is firebird logging on (set by constructor from application.ini)



* Visibility: **private**


### $useBootstrap

    public boolean $useBootstrap = false

Set to true for bootstrap projects. Needs html5 set to true as well



* Visibility: **public**


### $useHtml5

    public boolean $useHtml5 = false

Set to true for html 5 projects



* Visibility: **public**


Methods
-------


### __construct

    void GemsEscort::__construct(\Zend_Application|\Zend_Application_Bootstrap_Bootstrapper $application)

Constructor



* Visibility: **public**


#### Arguments
* $application **Zend_Application|Zend_Application_Bootstrap_Bootstrapper**



### _

    string GemsEscort::_(string $text, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string
returns the translation

* Visibility: **public**


#### Arguments
* $text **string** - &lt;p&gt;Translation string&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(optional) Locale/Language to use, identical with locale
identifier, @see \Zend_Locale for more information&lt;/p&gt;



### _copyVariables

    void GemsEscort::_copyVariables(Object $object)

Function to maintain uniformity of access to variables from the bootstrap object.

Copies all variables to the target object.

* Visibility: **protected**


#### Arguments
* $object **Object** - &lt;p&gt;An object who gets all variables from this object.&lt;/p&gt;



### _initProject

    \Gems_Project_ProjectSettings GemsEscort::_initProject()

Initialize the GEMS project component.

The project component contains information about this project that are not Zend specific.
For example:
-- the super administrator,
-- the project name, version and description,
-- locales used,
-- css and image directories used.

This is the place for you to store any project specific data that should not be in the code.
I.e. if you make a controllor that needs a setting to work, then put the setting in this
settings file.

Use $this->project to access afterwards

* Visibility: **protected**




### _initLogger

    \Gems_Log GemsEscort::_initLogger()

Initialize the logger



* Visibility: **protected**




### _initCache

    \Zend_Cache_Core GemsEscort::_initCache()

Create a default file cache for the Translate and DB adapters to speed up execution



* Visibility: **protected**




### _initDb

    \Zend_Db GemsEscort::_initDb()

Initialize the database.

Use $this->db to access afterwards

* Visibility: **protected**




### _initLoader

    \Gems_Loader GemsEscort::_initLoader()

Initialize the Project or Gems loader.

Use $this->loader to access afterwards

* Visibility: **protected**




### _initAccesslog

    \Gems_AccessLog GemsEscort::_initAccesslog()

Initialize the access log.

Use $this->accesslog to access afterwards

* Visibility: **protected**




### _initAcl

    \MUtil_Acl GemsEscort::_initAcl()

Initialize the database.

Use $this->acl to access afterwards

* Visibility: **protected**




### _initActionHelpers

    mixed GemsEscort::_initActionHelpers()

Does nothing but add's the Gems Actionhelper path



* Visibility: **protected**




### _initBasepath

    \Gems_Loader GemsEscort::_initBasepath()

Initialize the basepath string holde object.

Use $this->basepath to access afterwards

* Visibility: **protected**




### _initSession

    \Zend_Session_Namespace GemsEscort::_initSession()

Initialize the Gems session.

The session contains information on the registered user from @see $this->loadLoginInfo($username)
This includes:
-- user_id
-- user_login
-- user_name
-- user_role
-- user_locale
-- user_organization_id

Use $this->session to access afterwards

* Visibility: **protected**




### _initLocale

    \Zend_Locale GemsEscort::_initLocale()

Initialize the locale.

We use this function instead of the standard application.ini setting to
simplify overruling the settings.

Also Firefox tends to overrule the locale settings.

You can overrule this function to specify your own project translation method / file.

Use $this->locale to access afterwards

* Visibility: **protected**




### _initMailTransport

    mixed GemsEscort::_initMailTransport()

Set the default mailtransport to our own sendmail version

This is needed to make sure a correct sender is set when using sendmail.
Feel free to set a different default transport method in your project
when needed.

* Visibility: **public**




### _initOpenRosa

    mixed GemsEscort::_initOpenRosa()

Initialize the OpenRosa survey source



* Visibility: **protected**




### _initTranslate

    \Zend_Translate GemsEscort::_initTranslate()

Initialize the translate component.

Scans the application and project dirs for available translations

Use $this->translate to access afterwards
Also sets $this->translateAdapter to access afterwards

* Visibility: **protected**




### _initUtil

    \Gems_Util GemsEscort::_initUtil()

Initialize the util component.

You can overrule this function to specify your own project translation method / file.

Use $this->util to access afterwards

* Visibility: **protected**




### _initView

    \Zend_View GemsEscort::_initView()

Initialize the view component and sets some project specific values.

Actions taken here can take advantage that the full framework has
been activated by now, including session data, etc.

Use $this->view to access afterwards

* Visibility: **protected**




### _initCurrentUser

    \Gems_User_User GemsEscort::_initCurrentUser()

Initialize the currentUser component.

You can overrule this function to specify your own project translation method / file.

Use $this->currentUser to access afterwards

* Visibility: **protected**




### _initSource

    \Gems_Loader GemsEscort::_initSource()

Initialize the loader as source component.

You can overrule this function to specify your own project translation method / file.

Use $this->source to access afterwards

* Visibility: **protected**




### _initZFDebug

    void GemsEscort::_initZFDebug()

Add ZFDebug info to the page output.



* Visibility: **protected**




### _layoutContact

    mixed GemsEscort::_layoutContact(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutCrumbs

    mixed GemsEscort::_layoutCrumbs(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutCss

    mixed GemsEscort::_layoutCss()

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**




### _layoutFavicon

    mixed GemsEscort::_layoutFavicon()

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**




### _layoutJQuery

    mixed GemsEscort::_layoutJQuery()

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**




### _layoutLocaleSet

    mixed GemsEscort::_layoutLocaleSet(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutLogin

    mixed GemsEscort::_layoutLogin(array $args)

Display either a link to the login screen or displays the name of the current user
and a logoff link.

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.

* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutMenuActiveBranch

    mixed GemsEscort::_layoutMenuActiveBranch()

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**




### _layoutMenuHtml

    mixed GemsEscort::_layoutMenuHtml()

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**




### _layoutMenuTopLevel

    mixed GemsEscort::_layoutMenuTopLevel()

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**




### _layoutMessages

    mixed GemsEscort::_layoutMessages(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutNavigation

    mixed GemsEscort::_layoutNavigation()

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**




### _layoutOrganizationSwitcher

    mixed GemsEscort::_layoutOrganizationSwitcher(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutProjectName

    mixed GemsEscort::_layoutProjectName(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutTime

    mixed GemsEscort::_layoutTime(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutTitle

    mixed GemsEscort::_layoutTitle(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutUser

    mixed GemsEscort::_layoutUser(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _layoutVersion

    mixed GemsEscort::_layoutVersion(array $args)

Function called if specified in the Project.ini layoutPrepare section before
the layout is drawn, but after the rest of the program has run it's course.



* Visibility: **protected**


#### Arguments
* $args **array**



### _updateVariable

    void GemsEscort::_updateVariable(String|Array $name)

Function to maintain uniformity of access to variables from the bootstrap object.

Updates selected variable(s) to the objects targeted in _copyVariables.

Do this when an object is created or when a non-object variable has changed.
You do not need to call this method for changes to objects .

* Visibility: **protected**


#### Arguments
* $name **String|Array** - &lt;p&gt;A property name or array of property names to copy from this
object to the previous copy targets.&lt;/p&gt;



### beforeRun

    void GemsEscort::beforeRun()

Hook 2: Called in $this->run().

This->init() has ran and the constructor has finisched so all _init{name} and application.ini
resources have been loaded. The code between the constructor and the call to $this->run() has
been executed in $this->run() has hooked $this as both a \Zend_Controller_Plugin and a
\Zend_Controller_Action_Helper.

Not initialized are the $request, $response and $controller objects.

Previous hook: init()
Actions since: $this->_inti{Name}; resources from configuration initialized
Actions after: $this->request object created
Next hook: requestChanged()

* Visibility: **public**




### controllerBeforeAction

    void GemsEscort::controllerBeforeAction(\Zend_Controller_Action $actionController)

Hook 10: Called before the $controller->preDispatch() and $controller->{name}Action
methods have been called.

Here you can change or check all values set in $controller->init(). All output echoed
here is captured for the output.

Previous hook: controllerInit()
Actions since: $controller->init(); ob_start(); $controller->dispatch()
Actions after: $controller->preDispatch(); $controller->{name}Action(); $controller->postDispatch()
Next hook: controllerAfterAction()

* Visibility: **public**


#### Arguments
* $actionController **Zend_Controller_Action**



### controllerInit

    void GemsEscort::controllerInit(\Zend_Controller_Action $actionController)

Hook 9: During action controller initialization.

This hook is called in the constructor of the controller. Nothing is done and
$controller->init has not been called, so this is a good moment to change settings
that should influence $controller->init().

Previous hook: preDispatch()
Actions since: $dispatcher->dispatch(); $controller->__construct()
Actions after: $controller->init(); ob_start(); $controller->dispatch()
Next hook: controllerBeforeAction()

* Visibility: **public**


#### Arguments
* $actionController **Zend_Controller_Action**



### createProjectClass

    object GemsEscort::createProjectClass(string $className, mixed $paramOne, mixed $paramTwo)

Creates an object of the specified className seareching the loader dirs path



* Visibility: **protected**


#### Arguments
* $className **string**
* $paramOne **mixed** - &lt;p&gt;Optional&lt;/p&gt;
* $paramTwo **mixed** - &lt;p&gt;Optional&lt;/p&gt;



### dispatchLoopStartup

    void GemsEscort::dispatchLoopStartup(\Zend_Controller_Request_Abstract $request)

Hook 7: Called before \Zend_Controller_Front enters its dispatch loop.

This events enables you to adjust the request after the routing has been done.

This is the final hook before the dispatchLoop starts. All the hooks in the dispatchLoop
can be executed more then once.

Not yet initialized is the $controller object - as the $controller can change during
the dispatchLoop.

Previous hook: routeShutdown()
Actions since: nothing, but the route consisting of controller, action and module should now be fixed
Actions after: dispatch loop started
Next hook: preDispatch()

* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### findExtension

    mixed GemsEscort::findExtension($fullFileName, array $extensions)





* Visibility: **private**


#### Arguments
* $fullFileName **mixed**
* $extensions **array**



### getCurrentOrganization

    integer GemsEscort::getCurrentOrganization()





* Visibility: **public**




### getCurrentUserId

    integer GemsEscort::getCurrentUserId()





* Visibility: **public**




### getDatabasePaths

    array GemsEscort::getDatabasePaths()

Return the directories where the Database Administrator Model (DbaModel)
should look for sql creation files.



* Visibility: **public**




### getInstance

    \GemsEscort GemsEscort::getInstance()

Retrieve the GemsEscort object



* Visibility: **public**
* This method is **static**.




### getLoader

    \Gems_Loader GemsEscort::getLoader()

Type access to $this->loader



* Visibility: **public**




### getLoaderDirs

    array GemsEscort::getLoaderDirs()

The prefix / directory paths where the Gems Loaders should look



* Visibility: **public**




### getMessenger

    \Zend_Controller_Action_Helper_FlashMessenger GemsEscort::getMessenger()

Retrieves / sets the messenger



* Visibility: **public**




### getUtil

    \Gems_Util GemsEscort::getUtil()

Type access to $this->util



* Visibility: **public**




### hasPrivilege

    boolean GemsEscort::hasPrivilege(string $privilege, string $role)

Returns true if the given role or role of the current user has the given privilege



* Visibility: **public**


#### Arguments
* $privilege **string**
* $role **string**



### includeFile

    mixed GemsEscort::includeFile(string $fileName)

Searches and loads ini, xml, php or inc file

When no extension is specified the system looks for a file with the right extension,
in the order: .ini, .php, .xml, .inc.

.php and .inc files run within the context of this object and thus can access all
$this-> variables and functions.

* Visibility: **protected**


#### Arguments
* $fileName **string** - &lt;p&gt;A filename in the include path&lt;/p&gt;



### passwordHash

    string GemsEscort::passwordHash(string $value, $isNew, string $name, array $context)

Return a hashed version of the input value.



* Visibility: **public**


#### Arguments
* $value **string** - &lt;p&gt;The value to hash.&lt;/p&gt;
* $isNew **mixed**
* $name **string** - &lt;p&gt;Optional name, is here for ModelAbstract setOnSave compatibility&lt;/p&gt;
* $context **array** - &lt;p&gt;Optional, the other values being saved&lt;/p&gt;



### getRandomPassword

    string GemsEscort::getRandomPassword()

Generate random password



* Visibility: **public**




### getStaticSession

    \Zend_Session_Namespace GemsEscort::getStaticSession()

Returns a static session, that will not be affected by loading or unloading a user



* Visibility: **public**




### postDispatch

    void GemsEscort::postDispatch(\Zend_Controller_Request_Abstract $request)

Hook 12: Called after an action is dispatched by \Zend_Controller_Dispatcher.

This callback allows for proxy or filter behavior. By altering the
request and resetting its dispatched flag (via {@link
\Zend_Controller_Request_Abstract::setDispatched() setDispatched(false)}),
a new action may be specified for dispatching.

\Zend_Layout_Controller_Plugin_Layout uses this event to change the output
of the $response with the rendering of the layout. As the Layout plugin
has a priority of 99, this Escort event will take place before the layout
is rendered, unless $this->run() was called with a stackIndex lower than zero.

Previous hook: controllerAfterAction()
Actions since: ob_get_clean(); $response->appendBody()
Actions after: while (! Request->isDispatched()) or back to Hook 8 preDispatch()
Next hook: dispatchLoopShutdown()

* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### plural

    string GemsEscort::plural(string $singular, string $plural, integer $number, string|\Zend_Locale $locale)

Copy from \Zend_Translate_Adapter

Translates the given string using plural notations
Returns the translated string

* Visibility: **public**


#### Arguments
* $singular **string** - &lt;p&gt;Singular translation string&lt;/p&gt;
* $plural **string** - &lt;p&gt;Plural translation string&lt;/p&gt;
* $number **integer** - &lt;p&gt;Number for detecting the correct plural&lt;/p&gt;
* $locale **string|Zend_Locale** - &lt;p&gt;(Optional) Locale/Language to use, identical with
locale identifier, @see \Zend_Locale for more information&lt;/p&gt;



### preDispatch

    void GemsEscort::preDispatch(\Zend_Controller_Request_Abstract $request)

Hook 8: Start of dispatchLoop. Called before an action is dispatched
by \Zend_Controller_Dispatcher.

This callback allows for proxy or filter behavior. By altering the request
and resetting its dispatched flag (via \Zend_Controller_Request_Abstract::setDispatched()), the current action may be skipped.

Not yet initialized is the $controller object - as the $controller can change during
the dispatchLoop.

Previous hook: dispatchLoopStartup() or new loop
Actions since: dispatch loop started
Actions after: $dispatcher->dispatch(); $controller->__construct()
Next hook: controllerInit()

* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### prepareController

    mixed GemsEscort::prepareController()

Hook function called during controllerInit

return @void

* Visibility: **public**




### requestChanged

    void GemsEscort::requestChanged(\Zend_Controller_Request_Abstract $request)

Hook 3: Called in $this->setRequest.

All resources have been loaded and the $request object is created.
Theoretically this event can be triggered multiple times, but this does
not happen in a standard Zend application.

Not initialized are the $response and $controller objects.

Previous hook: beforeRun()
Actions since: $this->request object created
Actions after: $this->response object created
Next hook: responseChanged()

* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### responseChanged

    void GemsEscort::responseChanged(\Zend_Controller_Response_Abstract $response)

Hook 4: Called in $this->setResponse.

All resources have been loaded and the $request and $response object have been created.
Theoretically this event can be triggered multiple times, but this does
not happen in a standard Zend application.

Not initialized is the $controller object and the routing has not yet been executed.

Previous hook: requestChanged()
Initialized since: the $this->response object
Next hook: routeStartup()

* Visibility: **public**


#### Arguments
* $response **Zend_Controller_Response_Abstract**



### routeShutdown

    void GemsEscort::routeShutdown(\Zend_Controller_Request_Abstract $request)

Hook 6: Called after \Zend_Controller_Router has determined the route set by the request.

This events enables you to adjust the route after the routing has run it's course.

Not initialized is the $controller object.

Previous hook: routeStartup()
Actions since: $router->route()
Actions after: nothing, but the route consisting of controller, action and module should now be fixed
Next hook: dispatchLoopStartup()

Also sets $this->currentOrganization and $this->menu to access afterwards

* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### setControllerDirectory

    mixed GemsEscort::setControllerDirectory(\Zend_Controller_Request_Abstract $request)





* Visibility: **public**


#### Arguments
* $request **Zend_Controller_Request_Abstract**



### setError

    mixed GemsEscort::setError(string $message, integer $code, string $info, boolean $isSecurity)

Create an exception for the error, depending on processing position we either
set the response exception or throw the exception if the response is



* Visibility: **public**


#### Arguments
* $message **string**
* $code **integer**
* $info **string**
* $isSecurity **boolean**



### setException

    mixed GemsEscort::setException(\exception $e)

Handle the exception depending on processing position we either
set the response exception or throw the exception if the response is



* Visibility: **public**


#### Arguments
* $e **exception**



### addMessage

    \MUtil_Controller_Action GemsEscort::addMessage(mixed $message_args)

Adds one or more messages to the session based message store.



* Visibility: **public**


#### Arguments
* $message_args **mixed** - &lt;p&gt;Can be an array or multiple argemuents. Each sub element is a single message string&lt;/p&gt;


