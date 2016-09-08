#Some Use Cases for adopting Nugety#

##Distributed Development Team##
By definition, Distributed Development is difficult due to the ‘tyranny of distance’. In fact, in the early days of Agile adoption, some purists believed that Agility and Distributed Development could not coexist.

Outsourcing of software development and distributed development teams is now common place. In such an environment, **Separation of Concerns** via **Modular Architecture** can assist in overcoming many of the [challenges and risk faced in distributed development](https://www.thoughtworks.com/insights/blog/challenges-faced-distributed-development).
  
##Loosely Coupled Design##
**Modular Architecture** and **"Microservices"** - yet another new term on the crowded streets of software architecture, are two solutions to this design challenge, yet are not mutually exclusive. In the "real world", Microservices can often introduce a whole set of new challenges around scaling and manageability. In addition, the suite of services you choose to make available within a single process and how these services are grouped will usually benefit from Nugety and a Modular design. 

[NugetyCore](https://github.com/thinkabouthub/NugetyCore) will load each [Module Initializer](https://github.com/thinkabouthub/Nugety/wiki/Module-Initializer) assembly and their dependencies via a module specific [Assembly Load Context](https://github.com/thinkabouthub/Nugety/wiki/Assembly-Load-Context). This will help in the Separation of Concerns and in minimising any leakage between modules.

##Sacrificial Architecture##
[Sacrificial Architecture](http://martinfowler.com/bliki/SacrificialArchitecture.html) as described by Martin Fowler
>So what does it mean to deliberately choose a sacrificial architecture? Essentially it means accepting now that in a few years time you'll (hopefully) need to throw away what you're currently building. This can mean accepting limits to the cross-functional needs of what you're putting together. It can mean thinking now about things that can make it easier to replace when the time comes - software designers rarely think about how to design their creation to support its graceful replacement. It also means recognizing that software that's thrown away in a relatively short time can still deliver plenty of value.

Modular design is a tried, tested and proven approach for reducing cross-cutting concerns across a solution. With Nugety you can ensure the design of your application is sensitive to the graceful replacement of its parts as required.

##Planned Architecture can support Agile Development##
As described by [Martin Fowler](http://martinfowler.com/bliki/EvolutionarySOA.html), **Evolutionary design**, in contrast to **Planned Design** is an essential aspect of **agile methods**. One of the key foundations of agile methods is the desire to handle, indeed welcome, change.

> Planned design works out the design of software and it's functionality in one phase and builds (programs) it in a subsequent phase. In this case changing the design is hard once you've begun construction. Evolutionary design assumes regular change of the design even once you've done significant programming.

Nugety can facilitate **Agile Development** by assuming the principals of **Sacrificial Architecture**. It allows modules to be created quickly and in isolation from the common code-base. With Nugety, a module can be easily modified or even replaced with minimal or no impact on other modules.

##Testing, Maintenance, and Support##
In today's world of shorter development cycles, decreased budgets and more complex products, testing is more important than ever. With Modular design testing can sometimes begin sooner in the development cycle. With each Module loaded using their own [Assembly Load Context](https://github.com/thinkabouthub/Nugety/wiki/Assembly-Load-Context), greater isolation and less leaking between assemblies can be achieved. As a result, testing also becomes more reliable and potentially less complicated.

The ability for maintenance and support to add or remove Modules without having to re-compile or reconfigure the application cannot be underestimated. Whether it be to temporarily inject maintenance assets into a process or help isolate the cause of an issue, Nugety can help cut the time and cost associated with supporting your next application.
