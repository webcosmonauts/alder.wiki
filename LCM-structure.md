# LCM structure

```javascript
{
    "fields": {                           // a must-have parameter, if no fields needed - leave empty array
        "field_name": {
            "type": "relation",           // input type, options: 'relation', 'text', 'number', 'select', 'select-multiple', 
                                          //                      'checkbox', 'radio', 'password', 'file', 'file-multiple', 
                                          //                      'date', 'datetime-local', 'time', 'month', 'color'

            "relation_type": "belongsTo", // relation type, only required if "type" is "relation"
                                          // available relations: 'hasOne', 'hasMany', 'belongsTo', 'belongsToMany'

            "leaf_type": "page",          // id or name of leaf type that is used for relation

            "options": {                  // (optional) array of options, goes with specific inputs i.e. 'select'
                "option_1": "Option 1",   // 'key' value will be stored to LCMV
                "option_2": "Option 2",   // 'value' is used as display text
            },

            "panel": "right",             // (optional) panel to display this field in
                                          // by default, 'left' panel is used

            "default": "default_value",   // (optional) default value to use if user doesn't provide anything

            "nullable": true,             // (optional) whether the field is nullable or 

            //!!!  if nullable is not set or is false and there is no default value,  !!!\\
            //!!!  field is considered to be required                                 !!!\\
        },
    },
    "bread": {
        "browse": {
            "table_columns": ["title"],   // array of fields to show in browse view
        }
    }
}
```