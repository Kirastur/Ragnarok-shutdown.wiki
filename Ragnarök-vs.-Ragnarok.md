In Norse mythology, Ragnarök is a series of events, including a great battle, foretold to lead to the death of a number of great figures, natural disasters and the submersion of the world in water. After these events, the world will resurface anew and fertile. _(Wikipedia)_

So we thought this is a good name for our plugin. But this leads to many problems using the german special character "ö". Minecraft itself uses UTF-8, so there is no problem with "ö" in general. But there are other limitations:

* The underlying filesystem
* The java naming convention
* The WorldGuard region name

So we decided to strip the word "Ragnarök" down to "Ragnarok" in cases where the "ö" is not usable.

But on the other hand there are many cases where the "ö" is not a problem:
* Printout of messages
* Mincecraft commands
* permission system (tested with LuckPerms)

In this cases the orginal name "Ragnarök" was taken.

You can find more information about Ragnarök on Wikipedia: [https://en.wikipedia.org/wiki/Ragnarök](https://en.wikipedia.org/wiki/Ragnar%C3%B6k)

