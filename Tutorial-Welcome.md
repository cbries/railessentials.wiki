After download and install of `RailEssentials` from the [`Daily Build`](https://github.com/cbries/railessentials/releases/tag/dailybuild) download page `RailEssentials` is started in so-called `Simulation Mode` by default. If you still need to download and install `RailEssentials`, please check out the small [*gif record*](https://github.com/cbries/railessentials#setupinstaller) shown in the [`README`](https://github.com/cbries/railessentials#setupinstaller).

 ![Setup Screen Capture](https://raw.githubusercontent.com/cbries/railessentials/master/docs/assets/captures/RailEssentials2.gif)

## Daily Builds File List

`RailEssentials` is build every day (but only when the codebase has changed). An always latest Build and Setup is provided. Check out the date of the file names to get the really latest version. 

The two entries with the red rectangle in the following screenshot are versions of the **08th April 2021**.

- `railessentials-dailybuild-20210408-7642b4.zip` contains all binaries of `RailEssentials`, after download and unzip it can be directly used. It is not really necessarry to use the setup, it is just provided as convenience approach.

- `Setup-20210408-7642b4.exe` is the fastest way to get and install `RailEssentials`. The setup does not provide complex variants. 

![Image](assets/01-fileList.png)

## First Start

After install of `RailEssentials` a desktop icon should be provided (if not deactivated during setup). In general, this icon is just a shortcut to the `railessentials.exe` which is installed in `C:\Users\%username%\AppData\Local\Programs\RailEssentials`.

**REMARK Icon needed! If you like to create and provide a nice and pretty icon for `RailEssentials`, feel free and send me your design.**

![Image](assets/02-iconDesktop.png)

By doubleclick, a small window will open, text with different colors will be shown.
That small tool/window is responsible for the following things (at least):
- communication between the ESU ECoS and your computer
- providing the control user interface for you by use of an own webserver
- handling the automatic mode for autonomous traveling of your locomotives
- serialization/deserialization of all your settings/preferences
- execution of individual command for controlling external switches/lights
- et cetera...

![Image](assets/03-command.png)

As you see, by default, `RailEssentials` is started in so-called `simulation mode` because of the fact that we do not known the connection settings to your ECoS, and second for safety reason -- `RailEssentials` does not know anything about your track/locomotives/accessories.

Open one of the following URLs in your favourite browser (`Chrome`, `Firefox`, `Edge` or `Vivaldi` should be fine): 
- [http://localhost:8081/](http://localhost:8081/) or 
- [http://127.0.0.1:8081/](http://127.0.0.1:8081/)

The result should looks like this:

![Image](assets/04-firstView.png)
 
If you like to create your own plan right now, just go directly to [Creating my own plan](#Creating-my-own-plan).

# Configure `RailEssentials` with `railessentials.json`

In the install directory of `RailEssentials` the file `railessentials.json` is located. This file contains several settings which are required to change to fit your needs.

### Important: Simulation

For controlling your modelrailway directly with `RailEssentials` please disable the `SimulationMode` by changing `true` to `false`. Change the `ECoS Connection` settings as well. Restart `RailEssentials` and it will try to connect to your ECoS.

```json
  "SimulationMode": true,
  "SimulationData": "Demos\\Ecos\\ecosJson.txt",
```

### Important: ECoS Connection

If `SimulationMode` is `false` then during startup of `RailEssentials` the application will try to connect to your ECoS and will sync any data/objects which are configured in your ECoS, e.g. locomotives will be automatically added to the locomotives dialog.

Please change the IP and Port to fit your needs.

```json
  "Ecos": {
    "Ip": "192.168.178.61",
    "Port": 15471
  }
```

### Important: Webcam

If you do not have any camera (video surveilance), just remove the whole part or just change it to `"Webcams" : [ ]`. 

```json
  "Webcams": [
    {
      "Url": "http://localhost:8088/",
      "Width": 320,
      "Height": 240,
      "Fps": 5,
      "Caption": "Hauptbahnhof",
      "X": 875,
      "Y": 300
    }
  ],
```

If you like to have a video surveilance for your trains, check out the other [Wiki Page](https://github.com/cbries/railessentials/wiki/RailEssentials'-WebCam-Video-Surveilance-for-Fiddle-Yards).

It can look like this:

![videoStreamServer Result](https://raw.githubusercontent.com/cbries/railessentials/master/Screenshots/Impressions/railessentials01.png)

# Creating my own plan

## Workspace

Any plan is a single `Workspace`. For creating your own plan we need to create a new `Workspace`, click `Workspace` in the sidebar:

![Image](assets/workspace/01.png)

A new dialog opens. You can change to already available workspaces or you can create a new workspace. Just try both ways.

![Image](assets/workspace/02.png)

I have added a new `Workspace` named: **MyNewWorkspace**.
By a click on `Create` the URL in the browser changes and the page is reloaded, the plan is completly empty.

![Image](assets/workspace/03.png)

## Adding Track Items

For adding track items to the plan, just open the `Toolbox` by clicking `Layout`:

![Image](assets/layout/01.png)

The plan gets a `grid` and on the left-hand side a `Toolbox` comes in front.

![Image](assets/layout/02.png)

The `Toolbox` supports drag & drop, just select one of the track items in the `Toolbox` with the mouse and drag to the plan, and around a little bit...

![Capture](assets/layout/Layout01.gif)

# Configure Accessories (Switches, Signals, etc.)

The plan in the previous section has been extended by a `Block` and two `Switches`.

![Image](assets/accessories/01.png)

These two switches are automatically added to the list of `Accessories` which is provided by clicking `Accessories` in the sidebar.

![Image](assets/accessories/02.png)

Select one of the `Accessory` and it will be highlighted in your plan.

![Image](assets/accessories/03.png)

The switches can not be used right now because of missing configuration of there addresses.
Click `Address/Port` to shown up the address columns in the dialog. Enter any integer value and click `Save, the `red` marker will vanish again, because the values are saved.

![Image](assets/accessories/04.png)

Now, the state of the switch can be changed by clicking `Execute` in the dialog or just by clicking the switch in the plan.

![Image](assets/accessories/Accessory01.gif)

Please configure all your accessories for the next steps.

# Configure Routes (automatically!)

In the previous section we added three blocks. In the plan, that results in **eight** possible routes. To support fast route setup, the functionality `Analyze Routes' can be used. Please open the `Log Window` first, by click on the book icon on the bottom right-hand side:

![Image](assets/routes/01.png)

As you can see, the state changes of the switches are already added to the protocol.
Click `Routes` to open the dialog for showing routes.
Click `Analyse Routes` and voilà...

![Image](assets/routes/02.png)

As you can see, switches are recognized, as well all other track items.
We do not have added any sensor (S88) for automatic mode or added any signal.
Select one of the rows and the route will be highlighted. In addition, with `Check` the correct switch state can be verified (relevant for `AutoMode`).

![Image](assets/routes/03.png)

Any block of a route can be configured individually.
The dialog `Blocks/S88/Signals` should be used for it.

![Image](assets/routes/04.png)

# Locomotives

Just guess, yep, correct, the dialog `Locomotives` is used for handling/configuring locomotives.
In `Simulation `Mode` my small list of locomotives is provided as default, when you have established a connection to your ECoS your own list will be shown.

![Image](assets/locomotives/01.png)

For adding your own locomotives images, please follow the instructions in the other [Wiki Page](https://github.com/cbries/railessentials/wiki/Adding-Locomotive-Images-Photos).

Any locomotive can be renamed on-demand by double clicking the current name:

![Image](assets/locomotives/02.png)

You can add any locomotive to any block by just doing a drag & drop:

![Image](assets/locomotives/Locomotives01.gif)

By double click on the locomotive image in the dialog, an additional dialog to control the locomotive will be shown. 

**REMARK** We will make it more pretty and more functional in future!

![Image](assets/locomotives/03.png)

It is also possible to open that dialog directly in the plan. Just make a mouseover over the block which has the locomotive assigned and click that icon:

![Image](assets/locomotives/04.png)
