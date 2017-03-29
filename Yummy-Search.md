Welcome to the YummySearch documentation. This is a rudimentary search component designed to work with CakePHPs Paginator component and ORM. It supports searching the base model as well as HasOne and BelongsTo associations only.

## Configuration

Load YummySearch in any method where you want to add search functionality to your paginated table.

Example:

```php
    // load component
    $this->loadComponent('Yummy.YummySearch',[
        'model' => 'ModelName',
    ]);

    // any additional things you want to add to the paginator component 
    // such as sorting, limits, contains, conditions etc..
    $this->paginate = [
        'contain' => [
            'hasOneAssociation'
        ]
    ];

    // call search
    $this->YummySearch->search();
        
    // call paginate
    $results = $this->paginate($this->ModelName);
```
In your view file call the Yummy Search Helper to display the search UI.

Example:

```php
    <?php
        $this->helpers()->load('Yummy.YummySearch');
        echo $this->YummySearch->basicForm();
    ?>
```
Finally you will need to include a small JavaScript file:

	<script src="/yummy/js/yummy-search.js"></script>

## Setting which fields are searchable

All fields in the base model and its associations are searchable by default. You can limit whats displayed by setting entire models and their fields to either allow or deny.

Example:
```php
    $this->loadComponent('Yummy.YummySearch',[
        'model' => 'Users',
        //'operators' => ['match' => 'Matching'],
        'allow' => [
            'Users' => ['name','type'],
            'UserOrganizations' => ['name','status'],
        ],
        'deny' => [
            'UserPasswords' => '*',
            'UserGroups' => ['id']
        ]
    ]);
```
In this example we limit the searchable fields to Users name and type, UserOrganizations name and status. We deny searching on all UserPasswords fields and on the UserGroups id field.

## Setting which operators are displayed

You can configure which operators are displayed. By default the following operators are displayed:

            [
                'containing' => 'Containing',
                'not_containing' => 'Not Containing',
                'greater_than' => 'Greater than',
                'less_than' => 'Less than',
                'matching' => 'Exact Match',
                'not_matching' => 'Not Exact Match',
            ]

* Containing performs SQL LIKE '%%' search
* Not Containing performs SQL NOT LIKE '%%' search
* Greater than performs SQL >
* Less than performs SQL <
* Exact Match performs SQL =
* Not Exact Match performs !=

Example:
```php
    $this->loadComponent('Yummy.YummySearch',[
        'model' => 'ModelName',
        'operators' => ['matching' => 'Matching', 'not_matching' => 'Not Matching'],
    ]);
```
## Changing the layout of YummySearchHelper

The YummySearchHelper uses bootstrap classes to build its interface. You can load in your own element to match the style of your theme. To do this copy the [Yummy Search Element](https://github.com/cnizzardini/cakephp-yummy/blob/master/src/Template/Element/YummySearch/basic-form.ctp) in your applications src/Template/Element directory.

You can modify all HTML elements in there and attributes to suite your needs. Howver, this may break the JavaScript code. To ensure compatibility leave all yummy-search-* classes in your custom element. Once your custom element has been built, you need to reference it with YummySearchHelper.

Example:
```php
    <?php
        $this->helpers()->load('Yummy.YummySearch');
        echo $this->YummySearch->basicForm([
            'element' => 'yummy-search-custom',
        ]);
    ?>