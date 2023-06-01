![Api Banner](https://imgur.com/a/Ot7i2PD.png)

***

Are you a developer, and would you like to play shows from your own plugins? You can use our API to do this very easily!

To play a show, you can use the following:

**_Java:_**
```
Show show = new Show("category", "name");
show.play();
show.playFrom(1);
show.playOnly(1);
```

**_Kotlin:_**
```
val show = Show("category", "name")
show.play()
show.playFrom(1)
show.playOnly(1)
```

If you have [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/) installed, you can also play shows that will only be visible for certain players.

More information is in the description of each method.