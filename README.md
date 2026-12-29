# Information Retrieval Search Engine

An ASP.NET Web Forms information retrieval application written in C#. It searches a collection of indexed English web pages and supports:

- Keyword search
- Exact phrase search by wrapping a query in double quotes
- Porter 2 stemming
- Spelling correction with bigrams and edit distance
- Soundex-based search
- Result ranking by term proximity or frequency
- Display of documents that contain only some of the query terms

## Technology

- ASP.NET Web Forms
- C# and .NET Framework 4.5
- IIS Express
- Microsoft SQL Server with Windows Authentication
- Entity Framework 5
- Visual Studio 2012 project format

## Project Structure

- `ir/WebApplication1.csproj` - Web application project
- `ir/WebForm1.aspx` - Search page and controls
- `ir/WebForm1.aspx.cs` - Query parsing, retrieval, spelling, and ranking logic
- `ir/EnglishPorter2Stemmer.cs` - Porter 2 stemming implementation
- `ir/Model1.edmx` - Entity Framework database model
- `ir/Web.config` - Database and application configuration
- `ir/bin/` - Existing compiled binaries
- `packages/EntityFramework.5.0.0/` - Local Entity Framework package

The Entity Framework model uses these SQL Server tables:

- `EnglishPages` - Indexed document IDs and URLs
- `II_Stemming` - Stemmed terms, document IDs, frequencies, and positions
- `II_Stopwords` - Stopword index data
- `Bigrams` - Bigram spelling-correction data
- `SoundCodes` - Soundex codes and terms

## Prerequisites

Install the following on Windows:

1. A Visual Studio version with ASP.NET Web Forms support.
2. The .NET Framework 4.5 Developer Pack or a compatible development environment.
3. IIS Express.
4. Microsoft SQL Server or SQL Server Express.
5. SQL Server Management Studio, optional but useful for database setup.

Visual Studio 2012 is the closest match to the original project. A newer Visual Studio release may need to migrate or restore legacy web project components.

## Database Setup

The application expects a SQL Server database named `IRTest_` on the local server:

```xml
data source=.;initial catalog=IRTest_;integrated security=True
```

This is configured in `ir/Web.config` as the `IRTest_Entities` connection string.

Before running the application:

1. Create the `IRTest_` database.
2. Create the tables represented by `ir/Model1.edmx`.
3. Populate `EnglishPages`, `II_Stemming`, `II_Stopwords`, `Bigrams`, and `SoundCodes`.
4. Ensure that the Windows user running IIS Express can access the database.

To use a different SQL Server instance or database name, update `IRTest_Entities` in `ir/Web.config`. The repository does not include a database creation or seed script.

## Running the Project in Visual Studio

1. Open `ir/WebApplication1.csproj` in Visual Studio.
   - The included `WebApplication1.sln` references `WebApplication1/WebApplication1.csproj`, while this repository stores the project in `ir/`. Open the project file directly if the solution reports that the project is missing.
2. Restore the project dependencies. Entity Framework 5 is already included in `packages/EntityFramework.5.0.0/`.
3. Confirm that the database connection in `ir/Web.config` is valid.
4. Press `F5` or choose **Debug > Start Debugging**.
5. IIS Express will open the search page. The project setting also specifies `http://localhost:25432/`.

If a port conflict occurs, change the project IIS Express URL:

1. Right-click `ir/WebApplication1.csproj`.
2. Open **Properties**.
3. Under **Web**, update the project URL.

## Running a Build from a Developer Command Prompt

Open **Developer Command Prompt for Visual Studio**, then run:

```powershell
cd D:\Information-Retrieval
msbuild ir\WebApplication1.csproj /t:Build /p:Configuration=Debug
```

Visual Studio Web Application build targets must be available locally, and Visual Studio developer tooling must match the project format.

## Using the Search Page

1. Enter a query in the **Query** field.
2. Optionally enable:
   - **Spelling Correction** to suggest corrected query terms.
   - **Soundex** to find terms with a similar Soundex code.
3. Select **Search**.

Search modes:

- `data mining` performs a normal term-based search.
- `"data mining"` performs exact phrase search.
- `Spelling Correction` displays the corrected phrase in **Did you mean** and lists suggestions.
- `Soundex` ranks matching documents by term frequency.

## Notes

- The retrieval code assumes document IDs are represented by contiguous database rows, and some ranking loops are limited to 1600 documents.
- The application is an academic/legacy implementation and does not use parameterized search APIs or an external search index.
- Changing the database schema or indexed document range may require corresponding updates in `WebForm1.aspx.cs` and `Model1.edmx`.
