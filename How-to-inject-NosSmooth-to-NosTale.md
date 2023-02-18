NosSmooth uses .NET 7 and as NosTale is 32-bit process, Native dll cannot be created for .NET 7 as far as I know. That means any library created in .NET 5+ will have to be injected using a custom library that runs the .net runtime. That is why [NosSmooth.Inject](https://github.com/Rutherther/NosSmooth.Local/tree/main/src/Inject/NosSmooth.Inject) has been created. It is a c++ library that can run .NET runtime and call a method inside .NET code.

## How to create injectable NosSmooth assembly
The [samples](https://github.com/Rutherther/NosSmooth.Local/tree/main/src/Samples) in this repository should include everything that is needed, but to summarize:

1. Create a library project targeting .NET 7
2. Make sure .runtimeconfig.json is generated for the dll by putting the snippet below inside of PropertyGroup of csproj.
```cs
<GenerateRuntimeConfigurationFiles>true</GenerateRuntimeConfigurationFiles>
<EnableDynamicLoading>true</EnableDynamicLoading>
```
3. Create a public class, preferably called DllMain
4. Create a public int method taking one argument (can be nuint) inside DllMain, preferably called Main
5. That method will be called from the c++ library, but to make that possible, it must be marked by `[UnmanagedCallersOnly(EntryPoint = "Main")]` attribute. You won't be able to call that method from managed (.net) code then, but c++ library will be able to call it
6. This should be enough to make the library injectable, now you just want to make anything you want, [SimplePiiBot](https://github.com/Rutherther/NosSmooth.Local/blob/main/src/Samples/HighLevel/SimplePiiBot/) is probably the most _mature_ sample and uses NosSmooth.Game and Combat extensions so you can take some inspiration there.

The argument passed to the Main method can be passed as a byte array (last parameter of NosInjector.Inject). Parsing is up to you, no format is specified. The size of the array is not present in the injected dll so you have to be sure to know it prior to injecting or pass it in the beginning of the byte array. NosInjector.Inject will return the value from the Main.

You will probably want to target:
- NosSmooth.Core (just the core, containing abstractions and packet responders)
- NosSmooth.Packets (contains many NosTale packets that you may respond to)
- NosSmooth.Local (contains implementation of INostaleClient that binds to the hooks from LocalBinding and allows sending packets using the LocalBinding)
- NosSmooth.LocalBindings (hooks to NosTale methods, allows reading memory, if you are going to call any NosTale method, be sure to wrap it in `NosThreadSynchronizer.Synchronize` to make sure it's called on NosTale thread and no exceptions - that may crash the game - occur)
- NosSmooth.Extensions.SharedBinding (in case you wanted to inject multiple NosSmooth dlls into the process, this makes sure the methods will be hooked only once, do not forget to call `.ShareNosSmooth()` on the DI service collection)

- NosSmooth.ChatCommand in case you are going to use chat to call methods inside of your bot, by default the commands should be prefixed by `#`. Be aware that it will still be shown inside of the chat and above your head even though it won't be sent to the server (in case you configure it correctly, so be sure to double check that)

- NosSmooth.Game in case you want access to game events and information.

All of these may be targeted using NuGet.

Upon starting, do not forget to call `NosBindingManager.Initialize` and check the result. That will hook specified methods and allow you to use `NosBrowserManager` to see game information directly from memory (such as player name or map entities).
You will also have to call `IPacketTypesResponder.AddDefaultPackets()` and check the result, so packets may be deserialized. This adds information about their deserializers (that are generated using source generators, so in case you add a packet, you do not have to write a deserializer yourself).

If you are using `NosSmooth.Game`, you will also have to target `NosSmooth.Data` and choose one of the ways to obtain nostale data, either using .NOS files directly (NosSmooth.Data.NOSFiles) or using a database (NosSmooth.Data.Database). If you are going to use .NOS files directly, be aware that it consumes a lot of memory so far (~100 MB), I will try to optimize that in the future. If you are going to use the database, migration is needed, CLI for that is inside NosSmooth repository. 

## How to run
An injector that can call method from c++ library has to be used, I have made one for NosSmooth using Reloaded.Injector: [NosSmooth.Injector](https://github.com/Rutherther/NosSmooth.Local/tree/main/src/Inject/NosSmooth.Injector). It is a library so if you want to make your own injector, just target it and use `NosInjector`.

To pass arguments to the injected dll, use last parameter of `NosInjector.Inject` called `data`. The inject method will return what the `Main` returned.

There is also ready CLI injector for injecting into NosTale [NosSmooth.Injector.CLI](https://github.com/Rutherther/NosSmooth.Local/tree/main/src/Inject/NosSmooth.Injector.CLI). If you have DllMain inside of your dll in namespace called the same as your dll and there is a Main method inside of it, use: `NosSmooth.Injector.CLI.exe inject NostaleClientX path/to/your/library.dll`. NostaleClientX is the name of the process, it can be different for p-servers or for your own launcher, ie. to localhost server.

Important: you need to obtain a nethost.dll, it should be somewhere on your computer or you can just download it. Put that inside of Injector (Injector.CLI) directory or in NosTale directory.

Nothing else has to be copied to NosTale directory.

## What to consider
Injecting your library into NosTale is not the only way to use NosSmooth. I have created a library that may be injected into NosTale and communicates using named pipes (tcp will be added at some point as well). See [NosSmooth.Comms](https://github.com/Rutherther/NosSmooth.Comms). There is a sample as well

I will also try to add a pcap (packet capture) in the near future. It will come with limitations such as not being able to send packets (at least not without some risk), but in case you just wanted to observe packets, it may be the best match as it will not need any updates in the future (probably, I do not see them changing the cryptography or communication)