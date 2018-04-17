In fact, any item can be used like food or drink. Your items may be defined in other __*.pbo__ files. But there are two things needed:
* Item is defined in classes __CfgWeapons__ or __CfgMagazines__. 
* The main item class contains subclass __KSS__.

Good expample can be seen in [KSS's cfgWeapons file](https://github.com/Kurt212/KSS/blob/master/src/cfgWeapons.hpp).

Now mod supports 4 types of KSS based items:
* __Food__ type

   | Field          | Type          | Description    |
   | -------------  |:-------------:| -------------  |
   | type           | STRING        | Should be equal to **"food"** |
   | delay          | NUMBER        | Defines how long will the usage take in **seconds** |
   | add            | STRING        | Defines an **SQF** expression, that returns how many points the item adds to **Hunger** |

* __Drink__ type

   | Field          | Type          | Description    |
   | -------------  |:-------------:| -------------  |
   | type           | STRING        | Should be equal to **"drink"** |
   | delay          | NUMBER        | Defines how long will the usage take in **seconds** |
   | add            | STRING        | Defines an **SQF** expression, that returns how many points the item adds to **Thirst** |

* __Both__ type

   | Field          | Type          | Description    |
   | -------------  |:-------------:| -------------  |
   | type           | STRING        | Should be equal to **"both"** |
   | delay          | NUMBER        | Defines how long will the usage take in **seconds** |
   | add            | STRING        | Defines an **SQF** expression, that returns how many points the item adds both to **Hunger** and **Thirst**  |

* __Both2__ type

   | Field          | Type          | Description    |
   | -------------  |:-------------:| -------------  |
   | type           | STRING        | Should be equal to **"both2"** |
   | delay          | NUMBER        | Defines how long will the usage take in **seconds** |
   | add            | STRING        | Defines an **SQF** expression, that returns and array [**value to add to Hunger**, **value to add to Thirst**]  |

* __Alcohol__ type

   | Field          | Type          | Description    |
   | -------------  |:-------------:| -------------  |
   | type           | STRING        | Should be equal to **"alcohol"** |
   | delay          | NUMBER        | Defines how long will the usage take in **seconds** |
   | add            | STRING        | Defines an **SQF** expression, that returns how many points the item adds to **Alcohol level** |
   | duration       | STRING        | Defines an **SQF** expression, that returns the duration of Alcohol effect  |
   | addWater       | STRING        | Defines an **SQF** expression, that returns how many points the item adds to **Thirst**  |



