Наиболее сложно понять что такое .NET и какое место в нем занимает C#. .NET - это огромная инфраструктура из множества технологий, охватывающая различные области IT, включающая в себя фреймворки для разработки приложений различных типов для различных устройств, инструменты для CI/CD и несколько поддерживаемых языков программирования (основным из которых является C#). Очевидно, что эта платформа имеет ряд проблем (наиболее яркая из них - различные ее ипостаси: .NET Framework, .NET Core, .NET Standard, Mono, .NET 5 (будущая версия)), но радует то, что Microsoft активно ее поддерживает и пытается эти проблемы решить.

* [CLR via C# by Jeffry Richter](https://drive.google.com/file/d/1AZ2IpksCD01DY2mfFsNTL2_36QQtOqBz/view?usp=drivesdk) - «Библия» .NET-разработчика
* [Pro C# by Andrew Troelsen](https://drive.google.com/file/d/1W6_j2xqE3ueGVs8hXlQQ7OPQ2TCFPbI3/view?usp=drivesdk) - imho лучшая книга по C#
* [Pro ASP.NET Core MVC 2 by Adam Freeman](https://drive.google.com/file/d/1_XPNGMdog0M9njJcwmlREP9p2BtL_9OE/view?usp=drivesdk) - одна из лучших начальных книг по ASP.NET Core - фреймворку для создания веб приложений

## [Entity Framework Core (ORM)](https://metanit.com/sharp/entityframeworkcore/)

[ORM - Object-Relational Mapper](https://en.wikipedia.org/wiki/Object-relational_mapping) - вспомогательный инструмент разработчиков, который сопоставляет сущности в рамках ЯП и сущности в рамках БД, формируя некоторую промежуточную виртуальную базу. Различных инструментов этого типа много, но в рамках C#/.NET основным является EF Core.

Смысл с том, что мы можем либо описать БД на языке программирования, а потом ее сгенерировать, либо взять существующую базу и из нее сгенерировать код, а затем в рамках нашей программы работать с сущностями языка. Эта технология в C# очень хорошо работает совместно с [LINQ](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/).

* [Generating a model from an existing database](https://www.learnentityframeworkcore.com/walkthroughs/existing-database)

## Прочие полезные ссылки

* [Generating realistic fake data in .NET using Bogus](https://www.youtube.com/watch?v=T9pwE1GAr_U&t) - [Bogus package](https://www.nuget.org/packages/Bogus/)
* [Getting started with Mocking using Moq in .NET (Core, Framework, Standard)](https://www.youtube.com/watch?v=9ZvDBSQa_so&t) - [Moq package](https://www.nuget.org/packages/Moq/)
* [How to add clean Retrying in .NET Core using Polly](https://www.youtube.com/watch?v=yXzn6HxTufM&t) - [Polly package](https://www.nuget.org/packages/Polly/)