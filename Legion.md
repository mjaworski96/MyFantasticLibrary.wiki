# LEGION

## Compatibility
| | **Client .NET Core** | **Client .NET Framework** |
| --- | --- | --- |
| **Server .NET Core** | Yes | Yes |
| **Server .NET Framework** | **No** | Yes |

## Usage
### Creating task
To create task you have to:
1. Create [Component](Components) using LegionTask (to do it you have to implement LegionDataIn and LegionDataOut too). Your classes should directly inherit from LegionClasses.
2. Add LegionAttribute to your class (you must specify which LegionDataIn and LegionDataOut you are using)
### Executing tasks
**In memory**
1. Write your configuration file (for client and server without network part)
2. Place tasks .dll in directory (specified in configuration file)
3. Run your program:
```
LegionServer server = LegionServer.StartNew(); //Can pass path to config file (default config.xml)
IClientCommunicator communicator = new InMemoryClientCommunicator(server.Item2);
LegionClient client = new LegionClient(communicator); //Can pass path to config file (default config.xml)
Task.WaitAll(client.Run(), server.Item1);
//OR
await client.Run();
await server.Item1;
```

**Via network**

**_Server:_**
1. Write your configuration file (for server)
2. Place tasks .dll in directory (specified in configuration file)
3. Run server

**_Clients:_**
1. Write your configuration file (for client)
2. Run your clients
### Client side

## Config file syntax

```
<legion>
    <client>
        <workers>Workers (threads) count</workers>
        <componentsPath>Path to directory where downloaded files will be stored</componentsPath>
    </client>
</legion>
```
### Server side
```
<legion>
    <server>
        <tasks>
            <item>
                <components>
                    <type>LegionContract.LegionTask, LegionContract</type>
                    Rest of elements same as Components config
                </component>
                <dataIn>
                    <item>
                        Filename with parameters (LegionDataIn class)
                    <item>
                </dataIn>
                <dataOut>
                    Filename where results will be saved (LegionDataOut)
                </dataOut>
                <orderedDataOut>
                    Filename where ordered results will be saved (LegionDataOut)
                </orderedDataOut>
                <timeout>
                    Time (in miliseconds) after which task instance is marked as timeouted
                </timeout>
            <item>
        </tasks>
    </server>
</legion>
```
Config file must contains custom root (see [Configuration](Configuration)).<br/>
Fields tasks and data_in are collections so you can specify multiply more than one parameter. <br/>
File created by field data_out is used immediate when one instance of task ends. <br/>
File created by field ordered_data_out is used when all instances of tasks ends. <br/>
Setting tiemout to 0 disables timeout checking.<br/>
You can also config [Logger](Logger)<br/>
Task instance means Task and parameter. Each parameter defined in data_in files is other instance of task.<br/>
&lt;item&gt; can be replaced by any name. <br/>
**IMPORTANT If you place your component .dll file in directory other than root directory, this directory CAN'T contain ComponentContract.dll and LegionContract.dll**
### Network configuration
Same as [ApplicationInformationExchange](ApplicationInformationExchange). </br>
This configuration is required in both configurations (sender for client and receiver for server).