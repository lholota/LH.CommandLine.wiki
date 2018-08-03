### Registering the commands
```
var app = new CommandLineApplication();

app.Command<SomeCommandOptions>("some")
   .Command<SubCommandOptions>("sub");

app.Command<OtherCommandOptions>("other");

app.CommandGroup("group")
   .Command<Options>("cmd");

app.DefaultCommand<Options>();
app.UseCommandFactory(factory);

app.Run(args)
```
### Options definition

### Command definition

### Command factoring