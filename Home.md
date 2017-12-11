Welcome to the GD-Construct2 wiki!

## Important
-There is a problem with Construct 2 production builds. The minifying/ compiling of the javascript causes some overwriting of variables, which breaks the implementation of the SDK. This will be fixed as soon as possible. Until then, make sure to not minify your javascript when uploading your package to Gamedistribution.com.-
**It should now be possible to minify and mangle your project. Please let us know if problems persist. Do make sure you download a new version of the SDK.**

## Download
**Download Plugin** and extract file to **C:\Program Files\Construct 2\exporters\html5\plugins**

## Settings

![](http://www.gamedistribution.com/images/api/construct2/settings.jpg)

	GameId: <Your Game Id, you can find it after create a game to GameDistribution>
	UserId: <Your UserId>
    

## Actions

![](http://www.gamedistribution.com/images/api/construct2/actions.jpg)

	/**
	 * Initiliazes ads system and loads the Gamedistribution HTML5 SDK that hides the running game and display it when ready.
	 */		
	Init SDK		

	/**
	 * Shows an advertisement, you can call this whenever and as often as you want.
	 */		
	Show Banner 		

	/**
	 * GD Logger sends how many times 'PlayGame' is called. If you invoke 'PlayGame' many times, it increases 
	 * 'PlayGame' counter and sends this counter value. 
	 */		
	-Play- Deprecated.

	/**
	 * GD Logger sends how many times 'CustomLog' that is called related to given by _key name. If you invoke 
	 * 'CustomLog' many times, it increases 'CustomLog' counter and sends this counter value. 
	 * @param	key		Your custom key it should be maximum 10 chars
	 */		
	-Custom Log- Deprecated.


## Conditions & Events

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

