# **Portamical Architecture Overview**
## Universal Test Data for .NET Test Frameworks

**Repository:** https://github.com/CsabaDu/Portamical | **License:** MIT | **Version:** 2.0

---

## **What is Portamical?**

A **zero-dependency .NET library** that solves one problem:

> **"Write test data once, use it across xUnit, MSTest, and NUnit without duplication."**

```csharp
// Write once (framework-agnostic)
public static IEnumerable<TestData<string>> GetData()
{
    yield return CreateTestData("valid email", "returns true", "user@example.com");
}

// Use everywhere
public static TheoryData<TestData<string>> XUnitArgs => Convert(GetData());          // xUnit
public static TheoryTestData<TestData<string>> XUnitV3Args => Convert(GetData());    // xUnit v3
public static IEnumerable<object?[]> MSTestArgs => Convert(GetData());               // MSTest
public static IReadOnlyCollection<TestCaseData> NUnitArgs => Convert(GetData());     // NUnit
```

---

## **Three-Layer Architecture**

```
┌─────────────────────────────────────────────────────┐
│  Layer 3: Framework Adapters (100-300 LOC each)    │
│  ┌──────────┬──────────┬──────────┬──────────┐     │
│  │  xUnit   │ xUnit v3 │  MSTest  │  NUnit   │     │
│  │  Native  │  Custom  │  Custom  │  Custom  │     │
│  │  [Member │ [Member  │ [Dynamic │ [TestCase│     │
│  │   Data]  │ TestData]│ TestData]│DataSrc]  │     │
│  └──────────┴──────────┴──────────┴──────────┘     │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│  Layer 2: Shared (Portamical) ~500 LOC             │
│  • HashSet-based deduplication (ToDistinctReadOnly)│
│  • Exception assertions (PortamicalAssert)          │
│  • TestBase with stateful ArgsCode + IDisposable    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│  Layer 1: Core (Portamical.Core) ~8,800 LOC        │
│  • ZERO dependencies                                │
│  • 27 immutable test data types (T4-generated)      │
│  • Identity-based equality (NamedCase.Comparer)     │
│  • Factory pattern (CreateTestData*, 27 methods)    │
│  • Strategy pattern (ArgsCode + PropsCode)          │
└─────────────────────────────────────────────────────┘
```

---

## **Core Principles**

### **1. Zero Dependencies (Core)**
```xml
<!-- Portamical.Core.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
  <!-- ✅ ZERO PackageReference elements -->
</Project>
```

### **2. Identity-Based Equality**
```csharp
var test1 = CreateTestData("valid email", "returns true", "user@example.com");
var test2 = CreateTestData("valid email", "returns true", "admin@example.com");

// test1.TestCaseName == "valid email => returns true"
// test2.TestCaseName == "valid email => returns true"
// test1.Equals(test2) == true  ✅ Same identity (auto-deduplicates)
```

### **3. Immutability**
```csharp
public class TestData<T> : TestDataBase
{
    public T? Arg1 { get; init; }  // ✅ init-only (C# 9+)
}
```

### **4. HashSet Deduplication (Single-Pass)**
```csharp
// Shared layer (used by ALL adapters)
private static TRow[] ToDistinctReadOnly<TTestData, TRow>(
    this IEnumerable<TTestData> testDataCollection,
    Func<TTestData, TRow> convertRow)
{
    var namedCases = new HashSet<INamedCase>(NamedCase.Comparer);
    var rows = new List<TRow>();

    foreach (var testData in testDataCollection)
    {
        if (namedCases.Add(testData))  // ✅ O(1) dedup
        {
            rows.Add(convertRow(testData));
        }
    }

    return [.. rows];
}
```

### **5. Strategy Pattern**
```csharp
// Two strategies for materialization
ArgsCode.Instance    → Pass TestData<T> object
ArgsCode.Properties  → Pass flattened parameters

PropsCode.All                   → Include TestCaseName + args
PropsCode.TrimTestCaseName      → Exclude TestCaseName
PropsCode.TrimReturnsExpected   → Exclude Expected (IReturns)
```

---

## **Layer Comparison**

| Layer | Package | Dependencies | Code Size | Purpose |
|-------|---------|--------------|-----------|---------|
| **Core** | `Portamical.Core` | **ZERO** | ~8,800 LOC | Universal test data types |
| **Shared** | `Portamical` | Core only | ~500 LOC | Converters, assertions, TestBase |
| **Adapters** | `Portamical.{xUnit,xUnit_v3,MSTest,NUnit}` | Shared + framework | 100-300 LOC | Framework integration |

---

## **Framework Adapters**

| Adapter | Data Type | Attribute | Custom? | Deduplication | Code |
|---------|-----------|-----------|---------|---------------|------|
| **xUnit v2** | `TheoryData<T>` | `[MemberData]` | ❌ Native | Single (shared) | 100 |
| **xUnit v3** | `TheoryTestData<T>` | `[MemberTestData]` | ✅ Custom | Triple (shared + Add + GetData) | 300 |
| **MSTest** | `IEnumerable<object?[]>` | `[DynamicTestData]` | ✅ Custom | Single (shared) | 150 |
| **NUnit** | `TestCaseData` + `TestCaseTestData<T>` | `[TestCaseDataSource]` | ✅ Custom | Single (shared) | 250 |

---

## **Key Features by Layer**

### **Core Layer Features**
- ✅ **Zero dependencies** → Future-proof, no conflicts
- ✅ **Identity-based** → `"definition => result"` for deduplication
- ✅ **Immutable** → Thread-safe (parallel tests)
- ✅ **Generic (1-9 params)** → 3 families × 9 arities = **27 types**
  - `TestData<T1..T9>` (9 classes)
  - `TestDataReturns<TStruct, T1..T9>` (9 classes)
  - `TestDataThrows<TException, T1..T9>` (9 classes)
- ✅ **Factory pattern** → 27 `CreateTestData*()` methods, constructors internal
- ✅ **T4-generated** → 27 classes (8,800 LOC) from 4 templates

### **Shared Layer Features**
- ✅ **HashSet deduplication** → Single-pass O(n) via `NamedCase.Comparer`
- ✅ **Exception assertions** → `PortamicalAssert.ThrowsDetails()` with delegate injection
- ✅ **Stateful TestBase** → `ArgsCode` property + `IDisposable` auto-reset
- ✅ **90% code reuse** → Adapters are thin (800 LOC vs. 2,000 LOC without sharing)

### **Adapter Layer Features**
- ✅ **Framework-native** → Uses/extends framework attributes
- ✅ **Custom enhancements** → xUnit v3, MSTest, NUnit add Portamical features
- ✅ **Thin bridges** → 100-300 LOC per framework
- ✅ **Type-safe** → Strongly-typed where possible (xUnit, NUnit)

