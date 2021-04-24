# Stakeholder

The Stakeholder tab is an integral part of a created analysis. Here, the user can create a new stakeholder via a corresponding 
button and assign various attributes to it, such as guiID, name, level and priority, etc. The user can also apply various 
filters to list the desired stakeholders. Stakeholders can be edited and deleted at any time.

## Stakeholder-DTO

The Data Transfer Object (DTO) is responsible for holding the data. For Stakeholder, the Stakeholder DTO contains the following
attributes:
````
export class StakeholderDTO {
  stakeholderName: any = '';
  stakeholderLevel: any = ''; // individual, organisation, Society
  priority: any = '';
  impactList?: any = [];
  guiId: any = ''; // ORG1, IND1, SOC4
  rootEntityID: any = '';
  analysisId: any = '';
}
````

## Stakeholder-Data-Service

The respective methods from the Stakeholder data service are called from the frontend itself. These in turn call the methods
from the Stakeholder-Rest-Service.

The following methods are included in the Stakeholder Data service:

````
// Check the impact Filter
static checkImpactFilter(data: Stakeholder, value: any): boolean
````
````
// Load all Stakeholder
loadStakeholder(): void
````
````
// Create an empty default Stakeholder
createStakeholder(): void 
````
````
// Create a Stakeholder with data
save(stakeholder: Stakeholder): void
````
````
// Create default Stakeholder
createDefaultStakeholder(): Stakeholder
````
````
// Multi Filter
customFilterPredicate(data: Stakeholder, filters: string): boolean
````
````
// Set Filter
filterSetFilter(filter?: Stakeholder): void
````
````
// Filter priority
filterPrio(prio: number): void
````
````
// Filter Level
filterLevel(level: string): void
````
````
// Reset Filter
resetFilter(): void
````
````
// Filter Impact
filterImpact(value: any): void
````
````
// Set Search Text
setSearchText(event: string): void
````
````
// Update a Stakeholder
update(stakeholder: Stakeholder): void
````
````
// Load Analysis ID
loadAnalysisIDFromRouter(): void
````
````
// Delete Stakeholder
delete(stakeholder: Stakeholder): void
````


## Stakeholder-Rest-Service

This service contains various methods that are called by the HTTP client. Here, various data are to be loaded or written
from the backend. The data can finally be analyzed via the **subscribe** method. **Subscribe** can also indicate the
success of the respective operation.

The following methods are in the Stakeholder-Rest service:

````
// Get all Stakeholder
getStakeholders(): Observable<any>
````
````
// Get Stakeholder by Analysis ID
getStakeholdersByAnalysisId(analysisId: any): Observable<any>
````
````
// Get Stakeholder by ID
getStakeholdersById(id: any): Observable<any>
````
````
// Create Stakeholder
createStakeholder(stakeholderDTO: StakeholderDTO): Observable<any>
````
````
// Update Stakeholder
updateStakeholder(stakeholderDTO: StakeholderDTO): Observable<any>
````
````
// Delete Stakeholder
deleteStakeholder(stakeholder: Stakeholder): Observable<any>
````
