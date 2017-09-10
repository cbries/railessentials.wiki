# First Track

In this Tutorial we will create a first RailwayEssential project with a small circle, two blocks and one train. 

## Step 1: Start RailwayEssential

Just start RailwayEssential by clicking the Desktop icon. Following window will be shown.

![RailwayEssential Main](images/tutorial01/main0.png)

## Step 2: Create Project

- Click **"File"** -> **"New Project..."**
- Select a target directory, e.g. **"C:\Users\\{YOURNAME\}\Desktop\Tutorials"**, the default project name will be **"Project\{NUMBER\}.railwayprj"**
- Click **Save**

![RailwayEssential New project...](images/tutorial01/newproject0.png)

Your first project has been generated, the track designer with the track **"S#1"** is opened automatically.

![RailwayEssential Main](images/tutorial01/main1.png)

On the left-hand side the **Object Explorer** provides a default list of track objects which provides information about your Model Railway, e.g. a list of Locomotives which are registered within your command station.

The designer is a Cef-sharp based view of your railway track. On top their are control for editing.

![RailwayEssential Designer Controls](images/tutorial01/designerctrls0.png)

From left to right:

- toggles the edit state of the designer
- reset zoom to default, i.e. 100%
- Zoom-Out
- Zoom-In
- enable adding of track controls
- enable moving of track controls by use of the computer mouse
- enable rotating of track controls by clicking them by use of the computer mouse
- enable removing of track controls
- enable **Object Edit** of switches, blocks, signals, etc.pp.

## Step 3: Create your Trackplan

RailwayEssential provides two ways to configure and designing your modelrailway. First we can connect directly to your command station (i.e. **Live Mode**), and second by working in a so-called **Dry Run Mode**.

- click **"Command Station"** --> **"Dry Run"** for enabling the **Dry Run Mode**

The indicator on the right-hand side will change:

![RailwayEssential Designer Controls](images/tutorial01/dryrunstate.png) 

This enables the edit mode of the designer (i.e. the button to toggle the edit mode is clickable):

![RailwayEssential Designer Controls](images/tutorial01/editmode0.png) 

Just click it and the designer will provide a grid and additional comboboxes for selecting track objects which are allowed to add.

![RailwayEssential Designer Controls](images/tutorial01/editmode1.png) 

Just play around and create a plan like this:

![RailwayEssential Designer Controls](images/tutorial01/editmode2.png) 

Save the project: **File** --> **Save**

## Step 4: Provide Objects

Because we are in **Dry Run Mode** we have to provide Objects manually. Please open the project directory by clicking **Project** --> **Show Project Directory** and overwrite the file **TrackObjects.json** by the following file in RailwayEssential's GitHub master.

[TrackObjects.json file, approx. 267 KB](https://raw.githubusercontent.com/cbries/railwayessential/master/RailwayEssentialMdi/Testprojekte/SingleCircle/TrackObjects.json)

Please close and reopen the project.

Now you should have two objects:

1. the Locomotive BR10
2. a single S88 bus member

![RailwayEssential Designer Controls](images/tutorial01/editmode3.png) 

The BT10 is not sync because of the fact that we are not connected to any command station!


### Appendix

##### Live Mode

Within the live mode you are connected to your command station and can start/stop any locomotive, can change switch directions, etc.pp. Be careful, wrong setup steps in live mode can damage your stuff. We strongly advice you to work in **Dry Run Mode** because of safety reasons.

##### Dry Run Mode (i.e. Simulation)

The dry run mode is like the live mode but any command to the command station is just logged instead of sending them to control something. 
