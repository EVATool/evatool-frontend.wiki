DTO (Data Transfer objects) is a data container for moving data between layers. They are also termed as transfer objects. DTO is only used to pass data and does not contain any business logic. They only have simple setters and getters.

Source: https://www.codeproject.com/Articles/1050468/Data-Transfer-Object-Design-Pattern-in-Csharp

The DTO in the frontend should at most be constructed in exactly the same way as the DTO in the backend.
```
export class VariantDTO {
  id: any = '';
  title: any = '';
  description: any = '';
  subVariant: any = {};
  analysisId: any = '';
  guiId: any = '';
  archived: any = false;
}
```