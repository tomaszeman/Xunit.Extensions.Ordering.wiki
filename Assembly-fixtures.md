## AssemblyFixture
Assembly fixtures are instantiated ones per test run. Assembly fixtures fully support `IAsyncLifetime` interface, injection of `IMessageSink`.
There are two ways how register fixtures - using `AssemblyFixture` attribute at assembly level or by using `IAssemblyFixture<TFixture>` interface at test class level.
You can mix both approaches but I strongly recommend `IAssemblyFixture<TFixture>` interface way.
### Basic usage
#### Using AssemblyFixture attribute
```csharp
[assembly: AssemblyFixture(typeof(AssFixture1))]
[assembly: AssemblyFixture(typeof(AssFixture2), typeof(AssFixture3))]
```
```csharp
public class TC
{
	private readonly AssemblyFixture1 _fixture;

	public TC(AssemblyFixture1 fixture)
	{
		_fixture = fixture;
	}
}
```
#### Using `IAssemblyFixture<TFixture>`
```csharp
public class TC : 
	IAssemblyFixture<AssemblyFixture1>,
	IAssemblyFixture<AssemblyFixture2>
{
	private readonly AssemblyFixture1 _fixture1;
	private readonly AssemblyFixture2 _fixture2;

	public TC(AssemblyFixture1 fixture1, AssemblyFixture2 fixture2)
	{
		_fixture1 = fixture1;
		_fixture2 = fixture2;
	}
}
```
### Multiple assembly fixtures
```csharp
public class TC
{
	private readonly AssemblyFixture1 _fixture1;
	private readonly AssemblyFixture2 _fixture2;
	private readonly ITestOutputHelper _output;

	public TC(AssemblyFixture1 fixture1, ITestOutputHelper output, AssemblyFixture2 fixture2)
	{
		_fixture1 = fixture1;
		_fixture2 = fixture2;
		_output = output;
	}
}
```
### IAsyncLifetime
```csharp
public class AssemblyFixture : IAsyncLifetime
{
	public IMessageSink MesssageSink { get; }
	public bool Initialized { get; private set; } = false;

	public AssemblyFixture(IMessageSink messsageSink)
	{
		MesssageSink = messsageSink;
	}

	public async Task InitializeAsync()
	{
		await Task.Run(() => { Initialized = true; });
	}

	public async Task DisposeAsync()
	{
		await Task.Run(
			() => MesssageSink.OnMessage(
				new DiagnosticMessage("Disposed async.")));
	}
}
```
### Notes about AssemblyFixture 
I cannot split this functionality into two packages bcs. I need own TestFramework for ordering puposes. AssemblyFixtures are often used side by side with ordering. 

*Kick started by [Xunit example](https://github.com/xunit/samples.xunit/tree/master/AssemblyFixtureExample) by Brad Wilson. I've presered his original comments where it was applicable.*
