**Inherits:** _[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) > [Reference](https://docs.godotengine.org/en/stable/classes/class_reference.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Dictionary that can be saved in disk like a custom resource. 
 Used as [Shared Variables] so that the data it holds can be accessed and modified from multiple 
 parts of the code. Based on the idea of Unity's Scriptable Objects and Ryan Hipple's Unite Talk.
 
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | [value](dictionaryvariable#value) | `{}` |  
  
## Signals  
  
- **value_updated**() 
  
 Signal emitted when the Variable's value is updated.
  
---------
  
## Properties Descriptions  
  
### value 
- _[Array](https://docs.godotengine.org/en/stable/classes/class_array.html)_ **value**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`{}`</th> </tr>  
<tr> <th>_Setter_</th> <th>_set_value</th> </tr>  
</tbody></table> Shared Variable value
  
---------
