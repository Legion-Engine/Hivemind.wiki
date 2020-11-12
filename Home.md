# Relevance 
To create a distributed compiler, a distributed compuation platform is first required, that connects storages and can distributed general purpose jobs. This Prototype aims to do just that. It provides a server backend and a client frontend in a modular approach, allowing for dynamic message exchange. Furthermore modules can be activated and deactivated at will allowing for different configurations of runners, dispatchers and schedulers. The repository also include a simple example for a premake5 generator that can create compile commands for hivemind given a suitable input project 

# Information
Hivemind works with a (very) simple language

```
RUN <any shell command> ; runs a shell command on any of the available nodes
RUN <any shell command>
RUN <any shell command>
WAIT ; Waits for all above commands to finish
```

The Frontend is created with TkInter:
![media/hivemind-client-frontend.png](media/hivemind-client-frontend.png)

Progress:

- [x] Client can connect with server
- [x] Client and server can exchange Messages async
- [x] Server emits jobs, client executes them
- [x] Server creates networks share, client connects to it
- [x] Client has a frontend that shows status and loaded folder
- [x] Client can schedule jobs on the Server
- [x] Server keeps track of individual workspace sessions to allow for application based execution
- [x] Client works with workspaces to keep track of progress of the currently running job
- [x] Client copies output folder when Taks is done

# WARNING WARNING WARNING
Do **NOT** under any circumstance run the server or the client on an open untrusted network. The traffic is not encrypted, not verified and the environments are not isolated! it is basically the perfect platform for an attacker. run this in your local lan only!