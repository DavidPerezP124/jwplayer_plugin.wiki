This Player API should be simple to use, with progressive disclosure for any API that requires more settings.

### Simple Requirement
We should only ever require 2 thing to use for the widget, the config:
```pseudocode
ParentWidget
    child: Player(config)
```
And the player license
```pseudocode
player.setLicenseKey(KEY)

ParentWidget
    child: Player(config)
```
Web handles the license automatically by just importing a JWPlayer hosted player and adding the script into the index.html check the [README](https://github.com/DavidPerezP124/jwplayer_plugin)
### Player API use
We can add a controller to handle API calls for the player such as play, pause, stop
```pseudocode
initialize controller

ParentWidget
    child: Player(config, controller)
AnotherWidget
    child: Button(call playPressed)

playPressed
   controller.play
```
### Player state listening
The controller is also a ValueNotifier, allowing us to listen to state changes for the player.
```pseudocode
initialize controller

ParentWidget
    children: 
        Player(config, controller)
        
        ValueListenableBuilder
            valueListenable: controller
            builder: (context, value, widget)
                Text(value.position)
```