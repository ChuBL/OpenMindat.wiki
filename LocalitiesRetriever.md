# LocalitiesRetriever Class Documentation

## Overview
The `LocalitiesRetriever` class in the `openmindat` package is designed for querying locality data from the Mindat API. It enables the construction of queries based on a variety of parameters such as country, description, elements inclusion/exclusion, and more. The class supports method chaining for flexible query building and provides functionalities to save the queried data.

## Usage
Create an instance of the `LocalitiesRetriever` class and use its methods to set up your query parameters and retrieve data.

### Example
```python
from openmindat import LocalitiesRetriever

lr = LocalitiesRetriever()
lr.country("France").description("quartz").saveto("/path/to/directory")
```

## Methods

### country(COUNTRY_STR)
Sets the country or region for the query.
- `COUNTRY_STR` (str): The country/region name.
- Returns: self
- Example: `lr.country("United States")`

### cursor(CURSOR_STR)
Sets the pagination cursor for the query.
- `CURSOR_STR` (str): The pagination cursor value.
- Returns: self

### description(DESCRIPTION_STR)
Sets the description for the query.
- `DESCRIPTION_STR` (str): The description.
- Returns: self
- Example: `lr.description("quartz")`

### elements_exc(ELEMENTS_EXC)
Excludes certain chemical elements from the query.
- `ELEMENTS_EXC` (str): Comma-separated string of elements to exclude.
- Returns: self
- Example: `lr.elements_exc("Au,Ag")`

### elements_inc(ELEMENTS_INC)
Includes certain chemical elements in the query.
- `ELEMENTS_INC` (str): Comma-separated string of elements to include.
- Returns: self
- Example: `lr.elements_inc("Fe,Cu")`

### expand(EXPAND_FIELDS)
Expands the query to include additional fields.
- `EXPAND_FIELDS` (list[str] or str): Fields to expand.
- Returns: self

### fields(FIELDS)
Specifies the fields to be retrieved in the query.
- `FIELDS` (str): Selected fields.
- Returns: self
- Example: `lr.fields("id,name,ima_formula")`

### id__in(ID_IN_STR)
Sets specific IDs for the query.
- `ID_IN_STR` (str): The IDs, separated by commas.
- Returns: self

### omit(OMIT_FIELDS)
Omits certain fields from the query results.
- `OMIT_FIELDS` (str): Fields to omit.
- Returns: self

### page_size(PAGE_SIZE)
Sets the number of results per page.
- `PAGE_SIZE` (int): Number of results per page.
- Returns: self

### txt(TXT_STR)
Sets a locality name filter for the query.
- `TXT_STR` (str): The locality name.
- Returns: self

### updated_at(DATE_STR)
Sets the last updated datetime for the query.
- `DATE_STR` (str): The datetime in format %Y-%m-%d %H:%M:%S.
- Returns: self
- Example: `lr.updated_at('2022-01-01 12:00:00')`

### saveto(OUTDIR, FILE_NAME)
Executes the query and saves the results to a specified directory.
- `OUTDIR` (str): Directory path.
- `FILE_NAME` (str): Optional. Name of the file where the results will be saved.
- Returns: None

### save(FILE_NAME)
Executes the query and saves the results to the current directory.
- `FILE_NAME` (str): Optional. Name of the file where the results will be saved.
- Returns: None

### get_list()
Executes the query and saves the results to an object.
- Returns: List of Dictionaries

## Additional Information
For more details, please refer to the [Mindat API documentation](https://api.mindat.org/schema/redoc/).

[Back to Top](#LocalitiesRetriever-Class-Documentation)