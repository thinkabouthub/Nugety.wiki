During [Module Discovery](https://github.com/thinkabouthub/NugetyCore/wiki/Module-Discovery) Nugety will probe the target Catalog for module assemblies. By calling [Load Module](https://github.com/thinkabouthub/NugetyCore/wiki/Load-Module), Nugety will then load these assemblies into the [Default Load Context](https://msdn.microsoft.com/en-us/library/dd153782(v=vs.110).aspx).

To [locate and bind](https://msdn.microsoft.com/en-us/library/aa720133.aspx) to a dependency, .NET adheres to a set of clearly defined steps. This involves [locating an assembly through codebases or probing](https://msdn.microsoft.com/en-us/library/aa720659.aspx). As the calling assembly's location is a hint for finding dependent assemblies, dependencies that exist in the same location will automatically be discovered.

# Edge cases
While in most cases the process of locating an assembly through codebases or probing is successful, there are edge cases to be considered. The additional probing capabilities of Nugety are helpful in handling these edge cases. If .NET fails to resolve the location of an assembly, Nugety can probe the Catalog for a match.

## Sample Edge case
A "real world" edge case could arise through the use of System.Configuration.ConfigurationManager and GetSection. A Configuration Section allows a complex type and its contents to be defined, which is then deserialised by the ConfigurationManager. In this scenario the complex type is defined within an assembly located with a module.

.NET will try and locate and bind to the target assembly. However, as the calling assembly's codebase does not match the  location of the target assembly and .NET does not probe the Nugety Catalog, it will fail to resolve. In this case, Nugety will then probe the Catalog in search of the assembly. 

## How to influence the Nugety probing process using AssemblyProbingModes
In the case where where .NET fails to find an assembly through codebases or probing, Nugety offers an alternative option for discovering a dependency. Nugety can increase the scope of the probing process to include the Module Catalog. The AssemblyProbingModes allow this process to be optimised by selecting one or more of the following enum values 

1. Optimistic

   Search the Nugety Catalog for a file based on target dependency name. 
   If a file is found, Nugety will then compare the file AssemblyName to the target dependency AssemblyName.
   While this option may be faster than a Pessimistic search, it's dependent on Assembly and FileName being the same.

2. Pessimistic

   Search the Nugety Catalog for a dependency based on [AssemblyName](https://msdn.microsoft.com/en-us/library/system.reflection.assemblyname(v=vs.110).aspx). 
   This option is not as efficient as a FileName search. Nugety will loop through each file comparing the file AssemblyName to the target dependency AssemblyName.

3. OptimisticRedirect

   Although the [Assembly Redirect](https://msdn.microsoft.com/en-us/library/7wd6ex19(v=vs.110).aspx) feature of the .NET Framework will redirect compile-time binding references, Nugety provides an additional option for redirection. 

   If .NET probing fails to find an assembly with a particular version, Nugety will 
   * Query the default load context for assembly using the short name. The short name does not contain Version, Culture or PublicKeyToken.
   * If Nugety searching the default load context fails to find an assembly, Nugety will then probe the Catalog using the short name. Refer to Optimistic and Pessimistic Search Modes for more details.
   
### Why use OptimisticRedirect?
The OptimisticRedirect option removes the need to configure and maintain the DependentAssembly section of the app.config file. It also allows for the optimistic discovery of a dependent assembly at run-time.

### Let's get specific
* If .NET fails to locate an assembly through codebases or probing, either the dependency is missing, or we have an edge case as discussed above. In this case, there is no correlation between the calling assembly and a Module and Nugety probing will search all Catalog modules. 

* Nugety probing will search all Catalog modules and will return the first match.

* Nugety probing will always be performed in the following order
1. Optimistic
2. Pessimistic
3. OptimisticRedirect

* By default, Nugety will apply Optimistic and Pessimistic probing.

## Sample Code
Nugety will probe the Catalog for dependencies that .NET has failed to resolve based on the configured AssemblyProbingModes.

```C#
var modules = new NugetyCatalog()
	.Options.SetAssemblySearchMode(AssemblyProbingModes.Optimistic| AssemblyProbingModes.Pessimistic | AssemblyProbingModes.OptimisticRedirect)
	.FromDirectory()
	.GetModules<IModuleInitializer>().Load();
```