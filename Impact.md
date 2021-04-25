# Impact Wiki

## Folder Structure

The impact module is divided into folders. The most important folders are:

- components : Components and sub-Components reside here.
- dtos       : DTOs mirroring the DTOs from the backend.
- models     : Class for representing the entities from the backend as objects.
- services   : Rest calls and data holding is implemented here to make accessing the data from components easier.
- impact-main: The main ui component that orchestrates all other components. It is exposed and used by the UI-Application shell.

## Services

There are three kinds of services:

- Rest Services: Performs rest calls to the backend.
- Data Services: Holds data retrieved from the backend.
- Mapper Services: Maps DTOs received from backend to internal frontend representation (model).

How the services access each other is show here:

+-------------------------------------+<br/>
|-------------------------------------|<br/>
|-----Components----------------------|<br/>
|---------↓---------------------------|<br/>
|----Data Service → Mapper Service----|<br/>
|---------↓---------------------------|<br/>
|----Rest Service---------------------|<br/>
|-------------------------------------|<br/>
+-------------------------------------+<br/>

## 



## 



