Welcome to the YummySearch documentation. This is a rudimentary search component designed to work with CakePHPs Paginator component and ORM. It supports searching the base model and other associations such as HasOne, BelongsTo, and HasMany. Other Associations have not been tested yet.

A compromise that was made is that you must use the [Cake Query Builder](https://book.cakephp.org/3.0/en/orm/query-builder.html). It was much easier to search on deep associations using [matching](https://book.cakephp.org/3.0/en/orm/query-builder.html#filtering-by-associated-data) over using the simple paginator array format. Since it does use the Cake ORM and Paginator it should work with any database that CakePHP supports. To date Yummy Search has only been tested with MySQL/MariaDb.

## Configuration (3 easy steps)

**Step 1:** Load YummySearch in any method where you want to add search functionality to your paginated table. You can replace this with your own (read further down).

Example:

```php
$query = $this->Invoices->find()->contain([
    'Customers',
    'Items' => [
        'ItemsCost'
    ]
]);

// load component
$this->loadComponent('Yummy.YummySearch',[
    'query' => $query, // Cake\ORM\Query object is required
]);

// call search
$q = $this->YummySearch->search($query);
    
// call paginate
$results = $this->paginate($q);
```

**Step 2:** In your view file call the Yummy Search Helper to display the search UI.

Example:

```php
<?php
    $this->helpers()->load('Yummy.YummySearch');
    echo $this->YummySearch->basicForm();
?>
```
**Last Step:** Finally you will need to include a small JavaScript file, this is generic JS, no frameworks or libraries are used.

```html
<script src="/yummy/js/yummy-search.js"></script>
```

But wait, you can do more!

## Setting which fields are searchable

All fields in the base model and its associations are searchable by default. You can limit whats displayed by setting entire models and their fields to either allow or deny.

Example:
```php
$this->loadComponent('Yummy.YummySearch',[

    'query' => $query,

    // allow takes precedence over deny
    'allow' => [
        'Users' => ['name','type'],
        'UserOrganizations' => ['name','status'],
    ],

    // remember allow takes precedence over everything in deny
    'deny' => [
        // deny the entire model
        'UserPasswords' => '*',
        // deny a specific field
        'UserGroups' => ['id']
    ],

    // you can also just deny all models
    'deny' => '*'
]);
```

## Other Settings

We can change the name of fields in UI, add dropdowns (with use of JavaScript event handler), and change the type of operators displayed in the search UI.

```php
$this->loadComponent('Yummy.YummySearch',[

    // Required
    'query' => $query, 

    'allow' => [
        'Organization' => [
            /**
             * Change how the column appears in the search UI 
             * (i.e. make human readable)
             */
            'name' => 'Vendor',

            /**
             * No changes made so current_status will appears as 
             * "Current Status" in UI
             */
            'current_status'
        ],

        /**
         * You can put stuff inside columns element, not required but eventually 
         * we'll have settings at the model level
         */
        'Invoice' => [
            'columns' => [
                // change how the column appears in the search UI
                'created' => 'Payment Period', 

                // defaults to "Payment Date" in UI.
                'payment_date',

                /**
                 * Specify a drop down using _options as well as set a human 
                 * readable name. Use JavaScript event listeners to show 
                 * these options.
                 */
                'yyyy' => [
                    '_niceName' => 'Year',
                    '_options' => ['2017','2016','2015','2014']
                ]
            ]
        ],

        // Don't need all that fancy stuff? A simple array still works.
        'Property' => ['name','contact'],
    ],

    /**
     * Customize which operators are displayed and their display name, 
     * but be sure to maintain the array keys listed below!
    **/
    'operators' => [
        [
            'containing' => 'Containing', // SQL LIKE '%%'
            'not_containing' => 'Not Containing', // SQL NOT LIKE '%%'
            'greater_than' => 'Greater than', // SQL >
            'greater_than_or_equal' => 'Greater than', // SQL >=
            'less_than' => 'Less than', // SQL <
            'less_than_or_equal' => 'Less than', // SQL <=
            'matching' => 'Exact Match', // SQL =
            'not_matching' => 'Not Exact Match', // SQL !=
        ]
    ],

    // Only set if the base model is different from the controller
    'model' => false, // (default: your controllers model)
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

* field: (dom object) the search element, the first drop down in the row
* operator: (dom object) the operator element, the second drop down in the row
* input: (dom object) the variable input (search parameter)
* dataType: (string) the data type of the field: date, string, integer, etc.
* items: (array) an array of items if _options was used in YummySearch config
* prevValue: (string|null) on page reload if a default was selected this will be passed over in the event
* prevOperator: (string|null) on page reload if a default was selected this will be passed over in the event

Here is an example using jQuery, but you can use whatever library or no library. This takes all date and timestamp fields and adds the bootstrap datepicker to them.

```javascript
document.addEventListener('yummySearchFieldChange', function(e){

    $(e.detail.input).show().attr('disabled',false);
    $(e.detail.input).parent().find('select').remove();

    switch(e.detail.dataType){
        // add bootstrap date picker
        case 'date':
        case 'timestamp':
            $(e.detail.input).datetimepicker({
                format: 'YYYY-MM-DD',
            });
            $(e.detail.operator).find('option[value="containing"]').attr('disabled',true);
            $(e.detail.operator).find('option[value="not_containing"]').attr('disabled',true);
            $(e.detail.operator).val('matching');
            break;
        // create a Yes, No dropdown for booleans
        case 'boolean':
            $(e.detail.input).hide().attr('disabled',true);
            var dropdown = '<select name="YummySearch[search][]" class="form-control border-input yummy-search">';
            dropdown+= '<option value=""></option>';
            if (e.detail.value == 0) {
                dropdown+= '<option value="1">Yes</option>';
                dropdown+= '<option value="0" selected="selected">Yes</option>';
            } else if (e.detail.value == 1) {
                dropdown+= '<option value="1" selected="selected">Yes</option>';
                dropdown+= '<option value="0">Yes</option>';
            }
            dropdown+= '</select>';
            $(e.detail.input).parent().append(dropdown);
            break;
        // create a dropdown if _options was used in Yummy config
        case 'list':
            $(e.detail.input).hide().attr('disabled',true);
            $(e.detail.operator).val('matching');
            var dropdown = '<select name="YummySearch[search][]" class="form-control border-input yummy-search">';
            dropdown+= '<option value=""></option>';
            for (var i=0; i<e.detail.items.length; i++) {
                if (e.detail.value == e.detail.items[ i ]){
                    dropdown+= '<option value="' + e.detail.items[ i ] + '" selected="selected">' + e.detail.items[ i ] + '</option>';
                } else {
                    dropdown+= '<option value="' + e.detail.items[ i ] + '">' + e.detail.items[ i ] + '</option>';
                }
            }
            dropdown+= '</select>';
            $(e.detail.input).parent().append(dropdown);
            
            break;
        // default to using standard text input
        default:
            $(e.detail.operator).find('option').attr('disabled',false);
            $(e.detail.operator).val('containing');
            try{
                $(e.detail.input).datetimepicker('destroy');
            }
            catch(e){
                
            }
    }
}, false);
```