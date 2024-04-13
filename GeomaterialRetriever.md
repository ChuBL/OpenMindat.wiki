# GeomaterialRetriever Class Documentation

## Overview
The `GeomaterialRetriever` class is a comprehensive tool for querying geomaterial data from the Mindat API. It offers a range of methods to set specific query parameters, allowing for detailed information retrieval about various geomaterials, including minerals and rocks. This class supports method chaining for complex queries and provides functionalities to save the query results either to a specified directory or the current directory.

## Initialization
To use the `GeomaterialRetriever`, create an instance of the class:

```python
from openmindat import GeomaterialRetriever
gr = GeomaterialRetriever()
```

## Methods
Below is a detailed explanation of each method available in the `GeomaterialRetriever` class:

### 1. `bi_min(MIN)`
Sets the minimum value of birefringence for filtering minerals.
- **Parameters:**
  - `MIN (str)`: The minimum value of birefringence.
- **Example Usage:**
  ```python
  gr.bi_min("0.01")
  ```

### 2. `bi_max(MAX)`
Sets the maximum value of birefringence for filtering minerals.
- **Parameters:**
  - `MAX (str)`: The maximum value of birefringence.
- **Example Usage:**
  ```python
  gr.bi_max("0.05")
  ```

### 3. `cleavagetype(CLEAVAGETYPE)`
Sets the cleavage type for filtering minerals.
- **Parameters:**
  - `CLEAVAGETYPE (str or list[str] or None)`: The cleavage types.
- **Example Usage:**
  ```python
  gr.cleavagetype("Perfect")
  ```

### 4. `colour(COLOUR)`
Sets the color for filtering minerals.
- **Parameters:**
  - `COLOUR (str)`: The color to filter by. If None is provided, the color filter will be removed.
- **Example Usage:**
  ```python
  gr.colour("green")
  ```

### 5. `color(COLOR)`
A convenience method that calls `colour(COLOR)`.
- **Parameters:**
  - `COLOR (str)`: The color to filter by.
- **Example Usage:**
  ```python
  gr.color("green")
  ```

### 6. `crystal_system(CRYSTAL_SYSTEM)`
Sets the crystal system for filtering minerals.
- **Parameters:**
  - `CRYSTAL_SYSTEM (str or list[str] or None)`: The crystal systems to filter by.
- **Example Usage:**
  ```python
  gr.crystal_system("Hexagonal")
  ```

### 7. `density_max(MAX)`
Sets the maximum density value for filtering minerals.
- **Parameters:**
  - `MAX (float)`: The maximum density value.
- **Example Usage:**
  ```python
  gr.density_max(5.0)
  ```

### 8. `density_min(MIN)`
Sets the minimum density value for filtering minerals.
- **Parameters:**
  - `MIN (float)`: The minimum density value.
- **Example Usage:**
  ```python
  gr.density_min(2.0)
  ```

### 9. `diaphaneity(DIAPHANEITY)`
Sets the diaphaneity (transparency) for filtering minerals.
- **Parameters:**
  - `DIAPHANEITY (str or list[str])`: The diaphaneity options.
- **Example Usage:**
  ```python
  gr.diaphaneity("Transparent")
  ```

### 10. `elements_exc(ELEMENTS_EXC)`
Excludes specific chemical elements from the query.
- **Parameters:**
  - `ELEMENTS_EXC (str)`: Comma-separated string of elements to exclude.
- **Example Usage:**
  ```python
  gr.elements_exc("Au,Ag")
  ```

### 11. `elements_inc(ELEMENTS_INC)`
Includes specific chemical elements in the query.
- **Parameters:**
  - `ELEMENTS_INC (str)`: Comma-separated string of elements to include.
- **Example Usage:**
  ```python
  gr.elements_inc("Fe,Cu")
  ```

### 12. `entrytype(ENTRYTYPE)`
Filters the query by entry types.
- **Parameters:**
  - `ENTRYTYPE (int or list[int])`: The entry type(s) to filter by.
- **Example Usage:**
  ```python
  gr.entrytype(0)  # 0 for mineral
  ```

### 13. `expand(EXPAND_FIELDS)`
Expands the query to include related minerals and specific fields.
- **Parameters:**
  - `EXPAND_FIELDS (str or list[str])`: The fields to expand. Options include "description", "type_localities", "locality", etc.
- **Example Usage:**
  ```python
  gr.expand("description")
  ```

### 14. `fields(FIELDS)`
Specifies the fields to retrieve for each geomaterial.
- **Parameters:**
  - `FIELDS (str)`: Comma-separated string of fields to retrieve.
- **Example Usage:**
  ```python
  gr.fields("id,name,ima_formula")
  ```

### 15. `fracturetype(FRACTURETYPE)`
Filters minerals by fracture type.
- **Parameters:**
  - `FRACTURETYPE (str or list[str] or None)`: The fracture types to filter by.
