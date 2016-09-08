#.NET Core#

As anyone attempting to create a useful plug-in\modular architecture with [.NET Framework](https://msdn.microsoft.com/en-us/library/dd153782(v=vs.110).aspx) would quickly discover, within an application domain, assemblies can be loaded into only one of three contexts, or alternatively they can be loaded without context.

.NET Core has done away with the concept of an application domain and provides the ability to impose greater isolation of assemblies or groups of assemblies as we are not limited to the `default`, `load-from` or `reflection-only` context. Furthermore, we gain greater control over the probing path used to discover our assemblies. 

With the application domain gone and greater control over how and when a load context is used, the need for [Strong-Named assemblies](https://msdn.microsoft.com/en-us/library/wd40t7ad(v=vs.110).aspx) has also dissipated. We can now load a module assembly and its dependencies into a single, isolated load context. We can also ensure that the module assembly and its dependencies are loaded from the same location. The only time an assembly is shared between load contexts is when it exists in the [default load context](https://github.com/dotnet/corefx/blob/c063408071cda62b76f9fe46412d67a62e5017ea/src/System.Runtime.Loader/ref/System.Runtime.Loader.cs). This will usually be the case if the assembly is located in the default assembly probing path i.e. the bin directory.

It is these differences that have made a concept such as Nugety possible without having to compromise on the fundamental vision or design for a module loader.

#.NET Framework#
While the benefits of Nugety are best realised when targeting netstandard or .NET Core\ASP.NET Core, [Nugety](https://github.com/thinkabouthub/Nugety) can still be used with the .NET Framework. Of course when using Nugety with the .NET Framework, you will be limited by the [restrictions](https://msdn.microsoft.com/en-us/library/dd153782(v=vs.110).aspx) imposed by having an application domain and just three assembly load contexts.

This should not be a reason for not using Nugety, however, the theoretical compromises and limitations should not be ignored. 

##Compromises##
###Strong-Named assemblies###
In some cases [Strong-Named assemblies](https://msdn.microsoft.com/en-us/library/wd40t7ad(v=vs.110).aspx) will be necessary. However, using Strong-Named assemblies will also eliminate many of the issues which arise from using multiple versions of the same assembly.

###These are not the assemblies you are looking for###
Be mindful that all assemblies for all modules are loaded into the same Assembly Context using [Assembly.LoadFrom](https://msdn.microsoft.com/en-us/library/1009fa28(v=vs.110).aspx). As a result, there may be leaking between modules. By this I mean DependencyA used by ModuleX may have in fact been loaded from the same directory containing ModuleY. This is because ModuleY also references DependencyA and ModuleY was loaded before ModuleX.
