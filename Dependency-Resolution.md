During [Module Discovery](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Discovery) Nugety will probe the target Catalog for module assemblies. By calling [Load Module](https://github.com/thinkabouthub/NugetyCore/wiki/Load-Module), Nugety will then load these assemblies into the [Default Load Context](https://msdn.microsoft.com/en-us/library/dd153782(v=vs.110).aspx).

To [locate and bind](https://msdn.microsoft.com/en-us/library/aa720133.aspx) to a dependency, .NET adheres to a set of clearly defined steps. This involves [locating an assembly through codebases or probing](https://msdn.microsoft.com/en-us/library/aa720659.aspx). As the calling assembly's location is a hint for finding dependent assemblies, dependencies that exist in the same location will automatically be discovered.

# Edge cases
While in most cases the process of locating an assembly through codebases or probing is successful, there are edge cases to be considered. The additional probing capabilities of Nugety are helpful in handling these edge cases. If .NET fails to resolve the location of an assembly, Nugety can probe the Catalog for a match.

## Sample Edge case
A "real world" edge case could arise through the use of System.Configuration.ConfigurationManager and GetSection. A Configuration Section allows a complex type and its contents to be defined, which is then deserialised by the ConfigurationManager. In this scenario the complex type is defined within an assembly located with a module.

.NET will try and locate and bind to the target assembly. However, as the calling assembly's codebase does not match the  location of the target assembly and .NET does not probe the Nugety Catalog, it will fail to resolve. In this case, Nugety will then probe the Catalog in search of the assembly. 

## How to influence the Nugety probing process using AssemblySearchModes
In the case where where .NET fails to find an assembly through codebases or probing, Nugety offers an alternative option for discovering a dependency. Nugety can increase the scope of the probing process to include the Module Catalog. The AssemblySearchModes allow this process to be optimised by selecting one or more of the following enum values

1. SearchCatalog

   Enable or disable probing of the Nugety Catalog. If SearchCatalog is not selected, 
   then all other AssemblySearchModes will be ignored. 

2. FileName 

   Search the Nugety Catalog for an Assembly based on FileName. 
   While this option is faster than an AssemblyName search, it's dependent on Assembly and FileName being the same.

3. AssemblyName

   Search the Nugety Catalog for a dependency based on [AssemblyName](https://msdn.microsoft.com/en-us/library/system.reflection.assemblyname(v=vs.110).aspx). 
   This option is not as efficient as a FileName search. As Nugety loops through each assembly located in the catalog, it must initialise an AssemblyName to compare with the target dependency.

4. OptimisticRedirect


As there is no correlation between the calling assembly and a Module, Nugety will search all modules for a match based on AssemblyName. In this scenario, if the target assembly with the same unique identity is bundled with more than one module, Nugety will return the first one found.

## Sample Code
By default, Nugety will probe the Catalog for dependencies that .NET has failed to resolve. However, this behaviour can be explicitly set or overridden using the **ProbeCatalogForDependency** property.

```C#
var modules = new NugetyCatalog()
	.Options.SetAssemblySearchMode(AssemblySearchModes.SearchCatalog | AssemblySearchModes.AssemblyName | AssemblySearchModes.FileName)
	.FromDirectory()
	.GetModules<IModuleInitializer>().Load();
```