---

## **Usage Example (All Layers)**

```csharp
// ═══════════════════════════════════════════════════════════════
// Layer 1: Core - Define test data (framework-agnostic)
// ═══════════════════════════════════════════════════════════════
using static Portamical.Core.Factories.TestDataFactory;

public class EmailValidatorDataSource
{
    public IEnumerable<TestData<string>> GetValidEmails()
    {
        yield return CreateTestData("standard", "returns true", "user@example.com");
        yield return CreateTestData("subdomain", "returns true", "user@mail.example.com");
    }

    public IEnumerable<TestDataThrows<ArgumentException, string>> GetInvalidEmails()
    {
        yield return CreateTestDataThrows("null", new ArgumentNullException("email"), null);
    }
}

// ═══════════════════════════════════════════════════════════════
// Layer 2: Shared - Converters automatically deduplicate
// ═══════════════════════════════════════════════════════════════
// (Used transparently by Layer 3 adapters)

// ═══════════════════════════════════════════════════════════════
// Layer 3: Adapters - Framework-specific usage
// ═══════════════════════════════════════════════════════════════

// xUnit v2
using Portamical.xUnit.TestBases;

public class XUnitTests : TestBase
{
    public static TheoryData<TestData<string>> Args => Convert(_dataSource.GetValidEmails());

    [Theory, MemberData(nameof(Args))]  // Native xUnit
    public void Test(TestData<string> testData) { }
}

// xUnit v3
using Portamical.xUnit_v3.Attributes;
using Portamical.xUnit_v3.TestBases;

public class XUnitV3Tests : TestBase
{
    public static TheoryTestData<TestData<string>> Args 
        => Convert(_dataSource.GetValidEmails(), testMethodName: nameof(Test));

    [Theory, MemberTestData(nameof(Args))]  // Custom Portamical
    public void Test(TestData<string> testData) { }
}

// MSTest
using Portamical.MSTest.Attributes;
using Portamical.MSTest.TestBases;

[TestClass]
public class MSTestTests : TestBase
{
    public static IEnumerable<object?[]> Args => Convert(_dataSource.GetValidEmails());

    [TestMethod, DynamicTestData(nameof(Args))]  // Custom Portamical
    public void Test(TestData<string> testData) { }
}

// NUnit
using Portamical.NUnit.Attributes;
using Portamical.NUnit.TestBases;

[TestFixture]
public class NUnitTests : TestBase
{
    public static IReadOnlyCollection<TestCaseData> Args => Convert(_dataSource.GetValidEmails());

    [Test, TestCaseDataSource(nameof(Args))]  // Custom Portamical
    public void Test(TestData<string> testData) { }
}
```

---

## **Design Trade-offs**

| Decision | ✅ Benefit | ❌ Cost | Verdict |
|----------|-----------|---------|---------|
| **Zero deps (Core)** | Future-proof, secure, no conflicts | Manual implementations | ✅ Essential |
| **Identity equality** | Auto-dedup, traceability | Name collision risk | ✅ Transformative |
| **Immutability** | Thread-safe | No post-creation changes | ✅ Perfect |
| **T4 generation** | Zero deps, build-free | Manual regeneration | ✅ Pragmatic |
| **Custom attributes** | Enhanced features | Extra code (xUnit v3/MSTest/NUnit) | ✅ Valuable |
| **1-9 param limit** | Covers 99.9% of cases | Doesn't support 10+ | ✅ Reasonable |

---

## **Key Metrics**

| Metric | Value |
|--------|-------|
| **Core dependencies** | **0** |
| **Core code size** | 8,800 LOC (27 classes, T4-generated) |
| **Shared code size** | 500 LOC (reused by all adapters) |
| **Adapter code size** | 100-300 LOC each |
| **Code reuse** | 90% (800 LOC vs. 2,000 LOC without sharing) |
| **Supported frameworks** | 4 (xUnit v2, xUnit v3, MSTest 4, NUnit 4) |
| **Generic type support** | 1-9 parameters |
| **Test data families** | 3 (General, Returns, Throws) |
| **Total test data types** | **27** (9 per family: 3 × 9) |
| **Factory methods** | 27 (1 per test data type) |

---

## **When to Use Portamical**

### **✅ Ideal For:**
- 100+ parameterized tests
- Multi-framework projects (different teams/frameworks)
- Framework migration (incremental, no rewrite)
- Long-lived projects (5+ years)
- Regulatory/audit requirements (traceability)
- Teams prioritizing consistency

### **⚠️ Not Ideal For:**
- <50 parameterized tests (simple `[InlineData]` sufficient)
- Single framework, no migration plans
- Quick prototypes
- Simple CRUD tests

---

## **Quick Start**

```bash
# Install packages
dotnet add package Portamical.Core
dotnet add package Portamical.xUnit      # or .MSTest, .NUnit, .xUnit_v3

# Use factory
using static Portamical.Core.Factories.TestDataFactory;

yield return CreateTestData("def", "res", arg1);
```

---

## **Architecture Documentation**

1. **[Portamical.Core Architecture](core-architecture.md)** - Zero-dependency foundation (27 types)
2. **[Portamical Shared Layer Architecture](shared-architecture.md)** - Converters, assertions, TestBase
3. **[Portamical Framework Adapters Architecture](adapters-architecture.md)** - xUnit, xUnit v3, MSTest, NUnit

---

## **Architecture Philosophy**

> **"Test data is a domain object with identity. Make it immutable, universal, and zero-dependency at the core. Share deduplication and assertion logic in the middle. Keep framework adapters thin and respectful of each framework's idioms."**

**Three principles:**
1. **Foundation (Core)**: Zero dependencies, immutable, identity-based, 27 types (3 families × 9 arities)
2. **Reuse (Shared)**: 90% code reuse via HashSet deduplication
3. **Respect (Adapters)**: Framework-native or enhanced custom attributes

---

