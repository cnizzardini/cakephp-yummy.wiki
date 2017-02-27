Welcome to the YummyAcl documentation. This is a rudimentary ACL system. It was designed to be easy to understand and easy to implement. YummyAcl works in conjunction with the CakePHP3 AuthComponent and FlashComponent and will not work without these. ACLs can be configured at the controller level in your beforeFilter method or with a config file. This is a group (e.g. admin, manager, user) based ACL system that requires no database.

## Configuration

Load YummyAcl in your applications AppController.

> File: src/Controller/AppController.php

	$this->loadComponent('Yummy.YummyAcl',[
	    'group' => $this->Auth->user('group'),
	]);

YummyAcl requires a group. This is the value of the current users group (e.g. admin group). Typically this is stored in the Auth Component, but you could read it in from the session or some other means.

### Config Options

* **group (string|integer)**: the logged in users group (required)
* **redirect (string)**: where to redirect to if user is forbidden (defaults: Auth.unauthorizedRedirect)
* **config (boolean)**: whether to use a config file to define ACLs (defaults: false)

## Defining ACLs in your controller

In this example our application has 2 groups: admin and manager. We'll configure ACLs for these groups within a UserController.

	public function beforeFilter(\Cake\Event\Event $event) {

		parent::beforeFilter($event);

		$this->YummyAcl->actions([
		    'index' => ['Admin',Manager'],
		    'edit' => ['Admin','Manager'],
		    'add' => ['Admin'],
		    'login' => '*',
		    'logout' => '*',
		]);

	}

The Admin and Manager group can access view and edit, and only the Admin group can add a new user. We use the wildcard (\*\) to indicate all users can login and logout.

You can set controller wide access levels through the YummyAcl->allow method.

	$this->YummyAcl->allow('*'); // allow all
	$this->YummyAcl->allow(['Admin']); // allow all Admin

The above configuration avoids the need to specify action level ACLs as they are down at the controller level.

## Defining ACLs in a config file

You might not want to list your ACLs in each controller. If you would rather move these into a config, you can do so by creating a Yummy ACL config file. This works like many other CakePHP config files.

First YummyAcl must have config => true defined as a config option when loading the component.

> File: config/yummy_acl.php

Example:



	return [
		'YummyAcl' =>[
			'Dashboard' => [
				'allow' => '*',
			],
			'User' => [
				'actions' => [
					'index' => ['admin','manager'],
					'edit' => ['admin','manager'],
					'add' => ['admin'],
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