During [Module Discovery](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Discovery) Nugety will probe the target Catalog for module assemblies. By calling [Load Module](https://github.com/thinkabouthub/NugetyCore/wiki/Load-Module), Nugety will then load these assemblies into the [Default Load Context](https://msdn.microsoft.com/en-us/library/dd153782(v=vs.110).aspx).

To [locate and bind](https://msdn.microsoft.com/en-us/library/aa720133.aspx) to a dependency, .NET adheres to a set of clearly defined steps. This involves [locating an assembly through codebases or probing](https://msdn.microsoft.com/en-us/library/aa720659.aspx). As the calling assembly's location is a hint about where to find dependent assemblies, dependencies that exist in the same location will automatically be discovered.

# Edge cases
While in most cases the process of locating an assembly through codebases or probing is successful, there are edge cases to be considered. The additional probing capabilities of Nugety are helpful in handling these edge cases. If .NET fails to resolve the location of an assembly, Nugety can probe the Catalog for a match.

## Sample Edge case


## Sample Code
By default, Nugety will probe the Catalog for dependencies that .NET has failed to resolve. However, this behaviour can be explicitly set or overridden using the **ProbeCatalogForDependency** property.

```C#
var modules = new NugetyCatalog()
	.Options.SetProbeCatalogForDependency(true)
	.FromDirectory()
	.GetModules<IModuleInitializer>().Load();
```