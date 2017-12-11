Welcome to the Gamedistribution.com HTML5 SDK for Construct 2 wiki!

## Important
11-12-2017 - **It should now be possible to minify and mangle your project. Please let us know if problems persist. Do make sure you download a new version of the SDK.**

## Download
<a href="https://github.com/GameDistribution/GD-Construct2/archive/master.zip" target="_blank">Download the plugin</a> and extract the file to `C:\Program Files\Construct 2\exporters\html5\plugins`

## Settings
Select the new plugin within Construct 2 and insert your gameId and UserId. You can find these values within your Gamedistribution constrol panel after creating a new game.
![](http://www.gamedistribution.com/images/api/construct2/settings.jpg)

## Actions
![](http://www.gamedistribution.com/images/api/construct2/actions.jpg)

### Init SDK
Loads the Gamedistribution.com HTML5 SDK. Add this as soon as possible, as it is mandatory for calling any advertisements.				

### Show Banner
Calls an advertisement, you can call this whenever and as often as you want. Calling this will also invoke the pause game method.			

### Play (Deprecated)
Sends how many times 'PlayGame' is called. If you invoke 'PlayGame' many times, it increases 'PlayGame' counter and sends this counter value. 		

### Custom Log (Deprecated)
Sends how many times 'CustomLog' that is called related to given by _key name. If you invoke 
'CustomLog' many times, it increases 'CustomLog' counter and sends this counter value. 	

## Conditions & events

![](https://gamedistribution.com/images/api/construct2/conditions.jpg)

	/**
	 * True if currently showing an advertisement.
	 */		
	Is showing an advertisement		
    
	/**
	 * Called when the SDK is ready.
	 */		
	On SDK loaded	

	/**
	 * Called when an error has occurred.
	 */		
	On Error occurs		
	
	/**
	 * Called when an advertisement is closed or not received.
	 */		
	On Resume game	
	
	/**
	 * Called when an advertisement is received and ready to show.
	 */		
	On Pause game	


## How to use & example

**Step 1**

![](http://www.gamedistribution.com/images/api/construct2/addplugin1.jpg)
double click GRAY area

**Step 2**

![](http://www.gamedistribution.com/images/api/construct2/addplugin2.jpg)
choose Vooxe Google Ads in Monetisation

**Step 3**

![](http://www.gamedistribution.com/images/api/construct2/addplugin3.jpg)
click VooxeGoogleAds and type GameId and UserId 

**Step 4**

![](http://www.gamedistribution.com/images/api/construct2/addplugin4.jpg)
Init SDK

**Step 5**

![](http://www.gamedistribution.com/images/api/construct2/addplugin5.jpg)
Add events for pause and resume game. You have to stop your game and mute all sound & music when you see an advertisement.

**Showing an advertisement**

![](http://www.gamedistribution.com/images/api/construct2/addplugin6.jpg)
You can call this whenever and as often as you want. We will make sure to reject any premature calls.

**Pause & resume game**

![](http://www.gamedistribution.com/images/api/construct2/addplugin7.jpg)

