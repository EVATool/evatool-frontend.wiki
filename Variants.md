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