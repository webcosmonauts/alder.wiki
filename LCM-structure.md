# Modifier model example

```php
<?php

class YourModifier 
{
    private $leaf_type = 'pages'; // string or array
    
    private $prefix = 'seo';

    private $fields = [
        'parent' => [
            'display_name' => 'Strona nadrzędna',
            'type' => 'relation',
            'relation_type' => 'belongsTo',
            'leaf_type' => 'page',
            'nullable' => true,
            'panel' => 'right',
        ],
        'template' => [
            'display_name' => 'Szablon strony',
            'type' => 'template',
            'panel' => 'right',
            'nullable' => true
        ],
        'thumbnail' => [
            'display_name' => 'Miniaturka',
            'type' => 'file',
            'panel' => 'right',
            'nullable' => true,
        ],
        'page_bg' => [
            'display_name' => 'Tło strony',
            'type' => 'file',
            'panel' => 'right',
            'nullable' => true
        ],
        'seo' => [
            'display_name' => 'SEO',
            'fields' => [
                'seo_description' => [
                    'display_name' => 'Opis',
                    'type' => 'text',
                    'nullable' => true,
                ],
                'seo_keywords' => [
                    'display_name' => 'Słowa kluczowe',
                    'type' => 'text',
                    'nullable' => true,
                ],
            ],
        ],
    ];

    private $bread = [
        'browse' => [
            'table_columns' => 'title',
        ],
    ];

    private $conditions = [
        [
            'parameter' => 'leaf-type',
            'operator' => 'is',
            'value' => 'pages',
        ]
    ];
 }
```

## Field structure
```php
'field_slug' => [
    'display_name' => 'some field', // name of field to display near input

    'type' => 'relation',           // input type, options: 'relation', 'text', 'number',
                                    // 'select', 'select-multiple', 'checkbox', 'radio',
                                    // 'password', 'file', 'file-multiple', 'date',
                                    // 'datetime-local', 'time', 'month', 'color'
    'relation_type' => 'belongsTo', // relation type, only required if 'type' is 'relation'
                                    // ['belongsTo', 'belongsToMany']

    'leaf_type' => 'page',          // id or name of leaf type that is used for relation

    'options' => [                  // (optional) array of options, goes with specific inputs i.e. 'select'
        'option_1' => 'Option 1',   // 'key' value will be stored to LCMV
        'option_2' => 'Option 2'    // 'value' is used as display text
    ],

    'panel' => 'right',             // (optional) panel to display this field in
                                    // by default, 'left' panel is used

    'default' => 'default_value',   // (optional) default value to use if user doesn't provide anything

    'nullable' => true,             // (optional) whether the field is nullable or not
    //!!!  if nullable is not set or is false and there is no default value,  !!!\\
    //!!!  field is considered to be required                                 !!!\\
],
```