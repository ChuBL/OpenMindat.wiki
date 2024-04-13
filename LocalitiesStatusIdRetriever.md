# LocalitiesStatusIdRetriever Class Documentation

## Overview
The `LocalitiesStatusIdRetriever` class in the `openmindat` package is designed for querying locality status data from the Mindat API by Id. The class supports method chaining for flexible query building and provides functionalities to save the queried data.

## Usage
Create an instance of the `LocalitiesStatusIdRetriever` class and use its methods to set up your search Id and retrieve data.

### Example
```python
from openmindat import LocalitiesStatusIdRetriever

lsidr = LocalitiesStatusIdRetriever()
lsidr.id(2).saveto("/path/to/directory", "Locality_status_2")
```

## Methods

### id(ID)
Declares Id to search for.
- `ID` (int): specified Id.
- Returns: self

### saveto(OUTDIR, FILE_NAME)
Executes the query and saves the results to a specified directory.
- `OUTDIR` (str): Directory path.
- `FILE_NAME` (str): file name.
- Returns: None

### save(FILE_NAME)
Executes the query and saves the results to the current directory.
- `FILE_NAME` (str): file name
- Returns: None

### get_list()
Executes the query and saves the results to an object.
- Returns: List of Dictionaries

## Additional Information
For more details, please refer to the [Mindat API documentation](https://api.mindat.org/schema/redoc/).

[Back to Top](#LocalitiesStatusIdRetriever-Class-Documentation)