- **Example Usage:**
  ```python
  gr.fracturetype("Conchoidal")
  ```

### 16. `groupid(GROUPID)`
Sets the group ID for filtering the query.
- **Parameters:**
  - `GROUPID (int)`: The group ID to filter the query.
- **Example Usage:**
  ```python
  gr.groupid(12)
  ```

### 17. `hardness_max(MAX)`
Filters minerals by maximum hardness value.
- **Parameters:**
  - `MAX (float)`: The maximum hardness value.
- **Example Usage:**
  ```python
  gr.hardness_max(7.0)
  ```

### 18. `hardness_min(MIN)`
Filters minerals by minimum hardness value.
- **Parameters:**
  - `MIN (float)`: The minimum hardness value.
- **Example Usage:**
  ```python
  gr.hardness_min(3.0)
  ```

### 19. `id__in(ID_IN_LIST)`
Sets specific IDs for the query.
- **Parameters:**
  - `ID_IN_LIST (str or list[str])`: The IDs to filter the query.
- **Example Usage:**
  ```python
  gr.id__in(["1001", "1002", "1003"])
  ```

### 20. `ima(IS_IMA)`
Includes only IMA-approved names or excludes them.
- **Parameters:**
  - `IS_IMA (bool)`: Boolean value to include or exclude IMA-approved names.
- **Example Usage:**
  ```python
  gr.ima(True)
  ```

### 21. `ima_notes(IMA_NOTES)`
Filters the query by IMA notes.
- **Parameters:**
  - `IMA_NOTES (list[str])`: IMA notes to filter the query.
- **Example Usage:**
  ```python
  gr.ima_notes(["PENDING_APPROVAL", "REJECTED"])
  ```

### 22. `ima_status(IMA_STATUS)`
Sets the IMA status for filtering the query.
- **Parameters:**
  - `IMA_STATUS (list[str])`: The IMA status to filter by.
- **Example Usage:**
  ```python
  gr.ima_status(["APPROVED", "QUESTIONABLE"])
  ```

### 23. `lustretype(LUSTRETYPE)`
Sets the lustre type for filtering minerals.
- **Parameters:**
  - `LUSTRETYPE (list[str])`: The lustre types to filter the query. Options include "Adamantine", "Metallic", "Pearly", etc.
- **Example Usage:**
  ```python
  gr.lustretype(["Metallic", "Pearly"])
  ```

### 24. `meteoritical_code(METEORITICAL_CODE)`
Filters minerals based on their meteoritical code.
- **Parameters:**
  - `METEORITICAL_CODE (str)`: The meteoritical code to filter the query.
- **Example Usage:**
  ```python
  gr.meteoritical_code("L5")
  ```

### 25. `meteoritical_code_exists(IS_METEORITICAL_CODE_EXISTS)`
Includes or excludes geomaterials based on the presence of a meteoritical code.
- **Parameters:**
  - `IS_METEORITICAL_CODE_EXISTS (bool)`: Include/exclude geomaterials with meteoritical codes.
- **Example Usage:**
  ```python
  gr.meteoritical_code_exists(True)
  ```

### 26. `name(NAME)`
Filters minerals by their name.
- **Parameters:**
  - `NAME (str)`: The name of the mineral to filter by.
- **Example Usage:**
  ```python
  gr.name("Quartz")
  ```

### 27. `non_utf(IS_NON_UTF)`
Includes or excludes non-UTF mineral names in the query.
- **Parameters:**
  - `IS_NON_UTF (bool)`: Whether to include non-UTF mineral names.
- **Example Usage:**
  ```python
  gr.non_utf(True)
  ```

### 28. `omit(OMIT_FIELDS)`
Excludes specified fields from the query.
- **Parameters:**
  - `OMIT_FIELDS (str)`: The fields to omit, separated by commas.
- **Example Usage:**
  ```python
  gr.omit("id,name")
  ```

### 29. `optical2v_max(MAX)`
Filters minerals by maximum optical 2V value.
- **Parameters:**
  - `MAX (float)`: The maximum optical 2V value.
- **Example Usage:**
  ```python
  gr.optical2v_max(60)
  ```

### 30. `optical2v_min(MIN)`
Filters minerals by minimum optical 2V value.
- **Parameters:**
  - `MIN (float)`: The minimum optical 2V value.
- **Example Usage:**
  ```python
  gr.optical2v_min(30)
  ```

### 31. `opticalsign(OPTICALSIGN)`
Sets the optical sign for the geomaterial query.
- **Parameters:**
  - `OPTICALSIGN (str)`: The optical sign of the geomaterial.
- **Example Usage:**
  ```python
  gr.opticalsign("+")
  ```

### 32. `opticaltype(OPTICALTYPE)`
Sets the optical type of the geomaterial.
- **Parameters:**
  - `OPTICALTYPE (str or list)`: The optical type(s) of the geomaterial.
