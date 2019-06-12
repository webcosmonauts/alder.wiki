# LCM structure

```javascript
{
    "lcm": {
        "entity_slug": {
            "display_name":"Entity display text",
            "fields": {                           // a must-have parameter,
                                                  // if no fields needed - leave empty array
                "field_slug": {},
                "field_slug": {},
                "field_slug": {},
            },
        },
        "entity_slug": {
           "display_name":"Entity display text",
           "fields": {
                "field_slug": {},
                "field_slug": {},
                "field_slug": {},
            },
        },
        "field_slug": {},
        "field_slug": {},
        "field_slug": {},
        "field_slug": {},
    },
    "bread": {
        "browse": {
            "table_columns": ["title"],           // array of fields to show in browse view
        }
    },
    "conditions": [
        {
            "parameter": "LeafType",
            "operator": "=",                      // (optional) if not supplied, 'equals' operator will be used
            "value": "admin-menu-item"
        }
    ]
}
```

## Custom field structure
```javascript
"field_slug": {
    "display_name": "some field",  // name of field to display near input

    "type": "relation",            // input type, options: 'relation', 'text', 'number',
                                   // 'select', 'select-multiple', 'checkbox', 'radio',
                                   // 'password', 'file', 'file-multiple', 'date',
                                   // 'datetime-local', 'time', 'month', 'color'
     "relation_type": "belongsTo", // relation type, only required if "type" is "relation"
                                   // ['belongsTo', 'belongsToMany']

     "leaf_type": "page",          // id or name of leaf type that is used for relation

     "options": {                  // (optional) array of options, goes with specific inputs i.e. 'select'
         "option_1": "Option 1",   // 'key' value will be stored to LCMV
         "option_2": "Option 2"    // 'value' is used as display text
     },

     "panel": "right",             // (optional) panel to display this field in
                                   // by default, 'left' panel is used

     "default": "default_value",   // (optional) default value to use if user doesn't provide anything

     "nullable": true,             // (optional) whether the field is nullable or not
     //!!!  if nullable is not set or is false and there is no default value,  !!!\\
     //!!!  field is considered to be required                                 !!!\\
},
```