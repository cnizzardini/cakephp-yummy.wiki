Welcome to the YummyAcl documentation. This is a rudimentary ACL system. It was designed to be easy to understand and easy to implement. YummyAcl works in conjunction with the CakePHP3 AuthComponent and FlashComponent and will not work without these. ACLs can be configured at the controller level in your beforeFilter method or with a config file. This is a group (e.g. admin, manager, user) based ACL system that requires no database.

## Configuration

Load YummyAcl in your applications AppController.

> File: src/Controller/AppController.php

Example:

	$this->loadComponent('Yummy.YummyAcl',[
	    'group' => $this->Auth->user('group'),
	]);

YummyAcl requires a group. This is the value of the current users group (e.g. admin group). Typically this is stored in the Auth Component, but you could read it in from the session or some other means.

### Config Options

* **group (string|integer)**: the logged in users group (required)
* **redirect (string)**: where to redirect to if user is forbidden (defaults: Auth.unauthorizedRedirect)
* **config (boolean)**: whether to use a config file to define ACLs (defaults: false)

## Defining ACLs in your controller

Use the YummyAcl->actions method to define ACLs on your controllers actions.

Example:

	public function beforeFilter(\Cake\Event\Event $event) {

		parent::beforeFilter($event);

		$this->YummyAcl->allow(['Root']);

		$this->YummyAcl->actions([
		    'index' => ['Admin',Manager'],
		    'edit' => ['Admin','Manager'],
		    'add' => ['Admin'],
		    'login' => '*',
		    'logout' => '*',
		]);

	}

Root has access to all. Admin and Manager can access view and edit, while only Admin (and Root) can add a new user. We use the wildcard (\*\) to indicate all users can login and logout.

You can set controller wide access levels through the YummyAcl->allow method.

	$this->YummyAcl->allow('*'); // allow all
	$this->YummyAcl->allow(['Admin']); // allow all Admin

The above configuration avoids the need to specify action level ACLs as they are done at the controller level.

## Defining ACLs in a config file

If you would rather specify ACLs in a cake config file you can do so by creating a config/yummy_acl.php file. Be sure YummyACL is set to config => true when you load the component.

> File: config/yummy_acl.php

Example:


	return [
		'YummyAcl' =>[
			'Dashboard' => [
				'allow' => '*',
			],
			'User' => [
				'allow' => ['Root'],
				'actions' => [
					'index' => ['Admin','Manager'],
					'edit' => ['Admin','Manager'],
					'add' => ['Admin'],
					'login' => '*',
					'logout' => '*',
				]
			]
		]
	];

## Exceptions

**Cake\Network\Exception\InternalErrorException** 

Generally you'll receive these if you have not correctly configured something. It should display a message indicating the necessary course of action to take.

**Cake\Network\Exception\ForbiddenException** 

This will only be thrown if no redirect path is configured in Auth or YummyAcl.