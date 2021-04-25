# Requirement
The requirement view is similar the impact view. At the top you have the requirement-table-filter-bar, which similar the function of the filter-bar from the Impact-domain. The difference is the possible filters, because you can filter by variants and impacts at the view. There will only show all requirements, which match all configured filter and not only one. 
## special properties
* It is possible to scroll horizontal with fixed "needed-Columns". For example de Description.
* With a double click on a impact-field, the slider will show and you can config the new value for the Impact. Its importand to understand, that if you set the new value as same as the impact-value, the connect between requirement and impact will be delete.
* Sliders are only show, if you make them visible with a double click or if you make a new requirement.
* Colors will show you connections between requirements and impacts even if the sliders aren't visible

## differences to the other views
* you must forbid, that the slider can set on a value which is the oposite of his groundvalue (positive => [0,same value] || negative => [-same value,0])
* the last added/changed requirement must be stored in a extra variable, because you must know, which requirement you copy with (ALT+M(ultipy))
* you need an extra function to fill the visible colums array and slider
* Method to concat the values (not the number value) from the impacts together
* check the value if it positive (draw green) or negative (draw red)
* check if the Variants is archived.

## folder Structure

The requirement module is divided into folders. The most important folders are:

- components : Components and sub-Components reside here.
- models     : Class for representing the entities from the backend as objects.
- services   : Rest calls and data holding is implemented here to make accessing the data from components easier.
- requirement-main: The main ui component that orchestrates all other components. It is exposed and used by the UI-Application shell.




