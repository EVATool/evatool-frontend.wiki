# Values
The values on which the EVATool is based ...
- (Safety
- Care
- Autonomy
- Participation
- Privacy
- Fairness
- Self-Conception
- Liability
- Profitability
- Opportunity)   

... form the basis for the creation of templates and thus the creation of analyses. In addition to the values listed here, 
the user can create further values and link them to templates. These templates can then be used to create analyses. 
Analyses and templates are explained in more detail [here](https://github.com/EVATool/evatool-frontend/wiki/Analysis).

## Edit Values
Values can be viewed and adjusted in the Analysis dialog. However, an existing template must first be selected or a new 
one created. The Analysis dialog is explained in more detail in the [Analysis](https://github.com/EVATool/evatool-frontend/wiki/Analysis) 
chapter.

## Value-DTO

The Data Transfer Object (DTO) is responsible for holding the data. For Values, the Value DTO contains the following
attributes:
````
export class ValueDTO {
  id: any = '';
  name: any = '';
  type: any = '';
  description: any = '';
  archived = false; // bool to check if a value is archived
  analysis!: AnalysisDTO;
}
````

## Value-Data-Service

The respective methods from the value data service are called from the frontend itself. These in turn call the methods
from the Value-Rest-Service.

The following methods are included in the Value Data service:

````
// Map a ValueDTO to an Value
private static fromDto(valueDto: ValueDTO): Value
````
````
// Map a Value to an ValueDTO
private static toDto(value: Value): ValueDTO
````
````
// Load all Values by an Analysis ID
loadValuesByAnalysisId(id: string): void
````
````
// Create an Value
createValue(value: Value): void
````
````
// Update an Value
updateValue(value: Value): void
````
````
// Delete an Value
deleteValue(value: Value): void
````


## Value-Rest-Service

This service contains various methods that are called by the HTTP client. Here, various data are to be loaded or written
from the backend. The data can finally be analyzed via the **subscribe** method. **Subscribe** can also indicate the
success of the respective operation.

The following methods are in the Value-Rest service:

````
// Get all Values
getValues(): Observable<any>
````
````
// Get a Value by ID
getValueById(id: any): Observable<any>
````
````
// Create a Value
createValue(valueDTO: ValueDTO): Observable<any>
````
````
// Update a Value
updateValue(valueDTO: ValueDTO): Observable<any>
````
````
// Delete a Value
deleteValue(value: ValueDTO): Observable<any>
````
````
// Get all Values by Analysis ID
getValuesByAnalysisId(id: any): Observable<any>
````
````
// Get all Value Types
getValueTypes(): Observable<string[]>
````

