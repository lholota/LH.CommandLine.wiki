# What can it do?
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

# Quickstarts
Below are code snippets of the important parts of the command line application. If you want to see the source code of the whole application, take a look into the [Quickstarts](https://github.com/lholota/LH.CommandLine/tree/master/quickstarts) directory.

## Simple app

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
   var commandLineApp = new CommandLineApplication();
   commandLineApp.AddCommand<MyCommand>("my");
   commandLineApp.Run(args);
}
```

If you now run your application with ```dotnet <your-project-name>.dll my```, you should see the Hello, world in the console output. There's more though :wink: There are some commands which are built-in:
- **Version** - this command writes the version of the executing assembly into the output. This command can be executed using ```dotnet <your-project-name>.dll version```, if you would like to change the behavior of this command, see the [Customizing Version Command](#customizing-version-command) section
- **Help** - when you execute the application using ```dotnet <your-project-name>.dll help``` or you specify invalid command or options, the help text will be written to the output. You can find more about the help and how to customize it in the [Help page](https://github.com/lholota/LH.CommandLine/wiki/Help).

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
   var commandLineApp = new CommandLineApplication();
   commandLineApp.AddCommand<MyArgs, MyCommand>("my");
   commandLineApp.Run(args);
}
```

Now we run the application and pass the name using ```dotnet <your-project-name>.dll my --name John Doe``` or ```dotnet <your-project-name>.dll my -n John Doe```.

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

## Async Commands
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

## Command Groups

## Dependency Injection

## Customizing Version Command
