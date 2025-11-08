# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

MappingGenerator is a Roslyn-based code fix provider for C# that automatically generates object-to-object mapping code at design time. It's distributed as both a Visual Studio Extension (VSIX) and NuGet packages, serving as a design-time alternative to AutoMapper.

**Note**: This project was archived as FOSS in June 2021 and converted to a commercial product. The commercial version is available at https://www.mappinggenerator.net/

## Build Commands

The solution file is located at `MappingGenerator/MappingGenerator.sln`.

### Build the entire solution
```bash
msbuild MappingGenerator/MappingGenerator.sln /t:Rebuild
```

### Restore NuGet packages
```bash
nuget restore MappingGenerator/MappingGenerator.sln
```

### Run all tests
```bash
dotnet test --no-build --verbosity normal MappingGenerator/MappingGenerator.sln
```

### Build with dotnet CLI (alternative)
```bash
dotnet build MappingGenerator/MappingGenerator.sln --configuration Release
```

**Requirements**:
- .NET Core 3.1.x SDK
- MSBuild (Visual Studio 2019, v16.8-16.9) for VSIX project
- .NET Compiler Platform SDK for development

## Solution Structure

The solution contains 4 projects:

1. **MappingGenerator/** (`netstandard1.3`) - Core analyzer and refactoring engine
   - The main library that implements all mapping generation logic
   - Distributed as a NuGet package

2. **MappingGenerator.Test/** (`netcoreapp3.0`) - Test project
   - Uses NUnit 3 + SmartAnalyzers.RoslynTestKit
   - Tests organized by feature in subdirectories

3. **MappingGenerator.Vsix/** - Visual Studio Extension wrapper
   - Packages the analyzer for Visual Studio Marketplace

4. **OnBuildGenerator/** - Build-time code generator
   - Separate NuGet package for build-time generation

## Architecture Overview

### Feature Entry Points

The analyzer provides functionality through three main feature types located in `MappingGenerator/MappingGenerator/Features/`:

**Refactorings** (4 providers):
- `MappingGeneratorRefactoring` - Main mapping code generation
- `EmptyInitializationBlockRefactoring` - Complete empty object initialization blocks
- `ImplementCloneMethodRefactoring` - Generate ICloneable implementations
- `UpdateLambdaParameterRefactoring` - Update lambda parameters for mappings

**Code Fixes** (4 providers):
- `ExplicitConversionCodeFixProvider` - Fix CS0266 (explicit conversion errors)
- `SplattingCodeFixProvider` - Fix CS7036 (missing parameter errors)
- `InvocationScaffoldingCodeFixProvider` - Scaffold method invocations
- `UseLocalVariablesAsParameterCodeFixProvider` - Bind local variables as parameters

**Suggestions** (1 provider):
- `MethodParametersSuggestionProvider` - Suggest method parameters

### Core Mapping Engine

The mapping logic is in `MappingGenerator/MappingGenerator/Mappings/`:

- **`MappingEngine.cs`** - Main expression mapping orchestrator (~800 LOC)
- **`MappingImplementorEngine.cs`** - Dispatches to appropriate mapping strategy
- **`CloneMappingEngine.cs`** - Handles clone operations

**Mapping Strategies** (`Mappings/MappingImplementors/`):
The engine uses different implementors based on method signature:
- Single-parameter pure mapping methods (returns new object)
- Multi-parameter mapping methods
- Constructor-based mappings
- Update methods (void, modifies target parameter)
- This-object update methods (void instance methods)

**Source Finding** (`Mappings/SourceFinders/`):
Chain of responsibility pattern to find mapping sources:
- Object member mapping (property-to-property)
- Local scope variable sources
- Method signature scaffolding
- Wrapper/nullable type unwrapping
- Ignorable mapping filtering

**Matching** (`Mappings/MappingMatchers/`):
- `BestPossibleMatcher` - Intelligent property matching algorithm
- `SingleSourceMatcher` - Direct one-to-one mappings

### Roslyn Utilities

`MappingGenerator/MappingGenerator/RoslynHelpers/` contains utilities for working with Roslyn APIs:
- `SemanticModelExtensions` - Semantic analysis helpers
- `ObjectHelper` - Type and object analysis
- `SymbolHelper` - Symbol inspection utilities
- `ObjectProperty`/`ObjectField` - Property/field abstraction
- `SyntaxHelper`/`SyntaxGeneratorExtensions` - Syntax tree construction
- `MappingTargetHelper` - Target type analysis

### Method Analysis

`MappingGenerator/MappingGenerator/MethodHelpers/` contains method signature analysis:
- `MethodHelper` - Method signature parsing
- `MethodInvocation`/`ConstructorInvocation` - Invocation representation
- `MatchedParameterList` - Parameter matching logic

## Test Infrastructure

Tests use NUnit 3 with Roslyn-specific testing infrastructure:
- **SmartAnalyzers.RoslynTestKit** v3.0.61 for analyzer testing
- **Resource-based test cases** - Each feature has `.resx` files with test cases and auto-generated `Designer.cs` classes

Test organization mirrors feature structure:
```
MappingGenerator.Test/
├── MappingGenerator/           # Core mapping tests
├── EmptyInitializationBlock/
├── ExplicitConversions/
├── ImplementCloneMethod/
├── InvocationScaffolding/
├── MethodParameterSuggestion/
├── OnBuildGenerator/
├── Splatting/
├── UpdateLambdaParameter/
└── UseLocalVariablesAsParameters/
```

## Key Architectural Patterns

1. **Roslyn Code Analyzers API** - Uses MEF (Managed Extensibility Framework) with `[ExportCodeRefactoringProvider]` and `[ExportCodeFixProvider]` attributes
2. **Strategy Pattern** - Pluggable mapping implementors selected based on method signature
3. **Chain of Responsibility** - Ordered source finders attempting matches until one succeeds
4. **Visitor Pattern** - Syntax tree traversal for analysis
5. **Async/Await** - Heavy use of async APIs for document manipulation (Roslyn requirement)

## Key Dependencies

**Main Library**:
- `Microsoft.CodeAnalysis.CSharp.Workspaces` v2.8.2 - Roslyn compiler APIs
- `Microsoft.CodeAnalysis.Features` v2.0.0
- `Pluralize.NET` v0.1.84 - Smart name pluralization for collections

**Tests**:
- `Microsoft.CodeAnalysis.CSharp.Workspaces` v3.7.0
- `SmartAnalyzers.RoslynTestKit` v3.0.61
- `NUnit` v3.10.1

## C# Language Features

- Target: C# 8.0
- Main library: .NET Standard 1.3 (broad compatibility)
- Tests: .NET Core 3.0

## CI/CD

The project uses GitHub Actions (`.github/workflows/pr-verification.yml`):
- Runs on Windows with .NET Core 3.1.x
- Uses MSBuild for building
- Generates both VSIX and NuGet packages
- PR builds use versioning: `pr-{number}.{run_number}`
