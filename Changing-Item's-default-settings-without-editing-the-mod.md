Sience *1.5.0* version, it is possible to overwrite deafault item's values **via description.ext** file.
All you need to do is: create `class CfgKSS` in `description.ext`. Then define `class ITEM_CLASS_NAME`, where **ITEM_CLASS_NAME** is the one of the default class names. Inside this class define fields, that should overwrite default.

## Example 
```C++
class CfgKSS
{
    class kss_soda_mdew
    {
        delay = 1;
        add = "100";
    };
};
````