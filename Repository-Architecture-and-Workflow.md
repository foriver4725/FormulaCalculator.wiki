```mermaid
flowchart TB
    subgraph Repo["FormulaCalculator Repository"]
        subgraph Dotnet["dotnet"]
            Core["FormulaCalculator<br/>Core library"]
            Tests["FormulaCalculator.Tests<br/>Unit tests"]
            Bench["FormulaCalculator.Benchmarks<br/>Benchmarks"]
            Compare["FormulaCalculator.Benchmarks.LibraryComparison<br/>Library comparison"]
        end

        subgraph Tools["PythonTools"]
            Version["VersionTextApplier"]
            Graph["BenchmarkResultGraphMaker"]
        end

        subgraph Unity["Unity"]
            DeployedDll["Built DLL"]
            UnityAsm["Assembly Definition wrapper<br/>foriver4725.FormulaCalculator"]
            UnityProj["Unity Project"]
        end

        Package["NuGet Package (.nupkg)"]
        Manual["Manual release settings"]
        NuGet["NuGet publish"]
        Results["BenchmarkResults / README"]
    end

    %% core dependencies
    Tests --> Core
    Bench --> Core
    Compare --> Core

    %% tools
    Version --> Core
    Version --> UnityProj

    Graph --> Bench
    Graph --> Compare
    Graph --> Results

    %% unity flow
    Core -.-> DeployedDll
    DeployedDll -.-> UnityAsm
    UnityAsm -.-> UnityProj

    %% nuget flow
    Core -.-> Package
    Package -.-> Manual
    Manual -.-> NuGet
```