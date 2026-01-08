Task 1: Data Understanding

I first explored the dataset by checking its shape, columns, and data types to understand its structure and identify possible data quality issues.
Several problems were found. Some numeric columns were stored as text. Reviews is numeric but saved as an object. Installs contains commas and plus signs, and Price includes currency symbols, making calculations unreliable. The Size column has mixed formats such as MB, KB, and values like “Varies with device”. The Rating column contains missing values that could bias analysis. Last Updated is stored as text instead of a date, and Genres sometimes contains multiple values in a single cell.
The Size column is the most risky because it mixes units and unclear values. The App column should not be used for machine learning since it is only an identifier. The Category column appears relatively clean because its values are consistent and well-defined.


Task 2: Missing Value Strategy

Missing values were handled based on the importance of each column instead of removing data blindly.
Missing values in Rating were filled using the median to avoid bias against new apps. The Type column had very few missing values, so they were filled with the most common category. Missing values in Content Rating were filled with “Unknown” to preserve information.
Blindly dropping missing values would remove new and less popular apps, leading to biased and misleading results.


Task 4: Data Type Fixing

Some columns were stored as text even though they represent numbers, which can break sorting and analysis.
Installs was cleaned by removing symbols and converting it to numeric form. Price was converted to numeric after removing currency symbols. Size was standardized to megabytes, and unclear values were treated as missing. Fixing these data types ensures accurate and reliable analysis.