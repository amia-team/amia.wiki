# Introduction
The System plugin can be found by clicking [here](https://github.com/cltalmadge/Amia.System). The system plugin encompasses all services related to startup and shutdown, as well as services related to major module events. Essentially, services made for core system functionality outside of gameplay should be implemented here.

## Webhook Service
Housed in `Amia.System.Services.JoinWebhookService`, this service dispatches scheduled Http Post requests to a discord webhook that is configured in the server's .env file. These scheduled requests are made using the [Scheduler Service](https://nwn-dotnet.github.io/Anvil/classAnvil_1_1Services_1_1SchedulerService.html) in NWN.Anvil's API.
## Chat Service
This service is responsible for handling administrative commands. All old commands will eventually be replaced with these commands, removing the need to use `/s f_function` to invoke a command.
### Supported Commands
* `./resetminutes`: Sets how many minutes remain until reset. This replaces the current value, meaning that a new timer is set, and minutes are not added to the old timer.
* `./uptime`: Displays a combat log message to the caller stating how long the server has been up.
* `./serverpanel`: Not yet supported. Will bring up a NUI window that will allow authorized users (DMs, Developers) to perform administrative functions.
* `./shutdown`: Shuts down the server. Restricted to DM use only. Will be extended to support developers and playerside DMs at a later point.
### Adding New Commands
Adding new commands is done by creating a C# class in Amia.System that specifies a [Service Binding](https://nwn-dotnet.github.io/Anvil/classAnvil_1_1Services_1_1ServiceBindingAttribute.html) to `IChatCommand`, as well as implementing `IChatCommand`. New commands should be placed in a directory and namespace relevant to their function. An example can be seen below:

```c#
using Amia.Reset.Commands;
using Amia.System.Services;
using Anvil.API;
using Anvil.Services;

namespace Amia.System.Commands.Reset;

[ServiceBinding(typeof(IChatCommand))]
public class ResetTime : IChatCommand
{
    public string Command => "./uptime";

    public void ExecuteCommand(NwPlayer caller, string message)
    {
        caller.SendServerMessage($"Uptime: {(int) ResetTimeKeeperSingleton.Instance.Uptime() / 3600} hours.");
    }
}
```
Note how `./uptime` is housed alongside Reset command classes. Housing commands in a way that reflects their use will allow for orderly and easily maintainable code. Every chat command implements `ExecuteCommand` due to implementing `IChatCommand`. `caller` is always a `NwPlayer`, which despite its name can also be a DM or Player DM. `message` is the exact chat message that the `caller` sent in-game.

## Reset Service
The Reset service is responsible for tracking how long it has been since the server started. Reset service notifies all players of how long they have until reset while also being responsible for booting all players once the timer is up.