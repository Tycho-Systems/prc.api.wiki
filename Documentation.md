> [!WARNING]
> You should initialize **ONLY ONE** client per project. Some features may **NOT** function otherwise. Preferably, use a shared file across the project.

###### Get started with the main client.
```python
from prc import PRC

client = PRC()
```

|      **Argument**     | **Description**                                                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| `global_key?`         | PRC API global authorization key, if approved ([apply](https://apidocs.policeroleplay.community/for-developers/access-requests)). |
| `default_server_key?` | Set a default private server key to use when calling `.get_server()` without providing a key.                                     |

***

## Private Server API
The private server handler allows you to interact with PRC [ER:LC private server HTTP APIs](https://apidocs.policeroleplay.community/for-developers/api-reference).

###### Get started with the server handler using a server key.
```python
server = client.get_server()
```

| **Argument**         | **Default**          | **Description**                                                                                                                                                                                                                                                                                                                                                                                                                   |
|----------------------|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `server_key?`        | `default_server_key` | Your server API key ([retrieve](https://apidocs.policeroleplay.community/#authentication:~:text=Requests%20that%20interact%20with%20a%20private%20server%27s%20information%20will%20need%20a%20server%2Dspecific%20key%20supplied%20in%20the%20%22Server%2DKey%22%20header.%20The%20server%20key%20is%20obtained%20from%20the%20ER%3ALC%20settings%20UI%20and%20should%20be%20supplied%20to%20you%20by%20the%20server%20owner.)). |
| `ignore_global_key?` | `False`              | Whether to avoid using the global authorization key provided on client initialization.                                                                                                                                                                                                                                                                                                                                            |

By default, all methods in the server handler are cached for `5` seconds. Since most data returned by the API is *not* live data and is usually cached for some durations, this is the approach we recommended going with.  

As the package is designed around a main client, any server data cached can also be synced across the client per server. The example below clarifies this.

```python
async def one():
  server = client.get_server("xxx") # MUST be the same private server, even if the key was regenerated.
  status = await server.get_status()
  print(server.name) # same as status.name // "My Server"

# ... one()

async def two():
  server = client.get_server("xxx")
  print(server.name) # // "My Server"

# ... two()
```

This will work as long as the same main client is shared, even across different files.

***

#### Get Server Status

> [!TIP]
> After fetching server status, you can access the status directly from the handler (e.g. `server.name`)

```python
async def server.get_status() -> ServerStatus
```

#### Get Server Players

```python
async def server.get_players() -> list[ServerPlayer]
```

#### Get Server Join Queue

```python
async def server.get_queue() -> list[QueuedPlayer]
```

#### Get Server Bans

```python
async def server.get_bans() -> list[Player]
```

#### Get Server Spawned Vehicles

```python
async def server.get_vehicles() -> list[Vehicle]
```

***

### Module: Server Logs
The `server.logs` module allows you to retrieve various logs from the server.

#### Get Join Logs

> [!TIP]
> After running this method, you can access the latest join date for a player at `ServerPlayer.joined_at`. The example below clarifies this.
> ```python
> players = await server.get_players()
> await server.get_joins() # you can even run it AFTER getting players!
> for player in players:
>   print(player.joined_at or "no log found :(") # // datetime.datetime(2025, 1, 1, 1, 1, 1, 100000)
> ```

```python
async def logs.get_joins() -> List[JoinEntry]

```

#### Get Kill Logs

```python
async def logs.get_kill_logs() -> list[KillEntry]
```

#### Get Command Logs

```python
async def logs.get_commands() -> list[CommandEntry]
```

#### Get Mod Call Logs

```python
async def logs.get_mod_calls() -> list[ModCallEntry]
```

***

### Module: Remote Command Execution

> [!NOTE]  
> This module is relatively large; not all command methods are documented.

The `server.commands` module allows you to interact with the PRC ER:LC server remote command execution API.  
This module provides built-in methods to run most/all remote-supported commands with proper argument typings.

###### Examples of built-in command methods.
```python
await server.commands.kick(targets=["all"]) // ":kick all"
await server.commands.pm(targets=["player1", "player2"], text="Hello World!") // ":pm player1,player2 Hello World!"
await server.commands.set_time(12) // ":time 12"
await server.commands.set_weather(Weather.RAIN) // ":weather rain"
```

##### Run a Command Directly
The module provides a method to execute/run any remote command, even when no built-in method exists (yet).

```python
async def commands.run(
    name: CommandName,
    targets: Optional[list[CommandTargetPlayer]] = None,
    args: Optional[list[CommandArg]] = None,
    text: Optional[str] = None,
)
```

##### Run a Raw Command

> [!CAUTION]
> The raw `command` string is passed **AS-IS** to the API. Be wary of what you use. Consider using `commands.run` or other built-in methods instead.

```python
async def commands._raw(command: str)
```