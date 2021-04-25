# Requirement
The requirement view is similar the impact view. At the top you have the requirement-table-filter-bar, which similar the function of the filter-bar from the Impact-domain. The difference is the possible filters, because you can filter by variants and impacts at the view. There will only show all requirements, which match all configured filter and not only one. 
## special properties
* It is possible to scroll horizontal with fixed "needed-Columns". For example de Description.
* With a double click on a impact-field, the slider will show and you can config the new value for the Impact. Its importand to understand, that if you set the new value as same as the impact-value, the connect between requirement and impact will be delete.
* Sliders are only show, if you make them visible with a double click or if you make a new requirement.
* Colors will show you connections between requirements and impacts even if the sliders aren't visible

## RequirementsDTO
````
export class Requirements{
  [k: string]: any;
  rootEntityId!: any;
  projectID = '';
  uniqueString = '';
  requirementDescription = '';
  values!: Value[];
  requirementImpactPoints!: RequirementImpactPoints[];
  variantsTitle!: Variants[];
}
````
## Requirements-Data-Service
The Requirements-Data-Service is for the communication between the gui-components and the Requirements-Rest-Service, which sends the Requests to the backend.

````
createRequirement(idForProject: string): void
````
````
deleteRequirement(requirements: Requirements): void 
````
Copy the parameter requirement one to one (only uniqueString and rootEntityId not)
````
copyRequirement(copyRequirement: Requirements): void 
````
````
updateRequirements(element: Requirements): void
````
there are also some more methodes of the service, but there are only for testing or "helper"-methodes.

## Requirements-Rest-Service
This Service sends the Request to the backend. It only have the standard CRUD-Methodes.
````
  getRequirements(analysisId: string): Observable<Requirements[]> 

  createRequirements(requirement: Requirements): Observable<any> 

  updateRequirements(requirement: Requirements): Observable<any>

  deleteRequirements(requirements: Requirements): Observable<any> 
````


