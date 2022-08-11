# The Server Cluster
TPW-SE has a few server-components that you should be familiar with.

## The Login / Authentication Server
Theme Park World Online ver. 1.0 and 2.0 both have a Login Server. This Login Server has implementation defined in LoginServer.cs -- its goal is to successfully authenticate a login-attempt by a player. Whenever a player wants to enter the TPW-SE Online World, they must enter a username and password.

### Creating a new user account

This is done automatically when a player attempts to sign-in for the **first time** every subsequent login-attempt thereafter **MUST** use the same username-password combination as first submitted. If there is a problem, there is currently no documented way to undo this other than restarting the server. 

### Viewing a Server-Component’s Information

This can be done from the Homepage of the Command Center under the any of the four Server links.

![image](https://user-images.githubusercontent.com/16988651/183789624-f762dd90-66ac-462f-81d1-fb260a54a4bd.png)

This information can be used to get a listing of all connection transactions between a client and the corresponding Server.

Clicking on a packet-entry opens the TPW Packet Properties dialog.

## The City Server
The city server is one of the largest server components in the cluster. It has many responsibilities for ensuring the 
Online World functions at all. It also is the gateway to connecting to a chat park.

### City Server Responsibilities
The city server has multiple tasks it takes ownership over. 

These tasks include:
* Serving lists for: `Themes`, `Extra Content`, `Cities`, `Parks`, `Chatellites`, and `Logical Servers`
* Status updates on Chatellites (Chat Parks)
* Opening / Closing parks for online sessions
* Searching for Parks based on a search term.
* Top 10 Parks: The Online lobby will show the top 10 parks in a city.
* Fetching Parks within a given city.
* Connecting a player to a Chat Park.

