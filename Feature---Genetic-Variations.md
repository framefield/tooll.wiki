Discussion how "genetic variations" feature could work


UI-Elements
--------------
- __Variations-List__ - a list of variation-icons that activated on hover
- __More Variations-Button__ -  
- __...from Selection-Button__ - is disabled by default. Gets enabled after a variation has been selected.
- __Favorites-List__ - Keeps a list of all selected previously selected variations. 
- __Granularity-Drop-Down__ - a dropdown-list containing options like..
  - "Nearly Identical"
  - "Very Similar"
  - "Similar"
  - "Different"
  - "Very Different"

UI Steps 
---------
* Open Variations Panel
* Select an Operator
* -> __Variation__-Panel automatically generates variations with the current __Granularity__-setting
* User hovers though some suggestions and clicks on one
* -> The variation is highlighted with a blue heart. In the lower row an heart is added to favorites.
* The "More like this" button gets enabled

Questions
----------
* What's the difference between __Parameter Presets__ and __Favorites__?
  * maybe the variations-panel should be be a part of the parameter presets area?
* How do I delete favorites?
* How do users learn about mouse-wheel?
* How to users learn about "disabling parameter interpolation"
