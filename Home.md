Xunit.Extensions.Ordering adds full support for ordering at all levels - **test collections**, **test classes** and **test cases** to Xunit.The common scenario where ordering is useful is integration testing.

Extension provides full-featured **AssemblyFixture** implementation with same functionality as class and collection fixtures (including IMessageSink injection, support for IAsyncLifetime). 

**Supports:** *.NET Core 1.x, .NET Core 2.x.* and *.NET 4.5.2+*

**Nuget:** https://www.nuget.org/packages/Xunit.Extensions.Ordering/

## Table of contents

1. [Test cases ordering](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering)
   1. [Setup ordering](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#setup-ordering)
   2. [Ordering classes and cases](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#ordering-classes-and-cases)
   3. [Ordering classes in collection](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#ordering-classes-in-collection)
   4. [Ordering collections](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#ordering-collections)
   5. [Mixing test classes with and without explicit collection assignement](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#mixing-test-classes-with-and-without-explicit-collection-assignement)
   6. [Checking continuity and duplicates](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#checking-continuity-and-duplicates)
   7. [Notes](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#notes)
2. [AssemblyFixture](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Assembly-fixtures)
   1. [Setup Fixture](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#setup-fixture)
   2. [Basic usage](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#basic-usage)
   3. [Multiple assembly fixtures](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#multiple-assembly-fixtures)
   4. [IAsyncLifetime](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#iasynclifetime)
   5. [Notes about AssemblyFixture implementation](https://github.com/tomaszeman/Xunit.Extensions.Ordering/wiki/Test-cases-ordering#notes-about-assemblyfixture)