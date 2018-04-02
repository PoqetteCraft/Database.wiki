Welcome to the Database wiki!

# Command and Permission
There's just one command, and one permission associated with it.
The command is `/database` or `/db` and the permission is `database.command`. It's that simple!

| Command | Description |
|---------|-------------|
| `/database` | Shows plugin info and status |
| `/database connect` | Attempts to connect to the database (if currently offline) |
| `/database disconnect` | Disconnects from the database (if currently online) |
| `/database reconnect` | Disconnects and then attempts to connect again (if currently online) |
| `/database plugins` | Lists all plugins currently registered with Database |

# Using the API (DOs and DON'Ts)

### DO add the repository and dependency in maven

To get Database as a maven repo, use [JitPack](https://jitpack.io/)

You just need to add the following repository and dependency to `pom.xml`:
```
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.PoqetteCraft</groupId>
    <artifactId>Database</artifactId>
    <version>0.1.0</version>
</dependency>
```
If there is a Github release that is newer than 0.1.0 then change the version tag. Other than that, you're good to go!

### DO extend `DatabasePlugin` instead of `JavaPlugin`

Very straightforward, use
```
public class ExamplePlugin extends DatabasePlugin
```
instead of
```
public class ExamplePlugin extends JavaPlugin
```

### DO call `register()` inside `onEnable()`

`DatabasePlugin` includes a free boolean value consistent with the goal and API of the Database plugin. To get free status updates and to let Database know about your usage, please call the following inside `onEnable()`:
```
Database.register(this);
```

### DO NOT access the database without checking if it `isOnline()`

Database plugin takes care of all plugins that need the database. If you register your plugin class, your boolean value will automatically be updated. You can check `isOnline()` to find out if you are connected. Attempting to access the database if the connection is offline will result in very bad errors. Please allow your plugin to silently fail and prevent normal usage in the case that database connection is unavailable. Or maybe use some other storage medium instead. It will be better for you and for me.

### DO NOT try to use classes other than the events or `Database`

Please, just don't. You are given `Database` and events. That's all you should need. If you need more we will give you more.


# Planned features
* Timer to periodically monitor the connection status in case something goes wrong
* Event to call when a change occurs in the database status
* Even simpler command aliases (e.g. /connect instead of /database connect)

# Roadmap ideas
* Multiple database servers w/ profiles for management?
* Admin alerts for downtimes?