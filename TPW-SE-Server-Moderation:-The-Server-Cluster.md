# The Server Cluster
### TPW-SE has a few server-components that you should be familiar with.

### The Login / Authentication Server
Theme Park World Online ver. 1.0 and 2.0 both have a Login Server. This Login Server has implementation defined in LoginServer.cs -- its goal is to successfully authenticate a login-attempt by a player. Whenever a player wants to enter the TPW-SE Online World, they must enter a username and password.

### Creating a new user account

This is done automatically when a player attempts to sign-in for the **first time** every subsequent login-attempt thereafter **MUST** use the same username-password combination as first submitted. If there is a problem, there is currently no documented way to undo this other than restarting the server. 

### Viewing Login Server information

This can be done from the Homepage of the Command Center under the Login Server link.

![image](https://user-images.githubusercontent.com/16988651/183789624-f762dd90-66ac-462f-81d1-fb260a54a4bd.png)

This information can be used to get a listing of all connection transactions between a client and the Login Server.

Clicking on a packet-entry opens the TPW Packet Properties dialog.