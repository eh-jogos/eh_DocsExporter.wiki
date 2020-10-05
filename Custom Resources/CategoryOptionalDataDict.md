**Inherits:** _[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) > [Reference](https://docs.godotengine.org/en/stable/classes/class_reference.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Dictionary of [CategoryOptionalData](categoryoptionaldata), to be saved in disk and used somewhat like a database by the
 plugin. This is what allows it to show the relevant fields in the Docs Exporter tab.

 If you rename a category and the description disappears, look for the file in 
 `res://addons/eh_jogos.docs-exporter/shared_variables/dict_categories_optional_data.tres` and it
 will still hold the description inside a key with the name of the old category.
 
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [value](categoryoptionaldatadict#value) | `{}` |  
  
## Signals  
  
- **value_updated**() 
  
 signal emitted whenever the dictionary changes.
  
---------
  
## Properties Descriptions  
  
### value 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **value**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`{}`</th> </tr>  
<tr> <th>_Setter_</th> <th>_set_value</th> </tr>  
<tr> <th>_Getter_</th> <th>_get_value</th> </tr>  
</tbody></table> Dictionary that only accepts [CategoryOptionalData] as values.
  
---------
