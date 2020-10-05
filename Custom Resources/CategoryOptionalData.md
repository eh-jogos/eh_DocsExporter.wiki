**Inherits:** _[Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) > [Reference](https://docs.godotengine.org/en/stable/classes/class_reference.html) > [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)_  
## Description  
 Struct to hold optional data for categories, like descriptions or weight to be used in HUGO
 
  
## Properties 
  
| type | property | default value |  
| ---- | -------- | ------------- |  
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html) | [weight](categoryoptionaldata#weight) | `0` |  
| [String](https://docs.godotengine.org/en/stable/classes/class_string.html) | [description](categoryoptionaldata#description) | `""` |  
  
## Signals  
  
- **struct_updated**() 
  
 Signal emitted whenever any struct variable is changed.
  
---------
  
## Properties Descriptions  
  
### weight 
- _[int](https://docs.godotengine.org/en/stable/classes/class_int.html)_ **weight**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>`0`</th> </tr>  
<tr> <th>_Setter_</th> <th>_set_weight</th> </tr>  
</tbody></table> Value hugo will use to order categories in the side menu. "Heavier" categories will appear to 
 the bottom and "lighter" ones will appear towards the top. Be careful though that "0" means 
 "disabled" so if you start setting weights for some categories set the ones you want to be on top
 with at least a value of "1"

 Can be filled in through the Docs exporter tab, in the Project Settings.
  
---------
### description 
- _[String](https://docs.godotengine.org/en/stable/classes/class_string.html)_ **description**  
  
<table><tbody>  
<tr> <th>_Default_</th> <th>``</th> </tr>  
<tr> <th>_Setter_</th> <th>_set_description</th> </tr>  
</tbody></table> Each category page gets a TOC with all the links that are inside it. If you want this auto 
 generated page to have a description as well, use this field. 

 Can be filled in through the Docs exporter tab, in the Project Settings.
  
---------