- **Example Usage:**
  ```python
  gr.opticaltype("Biaxial")
  ```

### 33. `ordering(ORDERING)`
Orders the response by a specific field.
- **Parameters:**
  - `ORDERING (str)`: The field name to order the response by.
- **Example Usage:**
  ```python
  gr.ordering("name")
  ```

### 34. `page(PAGE)`
Sets the page number for paginated results.
- **Parameters:**
  - `PAGE (int)`: The page number.
- **Example Usage:**
  ```python
  gr.page(2)
  ```

### 35. `page_size(PAGE_SIZE)`
Sets the number of results per page.
- **Parameters:**
  - `PAGE_SIZE (int)`: The number of results per page.
- **Example Usage:**
  ```python
  gr.page_size(50)
  ```

### 36. `polytypeof(POLYTYPEOF)`
Sets the polytype of the geomaterial.
- **Parameters:**
  - `POLYTYPEOF (int)`: The polytype of the geomaterial.
- **Example Usage:**
  ```python
  gr.polytypeof(3)
  ```

### 37. `q(SEARCHING_KEYWORDS)`
Sets keywords for searching geomaterials.
- **Parameters:**
  - `SEARCHING_KEYWORDS (str)`: Keywords to search for.
- **Example Usage:**
  ```python
  gr.q("gemstone")
  ```

### 38. `ri_max(MAX)` / `ri_min(MIN)`
Sets the maximum/minimum refractive index for geomaterials.
- **Parameters:**
  - `MAX/MIN (float)`: The maximum/minimum refractive index.
- **Example Usage:**
  ```python
  gr.ri_max(1.8)
  gr.ri_min(1.4)
  ```

### 39. `streak(STREAK)`
Filters geomaterials by streak color.
- **Parameters:**
  - `STREAK (str)`: The streak color of the geomaterial.
- **Example Usage:**
  ```python
  gr.streak("white")
  ```

### 40. `synid(SYNID)`
Sets the synonym ID for the geomaterial query.
- **Parameters:**
  - `SYNID (int)`: The synonym ID of the geomaterial.
- **Example Usage:**
  ```python
  gr.synid(123)
  ```

### 41. `tenacity(TENACITY)`
Sets the tenacity of geomaterials.
- **Parameters:**
  - `TENACITY (str or list or None)`: The tenacity of the geomaterial.
- **Example Usage:**
  ```python
  gr.tenacity("brittle")
  ```

### 42. `updated_at(DATE_STR)`
Sets the last updated datetime for the query.
- **Parameters:**
  - `DATE_STR (str)`: The last updated datetime in the format YYYY-MM-DD HH:MM:SS.
- **Example Usage:**
  ```python
  gr.updated_at('2022-01-01 12:00:00')
  ```

### 43. `varietyof(VARIETYOF)`
Sets the variety of the geomaterial query.
- **Parameters:**
  - `VARIETYOF (int)`: The variety of the geomaterial.
- **Example Usage:**
  ```python
  gr.varietyof(456)
  ```

### 44. `saveto(OUTDIR, FILE_NAME)` / `save(FILE_NAME)`
Executes the query and saves the results.
- **Parameters:**
  - `OUTDIR (str)`: Optional. The directory path where the results will be saved.
  - `FILE_NAME (str)`: Optional. Name of the file where the results will be saved.
- **Example Usage:**
  ```python
  gr.saveto("/path/to/directory")
  gr.save()
  ```

### 45. `get_list()`
Executes the query and query and saves the results to an object.
- **Parameters:**
  - None
- **Returns:**
  - list of dictionaries
- **Example Usage:**
  ```python
  gemstones = gr.q("gemstone").get_list()
  ```

## Saving Query Results
The class provides three methods to save the retrieved data:

- `save(FILE_NAME)`: Saves the query results to the current directory.
- `saveto(OUTDIR, FILE_NAME)`: Saves the query results to a specified directory.
- `get_list()`: Saves the query results as a list of dictionaries.

## Examples
Here are some examples of using the `GeomaterialRetriever` class to perform complex queries:

```python
# Example 1: Querying with multiple parameters and saving
gr = GeomaterialRetriever()
gr.cleavagetype('Distinct/Good').colour('blue').crystal_system(["Amorphous", "Hexagonal"]).save()

# Example 2: Setting density range and saving to a specific directory
gr = GeomaterialRetriever()
gr.density_max('9').density_min(8).saveto("/path/to/directory", "Geomaterial_Density_8-9")

# Examples 3; setting results to look for "gemstone" keywork and saving to a variable
gr = GeomaterialRetriever()
gemstones = gr.q("gemstone").get_list()


```

## Additional Information
For more details, please refer to the [Mindat API documentation](https://api.mindat.org/schema/redoc/).

[Back to Top](#GeomaterialRetriever-Class-Documentation)