**Repository:** https://github.com/CsabaDu/Portamical  
**License:** MIT  
**Author:** Csaba Dudas ([@CsabaDu](https://github.com/CsabaDu))  

---
---

# **Portamical.Core Architecture**  
## Zero‑Dependency Foundation for Universal Test Data

**Package:** `Portamical.Core`  
**Size:** ~50 KB  
**Dependencies:** **None**

---

## **What Is Portamical.Core?**

Portamical.Core is the **domain layer** of the Portamical ecosystem. It defines test data as **immutable, identity‑driven domain objects**, replacing fragile `object[]` arrays with strongly typed, self‑describing structures.

```csharp
// Instead of: object[] { "valid email", "user@example.com" }
// Use: TestData<string> with identity "valid email => returns true"
```

This layer contains **no framework dependencies**, ensuring portability across all .NET test runners.

---

## **Architecture Overview**

```
Portamical.Core  (ZERO dependencies)
│
├── Identity/
│   ├── INamedCase        – Identity contract
│   └── NamedCase         – Equality via TestCaseName
│
├── TestDataTypes/
│   ├── ITestData, TestDataBase
│   ├── Models/
│   │   ├── TestData<T1..T9>            (27 classes)
│   │   ├── TestDataReturns<T,T1..T9>   (27 classes)
│   │   └── TestDataThrows<T,T1..T9>    (27 classes)
│   └── Factories/
│       └── TestDataFactory – CreateTestData*() APIs
│
└── Strategy/
    ├── ArgsCode     – Instance vs Properties
    └── PropsCode    – Property inclusion rules
```

**Total:** 81 generated classes (~8,800 LOC) + base abstractions.

---

## **Five Core Principles**

### **1. Identity‑Based Equality**

```csharp
public abstract class NamedCase : INamedCase
{
    public abstract string TestCaseName { get; init; }  // "definition => result"

    public bool Equals(NamedCase? other)
    => Comparer.Equals(this, other);

    public static IEqualityComparer<INamedCase> Comparer { get; }
}
```

**Why it matters:**  
- Automatic deduplication  
- Deterministic naming  
- Self‑documenting test output  

---

### **2. Immutability**

```csharp
public class TestData<T> : TestDataBase
{
    public T? Arg1 { get; init; }   // init‑only
}
```

**Benefits:**  
- Thread‑safe for parallel test execution  
- Predictable behavior  
- Functional, side‑effect‑free design  

---

### **3. Three Test Data Families**

```csharp
// General
var td = CreateTestData("valid", "success", "arg1");

// Return values
var ret = CreateTestDataReturns("identical", expected: 0, "test", "test");

// Exceptions
var thr = CreateTestDataThrows("null input", new ArgumentNullException("paramName"), null);
```

Each family supports **1–9 parameters**, generated via T4.

---

### **4. Strategy Pattern (Flexible Materialization)**

```csharp
public enum ArgsCode { Instance, Properties }
public enum PropsCode { All, TrimTestCaseName, TrimReturnsExpected, TrimThrowsExpected }
```

```csharp
testData.ToArgs(ArgsCode.Instance);     // [ testData ]
testData.ToArgs(ArgsCode.Properties);   // [ arg1, arg2, ... ]
```

**Purpose:**  
Different test frameworks expect different shapes — Portamical adapts automatically.

---

### **5. Factory Pattern**

```csharp
using static Portamical.Core.Factories.TestDataFactory;

yield return CreateTestData("def", "res", "arg1", 42);
yield return CreateTestDataReturns("def", 0, "arg1");
yield return CreateTestDataThrows("def", new ArgumentNullException("paramName"), null);
```

**Why factories:**  
- Hide 81 constructors  
- Enforce immutability  
- Provide consistent API surface  

---

## **Key Abstraction: TestDataBase**

```csharp
public abstract class TestDataBase : NamedCase, ITestData
{
    protected TestDataBase(string definition)
    {
        _definition = definition;
        TestCaseName = CreateTestCaseName();  // "definition => result"
    }

    public abstract string GetResult();

    public virtual object?[] ToArgs(ArgsCode argsCode, PropsCode propsCode)
    {
        var args = ToObjectArray(argsCode);
        return args.Length == 0
            ? throw new ArgumentOutOfRangeException(nameof(propsCode),
                "The selected PropsCode produced no arguments; at least one value is required.")
            : args;
    }

    protected virtual object?[] ToObjectArray(ArgsCode argsCode)
        => argsCode switch
        {
            ArgsCode.Instance    => [ this ],
            ArgsCode.Properties  => [ TestCaseName ],
            _ => throw new ArgumentOutOfRangeException(nameof(argsCode))
        };
}
```

---

## **T4 Code Generation**

```
SharedHelpers.ttinclude (MaxArity = 9)
    ↓
├── TestDataFactory.tt        → 1,800 LOC
├── TestData.tt               → 2,400 LOC
├── TestDataReturns.tt        → 2,300 LOC
└── TestDataThrows.tt         → 2,300 LOC
```

**Why T4 instead of source generators:**  
- Zero dependencies  
- Deterministic output  
- Files checked into source control  

---

## **Design Trade‑offs**

| Decision | Benefit | Cost | Verdict |
|----------|---------|------|---------|
| Zero dependencies | Portable, stable | Manual implementations | Essential |
| Identity equality | Deduplication | Name collisions possible | Transformative |
| Immutability | Thread‑safe | No mutation | Correct choice |
| Struct constraint for Returns | Non‑nullable | Excludes ref types | Acceptable |
| T4 generation | Zero deps | Manual regeneration | Pragmatic |
| 1–9 arity | Covers 99.9% | No 10+ | Reasonable |

---

## **Usage Example**

```csharp
using static Portamical.Core.Factories.TestDataFactory;

public class EmailValidatorDataSource
{
    public IEnumerable<TestData<string>> GetValidEmails()
    {
        yield return CreateTestData("standard format", "returns true", "user@example.com");
        yield return CreateTestData("with subdomain", "returns true", "user@mail.example.com");
    }

    public IEnumerable<TestDataThrows<ArgumentException, string>> GetInvalidEmails()
    {
        yield return CreateTestDataThrows("null email", new ArgumentNullException("email"), null);
        yield return CreateTestDataThrows("empty email", new ArgumentException("Email cannot be empty"), "");
    }
}
```

---

## **Custom Extensions**

```csharp
public class ApiTestData : TestDataBase
{
    internal ApiTestData(string definition, string endpoint, HttpMethod method, int expected)
        : base(definition)
    {
        Endpoint = endpoint;
        Method = method;
        _expected = expected;
    }

    public string Endpoint { get; init; }
    public HttpMethod Method { get; init; }
    private readonly int _expected;

    public override string GetResult() => $"returns {_expected}";

    protected override object?[] ToObjectArray(ArgsCode argsCode)
        => argsCode switch
        {
            ArgsCode.Instance    => [ this ],
            ArgsCode.Properties  => [ Endpoint, Method, _expected ],
            _ => throw new ArgumentOutOfRangeException(nameof(argsCode))
        };
}
```

---

## **Why Portamical.Core Excels**

| Strength | Impact |
|---------|--------|
| Zero dependencies | Works anywhere, no conflicts |
| Identity‑driven | Automatic deduplication |
| Immutable | Thread‑safe, predictable |
| Generic (1–9) | Covers nearly all real‑world cases |
| Strategy pattern | Flexible materialization |
| Factory pattern | Clean API, hides complexity |
| T4 generation | Maintainable at scale |
| Defensive design | Infrastructure never throws unexpectedly |

---

## **Universality**

Portamical.Core is:

- **Framework‑agnostic** — no xUnit/MSTest/NUnit coupling  
- **Platform‑agnostic** — pure .NET  
- **Execution‑agnostic** — parallel or serial  
- **Version‑agnostic** — zero dependencies means long‑term stability  

---

## **Core Philosophy**

> **“Test data is a domain object with identity.  
> Portamical.Core makes it immutable, type‑safe, framework‑agnostic, and zero‑dependency — a foundation that works everywhere, forever.”** 

---
---
# **Portamical Shared Layer Architecture**
## Framework-Agnostic Converters, Assertions, and TestBases

**Package:** `Portamical` | **Dependencies:** `Portamical.Core` only

---

## **What is the Shared Layer?**

The **middle tier** between Portamical.Core (universal test data) and framework adapters (xUnit/MSTest/NUnit). Provides reusable converters, assertions, and test base classes that work across all frameworks.

```
Portamical.Core (domain: TestData<T>)
        ↓
Portamical (shared: Convert, Assert, TestBase)
        ↓
Framework Adapters (xUnit, MSTest, NUnit)
```

---

## **Architecture Overview**

```
Portamical/
    │
    ├── Converters/
    │   ├── CollectionConverter      - HashSet deduplication
    │   └── ITestDataConverter<T>    - Converter contract
    │
    ├── Assertions/
    │   └── PortamicalAssert         - Exception validation via delegates
    │
    └── TestBases/
        ├── TestBase                 - ArgsCode + IDisposable
        ├── TestDataCollection/
        ├── ObjectArrayCollection/
        └── (specialized bases)
```

---

## **Three Core Responsibilities**

### **1. Converters: HashSet-Based Deduplication**

**Core Implementation:**

```csharp
// Portamical/Converters/CollectionConverter.cs
private static TRow[] ToDistinctReadOnly<TTestData, TRow>(
    this IEnumerable<TTestData> testDataCollection,
    Func<TTestData, TRow> convertRow)
where TTestData : notnull, ITestData
{
    var namedCases = new HashSet<INamedCase>(NamedCase.Comparer);
    var rows = new List<TRow>();

    foreach (var testData in testDataCollection)
    {
        if (namedCases.Add(testData))  // ✅ O(1) dedup check
        {
            rows.Add(convertRow(testData));  // Convert only unique items
        }
    }

    return [.. rows];
}
```

**Public Overloads:**

```csharp
// 1. Identity conversion (returns test data itself)
public static IReadOnlyCollection<TTestData> ToDistinctReadOnly<TTestData>(
    this IEnumerable<TTestData> testDataCollection)

// 2. Convert to object[] with ArgsCode
public static IReadOnlyCollection<object?[]> ToDistinctReadOnly<TTestData>(
    this IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode)

// 3. Convert to object[] with ArgsCode + PropsCode
public static IReadOnlyCollection<object?[]> ToDistinctReadOnly<TTestData>(
    this IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode,
    PropsCode propsCode)

// 4. Generic row conversion
public static IReadOnlyCollection<TRow> Convert<TTestData, TRow>(
    this IEnumerable<TTestData> testDataCollection,
    Func<TTestData, ArgsCode, string?, TRow> convertRow,
    ArgsCode argsCode,
    string? testMethodName)
```

**Key Features:**
- ✅ Single-pass HashSet deduplication
- ✅ Converts only unique items (efficient)
- ✅ Generic `TRow` type (flexible output)
- ✅ All framework adapters use this

---

### **2. Assertions: Delegate Injection Pattern**

**Core Implementation:**

```csharp
// Portamical/Assertions/PortamicalAssert.cs
public static TException ThrowsDetails<TException>(
    Action attempt,
    TException expected,
    Func<Action, Exception?> catchException,
    Action<Type, Exception> assertIsType,
    Action<string, string?> assertEquality,
    Action<string> assertFail)
where TException : notnull, Exception
{
    var actual = catchException(attempt);
    var typedActual = ThrowsActualType(expected, actual, assertIsType, assertFail);
    return ThrowsMetadataEquality(expected, typedActual, assertEquality);
}
```

**Validates:**
1. Exception type (via `assertIsType`)
2. Exception message (via `assertEquality`)
3. Parameter name for `ArgumentException` (via `assertEquality`)

**Framework Adapters Inject Their Assertions:**

```csharp
// xUnit adapter
ThrowsDetails(attempt, expected,
    catchException: Record.Exception,
    assertIsType: Assert.IsType,
    assertEquality: Assert.Equal,
    assertFail: Assert.Fail);

// NUnit adapter
ThrowsDetails(attempt, expected,
    catchException: att => Assert.Catch(() => att()),
    assertIsType: (e, a) => Assert.That(a, Is.TypeOf(e)),
    assertEquality: (e, a) => Assert.That(a, Is.EqualTo(e)),
    assertFail: Assert.Fail);
```

**Key Features:**
- ✅ Framework-agnostic via delegates
- ✅ Consistent validation logic
- ✅ No direct dependency on any framework

---

### **3. TestBase: Stateful ArgsCode with IDisposable**

**Core Implementation:**

```csharp
// Portamical/TestBases/TestBase.cs
public abstract class TestBase : IDisposable
{
    protected static ArgsCode ArgsCode { get; set; } = AsInstance;

    protected static ArgsCode AsInstance => ArgsCode.Instance;
    protected static ArgsCode AsProperties => ArgsCode.Properties;
    protected static PropsCode WithTestCaseName => PropsCode.All;

    public virtual void Dispose()
    {
        ArgsCode = AsInstance;  // ✅ Auto-reset after test class
        GC.SuppressFinalize(this);
    }
}
```

**Usage:**

```csharp
public class MyTests : TestBase
{
    public MyTests()
    {
        ArgsCode = AsProperties;  // ✅ Set once for all tests
    }

    public static IEnumerable<object?[]> Args1 => Convert(source.GetData1());
    public static IEnumerable<object?[]> Args2 => Convert(source.GetData2());
    // Both use AsProperties automatically
}
```

**Specialized TestBase Classes:**

```
Portamical.TestBases.TestBase (abstract, IDisposable)
 ├── TestDataCollection.TestBase
 │    └── Convert<TTestData>() → IEnumerable<TTestData>
 └── ObjectArrayCollection.TestBase
      └── Convert<TTestData>() → IEnumerable<object?[]>
```

**Key Features:**
- ✅ Reduces boilerplate (set `ArgsCode` once)
- ✅ Auto-reset via `IDisposable`
- ✅ Inherited by all framework adapters

---

## **Design Patterns**

### **1. Template Method (Converters)**

```csharp
// Template: dedup first, then convert
private static TRow[] ToDistinctReadOnly<TTestData, TRow>(
    IEnumerable<TTestData> testDataCollection,
    Func<TTestData, TRow> convertRow)  // ← Hook: injected by caller
{
    // Fixed algorithm: HashSet dedup
    foreach (var testData in testDataCollection)
    {
        if (namedCases.Add(testData))
        {
            rows.Add(convertRow(testData));  // ← Hook called here
        }
    }
}
```

---

### **2. Strategy (ArgsCode/PropsCode)**

```csharp
// Strategy selection
public static IReadOnlyCollection<object?[]> ToDistinctReadOnly(
    IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode,           // ← Strategy 1: Instance vs. Properties
    PropsCode propsCode)         // ← Strategy 2: Which properties
=> testDataCollection.ToDistinctReadOnly(
    testData => testData.ToArgs(argsCode, propsCode));
```

---

### **3. Dependency Inversion (Assertions)**

```csharp
// High-level logic in shared layer
public static TException ThrowsDetails<TException>(
    Action attempt,
    TException expected,
    // ↓ Framework-specific assertions injected as delegates
    Func<Action, Exception?> catchException,
    Action<Type, Exception> assertIsType,
    Action<string, string?> assertEquality,
    Action<string> assertFail)
```

---

## **How Framework Adapters Use Shared Layer**

### **xUnit Adapter Example:**

```csharp
// Portamical.xUnit/Converters/CollectionConverter.cs
public static TheoryData<TTestData> ToTheoryData<TTestData>(
    this IEnumerable<TTestData> testDataCollection)
where TTestData : notnull, ITestData
=> testDataCollection.ToDistinctReadOnly().Convert(  // ✅ Uses shared converter
    initDataProvider: testData => new TheoryData<TTestData>(testData),
    convertRow: (testData, _, _) => testData,
    addRow: (theoryData, testData) => theoryData.Add(testData),
    ArgsCode.Instance,
    testMethodName: null);
```

---

### **MSTest Adapter Example:**

```csharp
// Portamical.MSTest/Converters/CollectionConverter.cs
public static IReadOnlyCollection<object?[]> ToArgsWithTestCaseName<TTestData>(
    this IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode)
where TTestData : notnull, ITestData
=> testDataCollection.ToDistinctReadOnly(  // ✅ Uses shared converter
    argsCode,
    PropsCode.All);  // Includes TestCaseName
```

---

### **NUnit Adapter Example:**

```csharp
// Portamical.NUnit/Converters/CollectionConverter.cs
public static IReadOnlyCollection<TestCaseData> ToTestCaseDataCollection<TTestData>(
    this IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode,
    string? testMethodName = null)
where TTestData : notnull, ITestData
=> testDataCollection.Convert(  // ✅ Uses shared converter
    TestDataConverter.ToTestCaseData,
    argsCode,
    testMethodName);
```

---

## **Shared Layer Benefits**

| Benefit | Impact |
|---------|--------|
| **90% code reuse** | Framework adapters are thin (~100-300 LOC) |
| **Consistent deduplication** | All frameworks use same HashSet algorithm |
| **Framework-agnostic** | No direct dependencies on xUnit/MSTest/NUnit |
| **Single source of truth** | Bug fixes benefit all frameworks |
| **Testable independently** | Can unit test converters without frameworks |
| **Extensible** | Easy to add new framework adapters |

---

## **Key Trade-offs**

| Decision | ✅ Benefit | ❌ Cost | Verdict |
|----------|-----------|---------|---------|
| **Shared converters** | Code reuse, consistency | Extra abstraction layer | ✅ Essential |
| **Delegate injection** | Framework independence | Verbose call sites | ✅ Elegant |
| **Stateful TestBase** | Ergonomic API | Static coupling | ✅ Acceptable |
| **IDisposable pattern** | Auto-reset ArgsCode | Forces lifecycle awareness | ✅ Standard practice |

---

## **Code Size Comparison**

```
Portamical.Core:           8,800 LOC (generated)
Portamical (shared):       ~500 LOC (hand-written)
Portamical.xUnit:          ~100 LOC (thin adapter)
Portamical.xUnit_v3:       ~300 LOC (thin adapter)
Portamical.MSTest:         ~150 LOC (thin adapter + custom attribute)
Portamical.NUnit:          ~250 LOC (thin adapter + custom attribute)
```

**Total Framework-Specific Code:** ~800 LOC for 4 frameworks  
**Shared Layer Enables:** 90% code reuse

---

## **Extension Point: Custom Converters**

```csharp
// Implement ITestDataConverter<TTestData, TRow>
public interface ITestDataConverter<TTestData, TRow>
where TTestData : notnull, ITestData
{
    TRow ConvertRow(TTestData testData, ArgsCode argsCode, string? testMethodName);
}

// Use with shared Convert<TRow>()
public static IReadOnlyCollection<TRow> Convert<TTestData, TRow>(
    this IEnumerable<TTestData> testDataCollection,
    Func<TTestData, ArgsCode, string?, TRow> convertRow,
    ArgsCode argsCode,
    string? testMethodName)
=> testDataCollection.ToDistinctReadOnly(testData => convertRow(...));
```

---

## **Summary: Why Shared Layer Matters**

### **Without Shared Layer:**
- Each framework adapter reimplements deduplication (4× code)
- Inconsistent algorithms (bugs in some, not others)
- Assertion logic duplicated (4× maintenance)
- Hard to add new frameworks (rewrite everything)

### **With Shared Layer:**
- ✅ One deduplication algorithm (consistent, tested)
- ✅ One assertion pattern (delegate injection)
- ✅ One TestBase hierarchy (ergonomic, reusable)
- ✅ Framework adapters are 100-300 LOC (90% reuse)

---

## **Next Steps**

1. **Read:** Framework Adapters documentation (how each uses shared layer)
2. **Explore:** `Portamical/Converters/CollectionConverter.cs` (dedup implementation)
3. **Understand:** `Portamical/Assertions/PortamicalAssert.cs` (delegate pattern)
4. **Review:** `Portamical/TestBases/TestBase.cs` (stateful ArgsCode)

---

**Shared Layer Philosophy:**

> "The shared layer is the force multiplier—90% code reuse via HashSet deduplication, delegate injection, and stateful TestBase. Framework adapters are thin bridges, not reimplementations."

---
---

# **Portamical Framework Adapters Architecture**
## Thin Bridges from Universal Test Data to Framework-Native Execution

**Packages:** `Portamical.xUnit`, `Portamical.xUnit_v3`, `Portamical.MSTest`, `Portamical.NUnit`  
**Code Size:** 100-300 LOC each | **Dependencies:** Portamical (shared) + framework

---

## **What Are Framework Adapters?**

**Thin layers (100-300 LOC)** that translate Portamical's universal test data into each framework's native types and attributes.

```
Your Test Data (framework-agnostic)
        ↓
Shared Layer (deduplication, assertions)
        ↓
    ┌───┴───┬────────┬────────┐
    ↓       ↓        ↓        ↓
  xUnit  xUnit v3  MSTest   NUnit
  100    300       150      250
  LOC    LOC       LOC      LOC
```

---

## **Four Adapters, One Pattern**

| Adapter | Framework | Data Type | Attribute | Custom? | Code Size |
|---------|-----------|-----------|-----------|---------|-----------|
| **xUnit** | xUnit v2.9+ | `TheoryData<T>` | `[MemberData]` | ❌ Native | ~100 LOC |
| **xUnit v3** | xUnit v3 | `TheoryTestData<T>` | `[MemberTestData]` | ✅ Custom | ~300 LOC |
| **MSTest** | MSTest 4.x | `IEnumerable<object?[]>` | `[DynamicTestData]` | ✅ Custom | ~150 LOC |
| **NUnit** | NUnit 4.x | `TestCaseData` + `TestCaseTestData<T>` | `[TestCaseDataSource]` | ✅ Custom | ~250 LOC |

---

## **xUnit v2 Adapter**

### **Architecture**

```csharp
// Portamical.xUnit (~100 LOC)
public static TheoryData<TTestData> ToTheoryData<TTestData>(
    this IEnumerable<TTestData> testDataCollection)
where TTestData : notnull, ITestData
=> testDataCollection.ToDistinctReadOnly().Convert(  // ✅ Shared dedup
    initDataProvider: testData => new TheoryData<TTestData>(testData),
    convertRow: (testData, _, _) => testData,
    addRow: (theoryData, testData) => theoryData.Add(testData),
    ArgsCode.Instance,
    testMethodName: null);
```

### **Usage**

```csharp
using Portamical.xUnit.Converters;
using Portamical.xUnit.TestBases;

public class Tests : TestBase
{
    public static TheoryData<TestData<string>> Args => Convert(source.GetData());

    [Theory, MemberData(nameof(Args))]  // ✅ Native xUnit v2 attribute
    public void Test(TestData<string> testData) { }
}
```

**Key Features:**
- ✅ Native `[MemberData]` attribute (no customization)
- ✅ Strongly-typed `TheoryData<T>`
- ✅ Simplest adapter (100 LOC)
- ✅ Deduplication via shared `ToDistinctReadOnly()`

**Unique Value Proposition:**
> **Simplicity** - Minimal code, native xUnit v2 attributes, proven stability.

---

## **xUnit v3 Adapter**

### **Architecture**

```csharp
// Portamical.xUnit_v3 (~300 LOC)

// Custom MemberTestDataAttribute extends xUnit v3's MemberDataAttribute
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public sealed class MemberTestDataAttribute : MemberDataAttribute
{
    public MemberTestDataAttribute(string memberName) : base(memberName) { }

    public override async ValueTask<IReadOnlyCollection<ITheoryDataRow>?> GetData(
        MethodInfo testMethod,
        DisposalTracker disposalTracker)
    {
        var testMethodName = testMethod.Name;
        var theoryDataRowCollection = await base.GetData(testMethod, disposalTracker);

        if (theoryDataRowCollection is null || string.IsNullOrEmpty(testMethodName))
        {
            return theoryDataRowCollection;
        }

        // ✅ Enhance: ensure display names use testMethodName
        HashSet<ITheoryTestDataRow> ttdrCollection = new(NamedCase.Comparer);

        foreach (var item in theoryDataRowCollection)
        {
            var ttdr = (item as ITheoryTestDataRow)!;

            if (string.IsNullOrEmpty(ttdr.TestDisplayName))
            {
                ttdr = new TheoryTestDataRow(ttdr, testMethodName);  // Add method name
            }

            ttdrCollection.Add(ttdr);  // ✅ Deduplicates via NamedCase.Comparer
        }

        return ttdrCollection.CastOrToReadOnlyCollection();
    }

    protected override ITheoryDataRow ConvertDataRow(object dataRow)
    {
        if (dataRow is not ITheoryTestDataRow theoryTestDataRow)
        {
            if (dataRow is not ITestData testData)
            {
                return base.ConvertDataRow(dataRow);
            }

            // Convert ITestData to ITheoryTestDataRow
            ArgsCode argsCode = Arguments is [ArgsCode ac] ? ac : ArgsCode.Instance;
            return testData.ToTheoryTestDataRow(argsCode);
        }

        return new TheoryTestDataRow(theoryTestDataRow, null);
    }
}

// TheoryTestData<T> with built-in HashSet deduplication
public sealed class TheoryTestData<TTestData> : TheoryDataBase<ITheoryTestDataRow, TTestData>
{
    private readonly HashSet<INamedCase> _namedCase = new(NamedCase.Comparer);

    public override void Add(ITheoryTestDataRow row)
    {
        if (_namedCase.Add(row))  // ✅ Third deduplication layer
        {
            base.Add(row);
        }
    }
}

// Converter calls shared dedup first
public static TheoryTestData<TTestData> ToTheoryTestData<TTestData>(
    this IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode,
    string? testMethodName = null)
=> testDataCollection.Convert(  // ✅ First deduplication via ToDistinctReadOnly()
    initDataProvider: ttdr => ttdr.ToTheoryTestData(argsCode, testMethodName),
    convertRow: TestDataConverter.ToTheoryTestDataRow,
    addRow: TheoryTestData<TTestData>.AddRow,
    argsCode,
    testMethodName);
```

### **Usage**

```csharp
using Portamical.xUnit_v3.Attributes;  // ✅ For custom [MemberTestData]
using Portamical.xUnit_v3.Converters;
using Portamical.xUnit_v3.TestBases;

public class Tests : TestBase
{
    public static TheoryTestData<TestData<string>> Args 
        => Convert(source.GetData(), testMethodName: nameof(Test));

    [Theory, MemberTestData(nameof(Args))]  // ✅ Portamical custom attribute
    public void Test(TestData<string> testData) { }
}
```

**Key Features:**
- ✅ Custom `[MemberTestData]` extends xUnit v3's `MemberDataAttribute`
- ✅ **Triple deduplication**: `ToDistinctReadOnly()` → `TheoryTestData<T>.Add()` → `MemberTestData.GetData()`
- ✅ Enhanced display names with `testMethodName`
- ✅ `ITheoryTestDataRow` implements `INamedCase`
- ✅ Automatic conversion of `ITestData` to `ITheoryDataRow`

**Why Custom Attribute for xUnit v3?**

| Native `MemberDataAttribute` | Custom `MemberTestDataAttribute` |
|------------------------------|----------------------------------|
| Basic xUnit v3 functionality | ✅ Auto-converts `ITestData` to `ITheoryDataRow` |
| No Portamical awareness | ✅ Recognizes `ITheoryTestDataRow` |
| No deduplication | ✅ HashSet deduplication in `GetData()` |
| Generic display names | ✅ Enhanced with `testMethodName` integration |

**Triple Deduplication Layers:**

1. **Converter layer**: `ToDistinctReadOnly()` via shared `CollectionConverter`
2. **Collection layer**: `TheoryTestData<T>.Add()` with internal `HashSet<INamedCase>`
3. **Attribute layer**: `MemberTestDataAttribute.GetData()` uses `HashSet<ITheoryTestDataRow>`

**Unique Value Proposition:**
> **Maximum protection** - Triple deduplication layers ensure no duplicates slip through, plus automatic `ITestData` to `ITheoryDataRow` conversion.

---

## **MSTest Adapter**

### **Architecture**

```csharp
// Portamical.MSTest (~150 LOC)

// Custom attribute wraps MSTest's DynamicDataAttribute
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public sealed class DynamicTestDataAttribute : DynamicTestDataAttributeBase
{
    public DynamicTestDataAttribute(string sourceName) : base(sourceName) { }
}

public abstract class DynamicTestDataAttributeBase : Attribute, ITestDataSource
{
    private readonly DynamicDataAttribute _innerAttribute;  // ✅ Wraps native

    public string? GetDisplayName(MethodInfo testMethod, params object?[]? data)
    {
        string? displayName =
            data is { Length: > 0 } && data[0] is string or INamedCase ?
                NamedCase.CreateDisplayName(testMethod, data)  // ✅ Portamical display
                : null;

        return string.IsNullOrEmpty(displayName) ?
            _innerAttribute.GetDisplayName(testMethod!, data)  // Fallback
            : displayName;
    }
}

// Converter includes TestCaseName for display
public static IReadOnlyCollection<object?[]> ToArgsWithTestCaseName<TTestData>(
    this IEnumerable<TTestData> testDataCollection,
    ArgsCode argsCode)
=> testDataCollection.ToDistinctReadOnly(argsCode, PropsCode.All);  // ✅ Includes TestCaseName
```

### **Usage**

```csharp
using Portamical.MSTest.Attributes;   // ✅ For [DynamicTestData]
using Portamical.MSTest.Converters;
using Portamical.MSTest.TestBases;

[TestClass]
public class Tests : TestBase
{
    public static IEnumerable<object?[]> Args => Convert(source.GetData());

    [TestMethod, DynamicTestData(nameof(Args))]  // ✅ Portamical custom attribute
    public void Test(TestData<string> testData) { }
}
```

**Key Features:**
- ✅ Custom `[DynamicTestData]` wraps `[DynamicData]`
- ✅ Enhanced display names via `NamedCase.CreateDisplayName()`
- ✅ Recognizes `ITestData` and `INamedCase`
- ✅ All native features preserved

**Why Custom Attribute?**

| Native `[DynamicData]` | Custom `[DynamicTestData]` |
|------------------------|----------------------------|
| Basic MSTest display | ✅ Portamical "definition => result" format |
| Generic error messages | ✅ Enhanced validation |
| No ITestData awareness | ✅ Recognizes Portamical types |

**Unique Value Proposition:**
> **Enterprise integration** with Visual Studio Test Explorer plus Portamical's enhanced display names.

---

## **NUnit Adapter**

### **Architecture**

```csharp
// Portamical.NUnit (~250 LOC)

// Custom attribute wraps NUnit's TestCaseSourceAttribute
[AttributeUsage(AttributeTargets.Method, AllowMultiple = true)]
public sealed class TestCaseDataSourceAttribute : TestCaseDataSourceAttributeBase
{
    public TestCaseDataSourceAttribute(string sourceName) : base(sourceName) { }
}

public abstract class TestCaseDataSourceAttributeBase : NUnitAttribute, ITestBuilder
{
    private readonly TestCaseSourceAttribute _innerAttribute;  // ✅ Wraps native

    private static TestCaseSourceAttribute Create(...)
    {
        if (sourceType is not null)
        {
            validateSourceType(sourceType, sourceName);  // ✅ Enhanced validation
        }
        // ...creates TestCaseSourceAttribute
    }
}

// TestCaseTestData<T> EXTENDS TestCaseData (not wraps)
public sealed class TestCaseTestData<TTestData> : TestCaseData, INamedCase
where TTestData : notnull, ITestData
{
    internal TestCaseTestData(
        TTestData testData,
        ArgsCode argsCode,
        string? testMethodName)
        : base(TestCaseDataArgsFrom(testData, argsCode))  // ✅ Calls base constructor
    {
        TestCaseName = testData.TestCaseName;
        Properties.Set(PropertyNames.Description, testData.GetDefinition());
        SetHasFullNameProperty(this, testData, testMethodName, out string testName);
        
        if (testData is IReturns returns)
        {
            ExpectedResult = returns.GetExpected();  // ✅ NUnit return value assertion
        }
        
        TestName = testName;
        TypeArgs = GetTypeArgs(testData, argsCode);
    }

    public override string TestCaseName { get; init; }
}
```

### **Usage**

```csharp
using Portamical.NUnit.Attributes;    // ✅ For [TestCaseDataSource]
using Portamical.NUnit.Converters;
using Portamical.NUnit.TestBases;

[TestFixture]
public class Tests : TestBase
{
    // Standard: returns TestCaseData
    public static IReadOnlyCollection<TestCaseData> Args => Convert(source.GetData());

    [Test, TestCaseDataSource(nameof(Args))]  // ✅ Portamical custom attribute
    public void Test(TestData<string> testData) { }
    
    // Return value assertions
    public static IReadOnlyCollection<TestCaseData> ReturnsArgs 
        => Convert(source.GetReturnsData());

    [Test, TestCaseDataSource(nameof(ReturnsArgs))]
    public int TestWithReturn(string input) 
    {
        return Calculate(input);  // ✅ NUnit validates return == Expected
    }
}
```

**Key Features:**
- ✅ Custom `[TestCaseDataSource]` wraps `[TestCaseSource]`
- ✅ `TestCaseTestData<T>` **extends** `TestCaseData` (fully type-safe)
- ✅ Enhanced source validation with actionable error messages
- ✅ Automatic `.Returns()` for `TestDataReturns<T>`
- ✅ `TypeArgs` support for generic tests

**Why Custom Attribute?**

| Native `[TestCaseSource]` | Custom `[TestCaseDataSource]` |
|---------------------------|------------------------------|
| Runtime validation only | ✅ Enhanced compile-time checks |
| Generic error messages | ✅ Detailed, actionable messages |
| Basic support | ✅ Full `TestCaseTestData<T>` integration |

**Unique Value Proposition:**
> **Fully strongly-typed test data** via `TestCaseTestData<T>` extending `TestCaseData` + automatic return value assertions.

---

## **Attribute Reference (Corrected)**

| Framework | Test Attribute | Data Attribute | Type | Namespace |
|-----------|---------------|----------------|------|-----------|
| **xUnit v2** | `[Theory]` | `[MemberData(nameof(...))]` | Native | `Xunit` |
| **xUnit v3** | `[Theory]` | `[MemberTestData(nameof(...))]` | **Custom** ✅ | `Portamical.xUnit_v3.Attributes` |
| **MSTest** | `[TestMethod]` | `[DynamicTestData(nameof(...))]` | Custom | `Portamical.MSTest.Attributes` |
| **NUnit** | `[Test]` | `[TestCaseDataSource(nameof(...))]` | Custom | `Portamical.NUnit.Attributes` |

---

## **Custom Attributes Summary**

| Adapter | Custom Attribute? | Extends/Wraps | Primary Enhancement |
|---------|------------------|---------------|---------------------|
| **xUnit v2** | ❌ No | N/A (uses native) | None (native works perfectly) |
| **xUnit v3** | ✅ Yes | Extends `MemberDataAttribute` | Triple deduplication + `ITestData` conversion |
| **MSTest** | ✅ Yes | Wraps `DynamicDataAttribute` | Enhanced display names |
| **NUnit** | ✅ Yes | Wraps `TestCaseSourceAttribute` | Enhanced validation + type safety |

---

## **Code Reuse via Shared Layer**

```
Total Framework Code:   ~800 LOC (4 adapters)
Shared Layer Code:      ~500 LOC (reused by all)
───────────────────────────────────────────────
Code Reuse:             90% (800 LOC vs. 4×500=2,000 LOC without sharing)
```

**What's Shared:**
- ✅ HashSet deduplication (`ToDistinctReadOnly()`)
- ✅ Exception assertions (`PortamicalAssert.ThrowsDetails()`)
- ✅ TestBase with stateful `ArgsCode`
- ✅ Converter infrastructure

**What's Adapter-Specific:**
- Framework-native type construction (`TheoryData`, `TestCaseData`)
- Custom attributes (xUnit v3, MSTest, NUnit)
- Display name formatting (framework-specific)
- Return value handling (NUnit only)
- Deduplication layers (xUnit v3: triple, others: single)

---

## **Design Patterns**

### **1. Adapter Pattern**

```csharp
// Universal interface
IEnumerable<TestData<T>> testData

// Adapted to framework-specific
→ TheoryData<TestData<T>>         (xUnit v2)
→ TheoryTestData<TestData<T>>     (xUnit v3)
→ IEnumerable<object?[]>          (MSTest)
→ IReadOnlyCollection<TestCaseData> (NUnit)
```

### **2. Wrapper Pattern (MSTest/NUnit)**

```csharp
// Portamical custom attribute wraps native
DynamicTestDataAttribute
    └── wraps DynamicDataAttribute (MSTest)

TestCaseDataSourceAttribute
    └── wraps TestCaseSourceAttribute (NUnit)
```

### **3. Extension Pattern (xUnit v3/NUnit)**

```csharp
// xUnit v3: extends MemberDataAttribute
public sealed class MemberTestDataAttribute : MemberDataAttribute
{
    // Overrides GetData() and ConvertDataRow()
}

// NUnit: extends TestCaseData
public sealed class TestCaseTestData<TTestData> : TestCaseData, INamedCase
{
    // Adds TestCaseName, strongly-typed properties
}
```

### **4. Template Method (All Adapters)**

```csharp
// Shared: deduplicate → convert → build
testDataCollection
    .ToDistinctReadOnly()        // 1. Deduplicate (shared)
    .Convert(...)                 // 2. Convert to rows (adapter-specific)
    → build framework collection  // 3. Build (adapter-specific)
```

---

## **Why Custom Attributes?**

### **xUnit v2: No Custom Attribute Needed**

> "xUnit v2's `[MemberData]` works perfectly with `TheoryData<T>`. No customization needed."

### **xUnit v3: Custom Attribute for Enhanced Features**

> "xUnit v3's extensibility model is powerful, but custom `[MemberTestData]` adds Portamical-specific enhancements."

**Enhancements:**
- ✅ Automatic `ITestData` → `ITheoryDataRow` conversion
- ✅ HashSet deduplication in `GetData()`
- ✅ Enhanced display names with `testMethodName`
- ✅ Recognition of `ITheoryTestDataRow`

### **MSTest/NUnit: Custom Attributes for Integration**

> "MSTest and NUnit need custom attributes to enable Portamical-specific enhancements while preserving native functionality."

**Enhancements Added:**
- ✅ Automatic `NamedCase.CreateDisplayName()` integration
- ✅ Recognition of `ITestData` and `INamedCase` types
- ✅ Enhanced validation and error messages
- ✅ All native features preserved (delegates/wraps native attributes)

---

## **Adapter Selection Guide**

| Choose... | When You Need... |
|-----------|-----------------|
| **xUnit v2** | **Simplicity** - Stable, native attributes, minimal code |
| **xUnit v3** | **Maximum protection** - Triple deduplication, cutting-edge |
| **MSTest** | **Enterprise** - VS integration, enhanced display names |
| **NUnit** | **Type safety** - `TestCaseTestData<T>` + return assertions |

---

## **Summary: Adapter Value Proposition**

| Adapter | Unique Value | Custom Attribute? |
|---------|-------------|-------------------|
| **xUnit v2** | **Simplest** - 100 LOC, native attributes, proven | ❌ No |
| **xUnit v3** | **Most protected** - Triple deduplication + auto-conversion | ✅ Yes (extends) |
| **MSTest** | **Enterprise** - VS integration + enhanced display names | ✅ Yes (wraps) |
| **NUnit** | **Most typed** - `TestCaseTestData<T>` extends + return assertions | ✅ Yes (wraps) |

**Universal Value:**
- ✅ **90% code reuse** via shared layer
- ✅ **Automatic deduplication** via `ToDistinctReadOnly()`
- ✅ **Framework-native integration** (native or enhanced custom attributes)
- ✅ **100-300 LOC** per adapter (thin bridges)

---

**Adapter Philosophy:**

> "Use native attributes when they work perfectly (xUnit v2). Add custom attributes when they unlock Portamical-specific enhancements without breaking native functionality (xUnit v3, MSTest, NUnit). Always preserve full framework compatibility."

**Repository:** https://github.com/CsabaDu/Portamical

---
---