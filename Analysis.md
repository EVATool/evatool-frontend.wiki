# Structure of the Analysis module

In addition to the actual analysis, the Analysis module also consists of the values and the stakeholders. However, the stakeholders are not located in the same project folder.

The structure of the Analysis-module consists of:

- services
- models
- components

The services are used for communication with the backend. The components represent the actual user interface. The models 
represent the various objects that are displayed in the tool. The analysis module contains two components for the analysis 
itself, "analysis-main" and "analysis-dialog". "Analysis-main" takes care of the correct display of the individual analyses, here 
a single analysis can also be viewed. "Analysis-dialog" represents the dialog for creating a new analysis or a template.

The components "value-template" and "value-template-table" provide the correct table display of the values in the analysis dialog.

The modules "stakeholder-main" and "stakeholder-table" ensure the correct display of the actual stakeholder table.
In addition, there are various components to correctly display the different filters for the stakeholder table.
