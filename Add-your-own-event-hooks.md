# Hook YOUR OWN events

So, if you've experimented with other modification helpers, you've noticed they automatically have events like on a player connecting there for you. Well, I'm going to teach you how to add your own, and as many as you want in this little page. This won't be **too** organized, so read carefully. **Everything in the github repo is done using the following method.**

## How do you add your OWN functions using game events?
Well, as shown in the current setup, we've already added a chat hook, for when people chat.
But, let's imagine we want something to happen when a player joins.

First, we need to find the function that gets called upon a player being added. Common places to check would be anything with the word Player (lmao.)

* Open your **Object Browser** (Double click **Assembly-CSharp.dll** from your reference list in the **solution explorer**)

* Click the open arrow for Assembly-CSharp.dll, then SDG.Unturned, and click on Player down the giant list.

Some things that obviously stand out would be the Loading flags, and onPlayerCreated.
These can be helpful for many ways to find someone who's new, but if you go a bit deeper into onPlayerCreated you'll find that it's not exactly when someone is connecting, it's more about when the class for their player (not THE CLIENT, BUT THE ACTUAL PLAYER) is made.

This is **NOT** what we're looking for, it CAN work in a way along side the loading flags, but it's not what we're needing. Let's keep looking.

Scrolling through the large list of classes and such, something caught my eye, and that was specifically the words "**Connected**" and "**Disconnected**." Down under **Provider**, there's **Provider.ClientConnected** and **Provider.ClientDisconnected**.

Then, lower than that we have **Provider.ServerConnected** and **Provider.ServerDisconnected**.

The seperation is clear here, and may indicate that the Client connected is used if we're connecting, or it could be the inverse and server be specifically when we're connecting to a server, so let's dig a bit deeper into the classes.

One specific function I found interesting was **connect(SteamServerInfo, String)** in which at the end there's a specific call to "**Level.loading(**)" in which it'll set the scene manager to display the loading screen to you. (I'm not posting how you can check a bit deeper into the function)

This **isn't** the server. Let's dig around for the **difference** we saw with **client/server** **connected/disconnected** above.

Upon looking around you'll find **recieveClient** and **recieveServer** - In server, the very first check verifies if the server if dedicated or not.
`if (Dedicator.isDedicated)`
**This is a dead hint** that the **SERVER variable means we're the server**, not we're connecting, which leads right back to **prove** that the **delegates Provider.ServerConnected and Provider.ServerDisconnected are the variables we're looking for**.

But, we want the *on* events inside the Provider class, **not a direct handle to the delegate**.
So, let's get hooked buddy.

First, if you'd like to stay with the same delegate() layout as the chat hook, this will work just fine.
![<Example>](https://i.imgur.com/lAYThD3.png)
Let's set it up, first we need the variables used, which would be "**public static SDG.Unturned.Provider.ServerConnected onServerConnected**" Which using this would require the delegate used flags which is "**Steamworks.CSteamID steamID**"

* Steamworks is in Assembly-CSharp-firstpass.dll - ensure this is imported cause you'll need it for steamworks handling :)

Following the layout of the "onChatted" event, we can create an identical hook.
```
	SDG.Unturned.Provider.onServerConnected +=
		delegate(Steamworks.CSteamID steamID)
		{
			
		};
```
**Now, we have our hook.** Let's add a line inside that delegate to write to the console the steam ID of anyone connecting. Like so;
```
	SDG.Unturned.Provider.onServerConnected +=
		delegate(Steamworks.CSteamID steamID)
		{
			Console.WriteLine(steamID.m_SteamID.ToString() + " is joining.");
		};
```
Now, we build, drag into our Plugin folder and run.

If we've gotten everything nicely, anyone who tries to connect (such as us) will have their **64bit steam ID** displayed.

Congrats, you've successfully hooked an event, and using this method you can make anything happen on anything and make whatever the fuck happen that **YO**U want within the game, **without anyone else**.

You can easily copy this and just do it for disconnected, it accepts the exact same variable.

### If needed, I'll release more things to make your learning experience easier so you don't have to rely on others so heavily.

![](https://i.imgur.com/Fln7rb6.png)