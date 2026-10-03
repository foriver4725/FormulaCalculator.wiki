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

        subgraph Unity["Unity UPM Package"]
            PackageJson["package.json"]
            DeployedDll["FormulaCalculator.dll"]
            UnityTests["Editor tests"]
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
    Version --> PackageJson

    Graph --> Bench
    Graph --> Compare
    Graph --> Results

    %% unity deployment and dependencies
    Core -.->|Build and copy| DeployedDll
    Tests -.->|Copy test scripts| UnityTests
    UnityTests --> DeployedDll

    %% nuget flow
    Core -.-> Package
    Package -.-> Manual
    Manual -.-> NuGet
```