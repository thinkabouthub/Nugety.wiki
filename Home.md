# Nugety for .NET Framework

Nugety for Microsoft .NET provides support for the **Modular Composition** of both Web and Native applications. It employs a Provider Model for the discovery of modules which are then loaded into the [Assembly Load Context](https://github.com/thinkabouthub/Nugety/wiki/Assembly-Load-Context). Nugety is best suited to ASP.NET Core or any application which employs an IoC container such as [Autofac](https://autofac.org), [Castle](http://www.castleproject.org/container/index.html), [Spring.Net](http://www.springframework.net/) or [Unity](http://unity.codeplex.com/). An IoC container will allow the modules to interact while still maintaining the all important **Seperation of Concerns**.
 
## Build Status
![MyGet publish status](https://www.myget.org/BuildSource/Badge/nugety?identifier=751a41fc-bba0-4db0-951c-2633cb3ae9c0)

# Why use Nugety?

This question is best answered by the likes of **Martin Fowler** in his blog post [Sacrificial Architecture](http://martinfowler.com/bliki/SacrificialArchitecture.html). The most effective way of adhering to the principal of Sacrificial Architecture is through Modular Architecture. Modular architecture encourages the logical and physical Separation of Concerns allowing functionality to be easily upgraded or replaced.

In comparison to monolithic composition of components and assemblies which is arguably an anti-pattern, Modular design is now actively encouraged by Microsoft and is a fundamental principal of ASP.NET Core. 

Nugety allows all related aspects of a feature, including Services, Components and Static Files to be registered with the host application. [NugetyCore](https://github.com/thinkabouthub/NugetyCore) will load each [Module Initializer](https://github.com/thinkabouthub/Nugety/wiki/Module-Initializer) assembly and any dependencies via a module specific [Assembly Load Context](https://github.com/thinkabouthub/Nugety/wiki/Assembly-Load-Context). This will help in the Separation of Concerns and in minimising any leakage between modules.

# So what now?

## How about some [Use Cases](https://github.com/thinkabouthub/Nugety/wiki/use-cases/) for Nugety?

## How do I [Get Started](https://github.com/thinkabouthub/Nugety/wiki/getting-started/) with Nugety?

## Where can I find latest [NuGet packages](https://www.myget.org/feed/Packages/nugety) for Nugety?
