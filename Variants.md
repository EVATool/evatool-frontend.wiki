# How to use the dialog

The Variants domain offers a Modal which can be used by the other domains.
Below is shown how to open the dialog.


```
this.dialog.open(VariantDialogComponent, {data: {id: ''}});
```
If it is needed an id of a variant can be passed:

```
this.dialog.open(VariantDialogComponent, {data: {id: 'id of a variant'}});
```
If you do so the variant will be highlighted in case it is archived.

In case you want to know, when the Dialog is closed you can subscribe the afterClosed event. To do so the dialog reference need to be stored in a variable.

```

 const dialogref = this.dialog.open(VariantDialogComponent, {data: {id: 'id of a variant'}});
 dialogref.afterClosed().subscribe(() => {
      this.variantsRestService.getVariants(this.analysisId).subscribe((result: any) => {
      
    });
```

An example of how to use it can be found [here](https://github.com/EVATool/evatool-frontend/blob/main/src/app/requirement/components/requirement-table/requirements-table.component.ts) in Line 295 ff.