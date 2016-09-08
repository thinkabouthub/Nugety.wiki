#.NET Core#

As anyone attempting to create a useful plug-in\modular architecture with [.NET Framework](https://msdn.microsoft.com/en-us/library/dd153782(v=vs.110).aspx) would quickly discover, within an application domain, assemblies can be loaded into only one of three contexts, or alternatively they can be loaded without context.

.NET Core has done away with the concept of an application domain and provides the ability to impose greater isolation of assemblies or groups of assemblies as we are not limited to the `default`, `load-from` or `reflection-only` context. Furthermore, we gain greater control over the fusion path used to discover our assemblies. 

It is these differences that have made a concept such as Nugety possible without having to compromise on the fundamental vision, design and outcome.





#.NET Framework#


##Compromises##