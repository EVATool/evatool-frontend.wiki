# Highlight Search

To Highlight the searched Text we are using a [pipe](https://angular.io/guide/pipes), which transforms the inner HTML text. 

## How does the pipe works
 
The pipe uses the transform funtion to wrap the text, matching the search pattern with a class:

`<span class='highlight'>${match[0]}</span>`

The class highlight is defined in the main scss file and sets the background to the color yellow.

## Example usage

In this example the given div shows the GUI ID of a stakeholder object. The shown value is refered in the first part before the '|'. in order to use the highlightSearch pipe it is necessary to refer the searchtext which is done by passing the variable, which contains the searchtext. In this case: 'highlightSearch: stakeholderDataService.searchtext'. The stakeholderDataService.searchtext contains the searched Text given by a input field.
 

`<div [innerHTML]="stakeholder.guiId | highlightSearch: stakeholderDataService.searchtext"></div>`
