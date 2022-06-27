# Introduction
The System plugin can be found by clicking [here](https://github.com/cltalmadge/Amia.System). The system plugin encompasses all services related to startup and shutdown, as well as services related to major module events. Essentially, services made for core system functionality outside of gameplay should be implemented here.

## Player List Service
Housed in `Amia.System.Services.JoinWebhookService`, this service dispatches scheduled Http Post requests to a discord webhook that is configured in the server's .env file. These scheduled requests are made using the [Scheduler Service](https://nwn-dotnet.github.io/Anvil/classAnvil_1_1Services_1_1SchedulerService.html) in NWN.Anvil's API.
## Chat Service
This service is responsible for handling administrative commands. All old commands will eventually be replaced with these commands, removing the need to use `/s f_function` to invoke a command.
### Supported Commands
* `./resetminutes`: Sets how many minutes remain until reset. This replaces the current value, meaning that a new timer is set, and minutes are not added to the old timer.
* `./uptime`: Displays a combat log message to the caller stating how long the server has been up.
* `./serverpanel`: Not yet supported. Will bring up a NUI window that will allow authorized users (DMs, Developers) to perform administrative functions.
* `./shutdown`: Shuts down the server. Restricted to DM use only.
### Adding New Commands