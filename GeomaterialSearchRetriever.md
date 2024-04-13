# GeomaterialSearchRetriever Class Documentation

## Overview
The `GeomaterialSearchRetriever` class in the `openmindat` package is designed for fetching geomaterial data from the Mindat API using search keywords. It provides a straightforward way to construct and execute queries based on user-defined keywords and allows saving the retrieved data either to a specific directory or the current working directory.

## Usage
To use the `GeomaterialSearchRetriever` class, first import it from the `openmindat` package and then create an instance of the class. Once instantiated, you can use its methods to set up your search and retrieve data.

### Example
```python
from openmindat import GeomaterialSearchRetriever

gsr = GeomaterialSearchRetriever()
gsr.geomaterials_search("quartz, green, hexagonal").save()
```

## Methods

### geomaterials_search(KEYWORDS)
Updates the search parameters for the geomaterials based on the provided keywords.

#### Parameters:
- `KEYWORDS` (str): A string containing the keywords for the search.

#### Returns:
- `self`: The GeomaterialSearchRetriever object, allowing for method chaining.

#### Example:
```python
gsr.geomaterials_search("amethyst, purple, crystal")
```

### saveto(OUTDIR, FILE_NAME)
Executes the search query and saves the data to the specified directory.

#### Parameters:
- `OUTDIR` (str): Optional. The directory path where the retrieved geomaterials will be saved. If not provided, the current directory is used.
- `FILE_NAME` (str): Optional. Name of the file to save results to.

#### Returns:
- None

#### Example:
```python
gsr.saveto("/path/to/save/data", "example_file")
```

### save(FILE_NAME)
Executes the search query and saves the data to the current directory.

#### Parameters:
- `FILE_NAME` (str): Optional. Name of the file to save results to.

#### Returns:
- None

#### Example:
```python
gsr.save("example_file")
```
### get_list()
Executes the query and saves the results to an object.
- Returns: List of Dictionaries
#### Example:
```python
print(gsr.get_list())
```

## Additional Information
For more details, please refer to the [Mindat API documentation](https://api.mindat.org/schema/redoc/).

[Back to Top](#GeomaterialSearchRetriever-Class-Documentation)