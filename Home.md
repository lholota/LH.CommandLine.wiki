# About
The LH.CommandLine library contains a toolset which can help you build complex command line applications. Ever used git, kubectl or other app with a long list of commands it supported? This point of this library is to make development of such applications simpler and a lot quicker.

# Installation
Just install the nuget package [LH.CommandLine](http://www.nuget.org/LH.CommandLine) using the client of your choice:

**Powershell**
```Powershell
Install-Package LH.CommandLine
```
**.NET CLI**
```bat
dotnet add package LH.CommandLine
```
**Paket CLI**
```bat
paket add LH.CommandLine
```

## Quickstart
In this and the following sections, you can find examples of how to use the library. If you want to see the fulle source code of the whole application, take a look into the [examples](https://github.com/lholota/LH.CommandLine/tree/master/examples) directory.

```csharp
public class MyCommand : ICommand
{
   public void Execute()
   {
      Console.WriteLine("Hello, world");
   }
}

static void Main(string[] args)
{
   CommandLineApplication
      .WithRootCommand<MyCommand>()
      .Run(arg);
}
```

If you now run your application with ```dotnet <your-project-name>.dll```, you should see the Hello, world in the console output. There's more though :wink: There are some commands which are built-in:
- **Version** - this command writes the version of the executing assembly into the output. This command can be executed using ```dotnet <your-project-name>.dll version```, if you would like to change the behavior of this command, see the [Customizing Version Command](#customizing-version-command) section
- **Help** - when you execute the application using ```dotnet <your-project-name>.dll help``` or you specify invalid command or options, the help text will be written to the output. You can find more about the help and how to customize it in the [Help page](https://github.com/lholota/LH.CommandLine/wiki/Help).

## Commands
Commands are the most basic building blocks. These classes containing the logic that will be executed, they implement either ```ICommand``` or ```ICommand<TOptions>``` or their async versions as described in the next section. The commands must have a public parameterless constructor (or you can provide a [custom factory](https://github.com/lholota/LH.CommandLine/wiki#providing-a-custom-factory) or use [dependency injection](https://github.com/lholota/LH.CommandLine/wiki#dependency-injection)).

### Async Commands
In addition to having the ICommand and ICommand<TArgs>, there are also [IAsyncCommand](...) and [IAsyncCommand<TArgs>](...). The difference is that instead of the execute method, it has ExecuteAsync method which returns a _System.Threading.Tasks.Task_.

```csharp
public class MyCommand : IAsyncCommand<MyArgs>
{
   public async Task ExecuteAsync(MyArgs args)
   {
      await MyAsyncCall().ConfigureAwait(false);
   }
}
```

## Command Options
If you are creating a real world application, chances are you will need to pass some values to the command. Let's update the example from above and add them:

```csharp
public class MyArgs
{
   [Option('n', "name")]
   public string Name { get; set; }
}

public class MyCommand : ICommand<MyArgs>
{
   public void Execute(MyArgs args)
   {
      Console.WriteLine("Hello, {0}", args.Name);
   }
}

static void Main(string[] args)
{
   CommandLineApplication
      .WithRootCommand<MyArgs, MyCommand>("my")
      .Run(args);
}
```

Now we run the application and pass the name using ```dotnet <your-project-name>.dll my --name "John Doe"``` or ```dotnet <your-project-name>.dll my -n "John Doe"```.

### Options construction
The library supports several methods of creating an instance of the options and assigning value to it:
- public constructor with a parameter for each option property named exactly the same as the property (case can obviously differ). The properties do not need to have a public setter, this way you can create an immutable options object.
- public parameterless constructor, all option properties have a public setter.
- [dependency injection](https://TODO) where the instance will be created using the container.
- provide a [custom factory](https://TODO) where you create the instance using your own logic.

### Supported types
The properties in the option class can be virtually of any value. Some are supported out of the box, if the type you need is not listed in the table below, you will just need to provide a value parser.

| Type | Notes |
|------|------|
| bool | |
| string | |
| Enum | Any enumeration, both name and the numeric value are supported |
| short, int, long, decimal, float, double | Parsing is implemented using built-in logic (e.g. int.Parse) which uses the current culture to define the character for decimal or thousand separators. If you want different behaviour, you either need to see the CurrentCulture or provide your own value parser. |
| T[], <br />List\<T\>, IList\<T\>, IReadOnlyList\<T\>, <br />Collection\<T\>, ICollection\<T\>, IReadOnlyCollection\<T\>,<br />IEnumerable\<T\> | The collections are supported out of the box. If you need to define a collection with not supported item type, provide the value parser, it will be used to parse the individual items. |
| byte[] | Array of bytes has a special behaviour since we don't usually need to care about the individual bytes but the array as a whole. There are multiple ways to enter the array of bytes, so in this case you will need to provide a value parser. There are two value parsers built-in: [Base64ByteArrayParser](https://TODO) and [HexByteArrayParser](https://TODO) |

### Value parsers
If you need to create an option property of an unsupported type or you want to parse the value using your own logic, you can do this by adding the [ValueParserAttribute](https://TODO) as shown below.

```csharp
public class MyIntParser : IValueParser<int>
{
   public int Parse(string rawValue)
   {
      return int.Parse(rawValue) + 1;
   }
}

public class MyArgs
{
   [Option('n', "number")]
   [ValueParser(typeof(MyIntParser))]
   public int Number { get; set; }
}
```
When writing a custom value parser, please keep in mind:
- There's no need to catch exceptions, the library will do this for you
- The value parser must have a public parameterless constructor (unless you are using [Dependency injection](https://TODO) or a [custom factory](https://TODO))

### Options, Arguments and Switches

There are more ways how to get the values user enters into the properties of your Args class:
- **Options** - these take a short name and/or a long name:
```csharp
public class MyArgs
{
   [Option('n', "name")]
   public string Name { get; set; }
}
```
The user then enters the value by using ```--name <value>``` or ```-n <value>```
- **Arguments** - These are positional arguments, and you have to specify its index. This is usually aimed for more frequent commands or for more advanced users. There are a couple of restrictions if you decide to use positional arguments:
  - There must be an argument with index 0
  - The indices must be continuous (e.g. 0,1,2,3,...).

```csharp
public class MyArgs
{
   [Argument(0)]
   public string Name { get; set; }
}
```
The user can then execute the command with ```dotnet <your-project-name>.dll command "John Doe"```

- **Switches** - These set a specific constant value to the property. They can be used for example for boolean properties where the switch sets it to true, otherwise it has its default value false, but they work with any data type.
```csharp
public class MyArgs
{
   [Switch("set-flag", true)]
   public bool MyBoolProperty { get; set; }

   [Switch("verbose", LogLevel.Verbose)]
   public LogLevel MyEnumProperty { get; set; }
}
```
The user can then execute the command with ```dotnet <your-project-name>.dll command --set-flag``` to set MyBoolProperty to true or The user can then execute the command with ```dotnet <your-project-name>.dll command --verbose``` to set the MyEnumProperty to LogLevel.Verbose.

Option, Argument and Switch can be combined and can even all be used on the same property. Just keep in mind it should still be understandable for the user and that **the value can be set to each property only once** (otherwise the library wouldn't know which value is the right one).

### Validating Options
The options can also be automatically validated. The library uses the validation attributes located in the ```System.ComponentModel.DataAnnotations``` namespace (these are the same attributes ASP.NET Core uses to validate models).

```csharp
public class MyArgs
{
   [Required]
   [RegularExpression("[a-zA-Z]+, [a-zA-Z]+")]
   [Option('n', "name")]
   public string Name { get; set; }
}
```

This will validate that the value was supplied in the command line arguments and that it matches the regular expression. The benefit is that you don't have to worry about the validation in your logic. If the options validation fails, your command is never executed. The application will display the help for the command and return a [non-zero status code](https://github.com/lholota/LH.CommandLine/wiki/Status-codes).

## Nesting/structuring commands
If you are writing an application with many commands, chances are you will want to nest them into a tree-like structure. It is the approach used for example by Azure CLI, AWS CLI or Kubectl where you can enter a command like this ```aws dynamodb list-tables ...parameters...```. 

```csharp
static void Main(string[] args)
{
   CommandLineApplication
      .WithRootCommandGroup(rootGroup => {
          rootGroup.AddCommandGroup("group", group => {
             group.AddCommand<SomeCommand>("cmd1");
             group.AddCommand<SomeCommand>("cmd2");
          });

          rootGroup.AddCommand<SomeCommand>("cmd3", cmd3 => {
              cmd3.AddCommand<SomeOtherCommand>("deep-cmd")
          });
      })
      .Run(args);
}
```

Now we can execute the commands with:
- ```dotnet <your-project-name>.dll group cmd1```
- ```dotnet <your-project-name>.dll group cmd2```
- ```dotnet <your-project-name>.dll cmd3```
- ```dotnet <your-project-name>.dll cmd3 deep-cmd```

What happens if the user tries to execute the command groups (e.g. ```dotnet <your-project-name>.dll group```)? In this case the library will show the help text for the command group. It is essentially an alias for ```dotnet <your-project-name>.dll group help```.

### WithRootCommand vs WithRootCommandGroup
As you have probably noticed, most of the examples start with ```CommandLineApplication.WithRootCommand<T>(...)``` or ```CommandLineApplication.WithRootCommandGroup(...)```. As previously mentioned, adding commands and groups creates a tree-like structure. With these method you simply choose if the root of this tree is a group or a command (i.e. what happens when the user runs ```dotnet <your-project-name>.dll```.

## Error handling

### Exceptions
There are two ways the CommandLineApplication handles exceptions throw from the commands, you can choose the way by the method you execute the application:
- Using the ```Run(string[])``` method as shown in the examples above. This way the CommandLineApplication will catch any exception your command might throw, write them to the error output and return **status code 100**.
- Using the ```RunOrThrow(string[])``` method, this this case the exceptions thrown by the commands will bubble up and it's up to you to handle them as you need.

### User input errors
The CommandLineApplication also handles the use cases when the user enters invalid input. When the input is invalid, the point is to show the user as specific help as possible so that they can fix the input. So what could go wrong?
- The user enters a command which doesn't exist, in this case:
  - Help will be written into the standard output - help with the list of the commands available either in the whole application or in last [Command group](wiki#command-groups) which was correct,
  - **status code 1** will be returned.
- The user enters a correct command name, but provides invalid parameters, in this case:
  - Help for the command will be written into the standard output
  - **Status code 2** will be returned

## Custom options and value parsers factory
If you would like the commands, parsers and other objects to be instantiated using a different logic, it is possible. 

### Providing a custom factory
If the constraints for commands, options or value parsers don't find your needs, you can provide your own factory. This is done by implementing the ```IParserFactory```, ```IOptionsFactory``` and/or ```ICommandFactory``` interface and passing the factory when you configure the application:

```csharp
public class MyParserFactory : IParserFactory
{
   public override T CreateValueParser<T>()
   {
       // Your logic here
   }
}

public class MyCommandFactory : ICommandFactory
{
   public override T CreateCommand<T>()
   {
       // Your logic here
   }
}

public class MyOptionsFactory : IOptionsFactory
{
   public override T CreateOptions<T>()
   {
       // Your logic here
   }
}

static void Main(string[] args)
{
   CommandLineApplication
      .WithRootCommand<IMyCommand>()
      .WithOptionsFactory(new MyOptionsFactory())
      .WithCommandFactory(new MyCommandFactory())
      .WithParserFactory(new MyParserFactory())
      .Run(args);
}
```

### Dependency injection
Another option is to use dependency injection. If you are using the .NET Core dependency injection framework, the factory has been created for you, you just need to use it. First, you need to add the [LH.CommandLine.DepenendencyInjection nuget package](https://www.nuget.org/packages/LH.CommandLine.DependencyInjection) and pass the ```DependencyInjectionFactory``` as shown below.

```csharp
static void Main(string[] args)
{
   var services = new ServiceCollection();
   services.AddSingleton<IMyService, MyService>();
   services.AddTransient<IMyCommand, MyCommand>();

   CommandLineApplication
       .WithRootCommand<IMyCommand>()
       .WithDependencyInjection(services)
       .Run(args);
}
```

In this case you can also register commands with interfaces, the real implementation will be resolved by the container.

## Customizing Version Command
By default the version command writes the name and the version of the executing assembly into the output. If you want to replace this logic with your own, simply add a command with name "version".

```csharp
static void Main(string[] args)
{
   CommandLineApplication
      .WithRootCommand<MyCommand>(root => {
         root.AddCommand<MyVersionCommand>("version");
      })
      .Run(args);
}
```

## Customizing help
By default, the library generates help so it can give the user a hint in case they enter invalid parameters. To improve the help, you can supply the description for the Commands, Command groups and parameters. If you are building a large application with many commands and you would like to include the examples of usage, I recommend replacing the default help.

### Adding description
```csharp
public class MyArgs
{
   [Option('n', "name")]
   [Description("The name of the person you want to display on the screen.")]
   public string Name { get; set; }
}

[Description("My magical command which solves all the problems in the world.")]
public class MyCommand : ICommand<MyArgs>
{
   public void Execute(MyArgs args)
   {
      Console.WriteLine("Hello, {0}", args.Name);
   }
}

static void Main(string[] args)
{
   CommandLineApplication
      .WithRootCommandGroup(group => {
          group.WithDescription("This group contains a lot of commands");
          group.AddCommand<MyCommand>("cmd");
      })
      .Run(args);
}
```

### Using custom help
As you can see in the previous example, the description is tightly tied to the class with the options or the command. This is not ideal as the library is on purpose structured to support reuse - e.g. you can use the same class with options for two different commands. In this case you might want to add a different description for the options. Professional command line apps also usually come with an extensive help which includes examples of usage, long description of each option etc. The good news is that the library has support for this, the bad news is that you are going to have to write it yourself.

```csharp
static void Main(string[] args)
{
   CommandLineApplication
      .WithRootCommandGroup(root => {
          root.WithHelp(MyHelpConstants.HelpText);

          root.AddCommand<MyCommand>("cmd1", cfg => 
             cfg.WithHelp(() => "Text of the help")
          );

          root.AddCommand<MyCommand>("cmd2", cfg => 
             cfg.WithHelpFromEmbeddedResource("name.of.my.file.txt")
          );
      })
      .Run(args);
}
```

As shown in the example above, there are several options how to provider the help text:
- ```WithHelp(string)``` - if you have the help as a simple string
- ```WithHelp(Func<string>)``` - if you want to build the help dynamically using your own logic
- ```WithHelpFromEmbeddedResource(string)``` - if you want to write the help into a text file you embed into the assembly, just provide the name of the resource, the library will take care of loading it