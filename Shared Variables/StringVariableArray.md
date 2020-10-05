**Inherits:** _[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) > [Reference](https://docs.godotengine.org/en/stable/classes/class_reference.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Array of [StringVariable](stringvariable) that can be saved in disk like a custom resource. 
 Used as [Shared Variables] so that the data it holds can be accessed and modified from multiple 
 parts of the code. Based on the idea of Unity's Scriptable Objects and Ryan Hipple's Unite Talk.
 
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | [value](stringvariablearray#value) | `[]` |  
  
## Methods 
  
| return type | method signature |  
| ----------- | ---------------- |  
| [null](https://docs.godotengine.org/en/stable/classes/class_null.html) | **[push](stringvariablearray#push)**([Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) element) |  
| [null](https://docs.godotengine.org/en/stable/classes/class_null.html) | **[erase](stringvariablearray#erase)**([StringVariable](stringvariable) element) |  
| [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) | **[get_string_array](stringvariablearray#get_string_array)**() |  
  
## Signals  
  
- **value_updated**() 
  
 Signal emitted when the Variable's value is updated.
  
---------
  
## Properties Descriptions  
  
### value 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **value**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`[]`</th> </tr>  
<tr> <th>_Setter_</th> <th>_set_value</th> </tr>  
<tr> <th>_Getter_</th> <th>_get_value</th> </tr>  
</tbody></table> Shared Variable value
  
---------
## Method Descriptions  
  
### push 
- _void_ **push**([Variant](https://docs.godotengine.org/en/stable/classes/class_variant.html) element) 
  
  
---------
### erase 
- _void_ **erase**([StringVariable](stringvariable) element) 
  
  
---------
### get_string_array 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **get_string_array**() 
  
  
---------
