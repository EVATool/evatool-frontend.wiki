# Analysis
The analysis describes the topmost part in the whole EVATool. An analysis contains all the data provided by the user and
the resulting results. The user can create a new analysis at any time and accordingly manage and delete them. 
Analyses are based on templates, these templates contain different [values](https://github.com/EVATool/evatool-frontend/wiki/Values), 
which can be defined by the user. The templates are basically also analyses, templates should be created by the user first.

The information of the analysis itself can be changed at any time by clicking on the title or the description. Via the **Delete** button in the **Drop-Down-Menu** an analysis can be deleted.

## Analysis-Listing
The different analyses are generated on the basis of a **for-loop** within a container. A single analysis is described 
in the analysis-main-component.html.


## Open Analysis-Dialog

For creating an analysis or a template as well as for changing the background image, a corresponding dialog window (analysis-dialog) 
opens. This contains different input fields as well as buttons, which adapt to the respective situation. So only the fields 
from the dialog are displayed, which are needed in the respective situation.

The analysis dialog is called for the different cases as follows:

````
this.dialog.open(AnalysisDialogComponent, {data: {isTemplate: false}});
````
The attribute **isTemplate** describes whether the analysis is a template or a normal analysis.

## Analysis-DTO

The Data Transfer Object (DTO) is responsible for holding the data. For Analysis, the Analysis DTO contains the following 
attributes:
````
export class AnalysisDTO {
  rootEntityID: any = '';
  analysisName: string = '';
  analysisDescription: string = '';
  lastUpdate: any = '';
  image: any = '';
  isTemplate = false; // Is this Analysis a Template?
  uniqueString: any = ''; // Analysis_ID: for example: ANA1, ANA2, ANA3...
  date: any = '';
}
````

## Analysis-Data-Service

The respective methods from the analysis data service are called from the frontend itself. These in turn call the methods 
from the Analysis-Rest-Service.

The following methods are included in the Analysis Data service:

````
// Map a AnalysisDTO to a Analysis 
static fromDto(analysisDTO: AnalysisDTO): Analysis 
````
````
// Map a Analysis to a AnalysisDTO 
static toDto(analysis: Analysis): AnalysisDTO
````
````
// Create a new Analysis
save(analysis: Analysis): void
````
````
// Update a new Analysis
update(analysis: Analysis): void
````
````
// Load a Analysis by ID
loadAnalysis(id: string): void
````
````
// Load all Analysis
loadAllAnalysis(): void
````
````
// Delete a Analysis
deleteAnalysis(analysis: Analysis): void 
````

## Analysis-Rest-Service

This service contains various methods that are called by the HTTP client. Here, various data are to be loaded or written 
from the backend. The data can finally be analyzed via the **subscribe** method. **Subscribe** can also indicate the 
success of the respective operation.

The following methods are in the Analysis-Rest service:

````
// Get all Analysis
getAnalysis(): Observable<AnalysisDTO>
````
````
// Create a whole copy of a Analysis
deepCopy(analysisId: string, analysisDto: AnalysisDTO): Observable<AnalysisDTO>
````
````
// Get a Analysis by ID
getAnalysisById(id: any): Observable<AnalysisDTO>
````
````
// Create a Analysis
createAnalysis(analysisDTO: AnalysisDTO): Observable<any>
````
````
// Update a Analysis
updateAnalysis(analysisDTO: AnalysisDTO): Observable<any>
````
````
// Delete a Analysis
deleteAnalysis(analysis: Analysis): Observable<any>
````
