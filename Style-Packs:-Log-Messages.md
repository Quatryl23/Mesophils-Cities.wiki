You can obtain helpful information about Style Pack loading through the logs, whenever you enter a world or reload the resources.
These messages look like this:



### NO STYLE PACK/ EMPTY STYLE PACK(S):
```
[07:37:48] [Render thread/INFO]:Loading city templates from datapacks
[07:37:48] [Render thread/INFO]:Successfully loaded 0 city templates from datapacks
[07:37:48] [Render thread/WARN]:Datapacks have not provided all needed city templates; Loaded 264 fallback city templates
```

### INCOMPLETE STYLE PACK(S):
```
[08:37:48] [Render thread/INFO]:Loading city templates from datapacks
[08:37:48] [Render thread/INFO]:Successfully loaded 15 city templates from datapacks
[08:37:48] [Render thread/WARN]:Datapacks have not provided all needed city templates; Loaded 216 fallback city templates
```

### COMPLETE STYLE PACK(S):
```
[09:37:48] [Render thread/INFO]:Loading city templates from datapacks
[09:37:48] [Render thread/INFO]:Successfully loaded 71 city templates from datapacks
[09:37:48] [Render thread/INFO]:All needed city templates have been provided; No additional fallback city templates were loaded
```

These messages will appear in the log on world load or resource reload, usually right after 
```
[Render thread/INFO]:Loaded 30 recipes
[Render thread/INFO]:Loaded 3757 advancements
``` 
and right before a potential [Experimental Settings](https://minecraft.wiki/w/Data_pack#Experimental_Settings) warning screen and the
`[Server thread/INFO]:Starting integrated minecraft server version 1.20.1` message.

**Note that the sum of the loaded templates and the fallback templates is not always the same, since a rotating template can replace multiple fallback templates.**

## City Template Pool Loading Errors