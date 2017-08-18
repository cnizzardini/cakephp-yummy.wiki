Welcome to the YummySearch documentation. This is a rudimentary search component designed to work with CakePHPs Paginator component and ORM. It supports searching the base model and other associations such as HasOne, BelongsTo, and HasMany. Other Associations have not been tested yet.

A compromise that was made is that you must use the [Cake Query Builder](https://book.cakephp.org/3.0/en/orm/query-builder.html). It was much easier to search on deep associations using [matching](https://book.cakephp.org/3.0/en/orm/query-builder.html#filtering-by-associated-data) over using the simple paginator array format.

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
    $query = $this->Invoices->find()->contain([
        'Customers',
        'Items' => [
            'ItemsCost'
        ]
    ]);

    // call search
    $q = $this->YummySearch->search($query);
        
    // call paginate
    $results = $this->paginate($q);
```
In your view file call the Yummy Search Helper to display the search UI.

Example:

```php
    <?php
        $this->helpers()->load('Yummy.YummySearch');
        echo $this->YummySearch->basicForm();
    ?>
```
Finally you will need to include a small JavaScript file, this is generic JS, no frameworks or libraries are used.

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
        // you can also just deny all models, YummySearch looks at allow rules before deny rules
        // 'deny' => '*'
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
## Changing the layout of YummySearchHelper (optional)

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
```

## JavaScript Event listeners (optional)

When a search field is changed a custom event called "yummySearchFieldChange" is dispatched. You can attach an event listener to do things like change input columns to datepickers. This will pass over an event object. You'll want to look at the e.detail object which contains:

* dataType: (string) date, string, integer, etc.
* input: (dom object) the search element, the first drop down in the row
* operator: (dom object) the operator element, the second drop down in the row

Here is an example using jQuery, but you can use whatever library or no library. This takes all date and timestamp fields and adds the bootstrap datepicker to them.

```javascript
    document.addEventListener('yummySearchFieldChange', function(e){
        switch(e.detail.dataType){
            case 'date':
            case 'timestamp':
                $(e.detail.input).datetimepicker({
                    format: 'YYYY-MM-DD',
                });
                $(e.detail.operator).find('option[value="containing"]').attr('disabled',true);
                $(e.detail.operator).find('option[value="not_containing"]').attr('disabled',true);
                $(e.detail.operator).val('matching');
                break;
            default:
                try{
                    $(e.detail.input).datetimepicker('destroy');
                }
                catch(e){

                }
        }
    }, false);
```