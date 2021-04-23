The following methods are implemented in the Date service. The frontend events call these methods to load or edit variances.


``` MatTableDataSource ```: "Data source that accepts a client-side data array and includes native support of filtering, sorting (using MatSort), and pagination (using MatPaginator).
Allows for sort customization by overriding sortingDataAccessor, which defines how data properties are accessed. Also allows for filter customization by overriding filterTermAccessor, which defines how row data is converted to a string for filter matching."

Soruce: _MatTableDataSource class

```
Load all Variants and refresh MatTableDataSource.
loadVariants(): void
```

```
Get list of all Variants and add it to the MatTableDataSource.
getVariants(): Variant[]
```

```
Create an basic Variant Object. 
createDefaultVariant(): Variant
```

```
Add Variant to the MatTableDataSource. This object will be transmitted later to the server.
createVariant(): void
```

```
This passing object will be transmitted to the server.
save(variant: Variant): void
```

```
Reads the Analysis Id from Router URL.
loadAnalysisIDFromRouter(): void
```

```
Set Variants as archived. After archived reloading MatTableDataSource by loadVariants();.
archive(variant: Variant): void
```

```
Unset Variants as archived. After unarchive reloading MatTableDataSource by loadVariants();.
unarchive(variant: Variant): void
```

```
Delete Variants from Server. After delete reloading MatTableDataSource by loadVariants();.
delete(variant: Variant): void
```

```
Update Variants at Server. After update reloading MatTableDataSource by loadVariants();.
update(variant: Variant): void
```
