# ApplicationInformationExchange
ApplicationInformationExchange - socket client-server communication.
# Usage
## Message
Message is divided into Header and Body.
You can create message from byte array, string, object or from files.
### Header
Header has 2 properties.
* Message Code - status of communication
* Operation Code - what should be done with message
### Body
Body is divided into BodyPages.
<br/>
BodyPage is sended as bytes. It can be created from byte array, string, object or from file.
## Comunication
You can specify ip, port and buffer size (used when receiving data).
<br/>
Note than when you are sending data, you can receive response.
### Receiving

Receiver can receive information sended by sender.
<br/>
You have to specify what do do with received message (parameter messageFactory).
<br/>
You can receive single message (method ReceiveOne) or more (method ReceiveAll).
<br/>
If you want receive more messages you can specify when you want stop receiving messages (parameter endCondition).
<br/>
You can specify how many senders can be connected by once (default 100).
### Sending
You can send message via Sender (method Send).
# Config file syntax
Config file must contains custom root (see [Configuration](Configuration)).<br/>
## Sender
```
<network>
    <address>IP address</address>
    <port>TCP port</port>
    <bufferSize>Buffer size</bufferSize>
</network>
```
Element buffersize is optional (default value is 10240).
## Receiver
```
<network>
    <address>IP address</address>
    <port>TCP port</port>
    <bufferSize>Buffer size</bufferSize>
    <queue>Queue size</queue>
</network>
```
Elements bufferSize (default value is 10240) and queue (default value is 100) are optional.