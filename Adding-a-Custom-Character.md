### Step 1: The Config file
Go into your `config.json` file located in your prophunt resource. Go down to Characters, and you should see an array of objects. Here is what the character object looks like:

```json
{
	"ModelName": "TrafficWarden",
	"Unlocked": false,
	"PointCost": 500
},
```

Here is the different values:

| Key | Value | Example |
|---|---|---|
| **ModelName** | The name of the model represented as an enum. For a list of values, look [here](https://github.com/citizenfx/fivem/blob/master/code/client/clrcore/External/PedHash.cs). | Taphillbilly |
| **Unlocked** | If this is `true`, the model will not need to be purchased by the player in order to use it. If this is `false`, the player will require to spend points before using it. | false |
| **PointCost** | If it's a locked model, this will set the amount of points required for the model will be purchasable at. | 500 |

Now let's say we want to add it to our character list. All we need to do is add it like this to the `Characters` array in the `config.json` file:

```json
{
	"ModelName": "Taphillbilly",
	"Unlocked": false,
	"PointCost": 2500
}
```

### Step 2: The headshots
Now that the config is up to date, let's go into the `html/headshots/` folder. This is where each headshot is stored. You can edit one yourself, or you can just use the `none.png` one in there as a placeholder. **Make sure your new headshot is named after the model name**. For example, `Taphillbilly.png`

### Step 3: __resource.lua
Go back into the main directory and edit `__resource.lua`. You should see a bunch of headshots listed under the `files` parameter. Simply add the file name you just create to it. For example, `html/headshots/Taphillbilly.png`. **Make sure you put a comma after the last item**, for example:

```lua
'html/headshots/TrafficWarden.png',
'html/headshots/none.png'
```

should become:
```lua
'html/headshots/TrafficWarden.png',
'html/headshots/none.png',
'html/headshots/Taphillbilly.png'
```

### Conclusion
That's all you need to do to add a new character! Just restart the resource, and it should properly populate onto the server now.