![](https://static.gamedistribution.com/wiki/5CrCE2z.png)

Welcome to the Gamedistribution.com HTML5 SDK for Construct 2 wiki!

* **Jump to: <a href="https://github.com/GameDistribution/GD-Construct2/tree/master/example" target="_blank"> Template Game </a> (with existing SDK Initialization)**

## ![#f03c15](Warning)
**We do not recommend using construct 2. It has been decided not to bring updates to Construct 2 anymore as it has aged and has a more recent version. Developers using Construct 2 will have a hard time getting support.**

## Important
11-12-2017 - **It should now be possible to minify and mangle your project. Please let us know if problems persist. Do make sure you download a new version of the SDK.**

## Support
Feel free to request for help by sending an email to our customer support at <a href="mailto:support@gamedistribution.com" target="_blank">support@gamedistribution.com</a>, when you're having trouble implementing the plugin. 

## Download
<a href="https://github.com/GameDistribution/GD-Construct2/archive/master.zip" target="_blank">Download the plugin</a> and extract the file to `C:\Program Files\Construct 2\exporters\html5\plugins`

## Settings
Select the new plugin within Construct 2 by right-clicking on Object Types and insert your gameId in the properties tab.

<img src="https://static.gamedistribution.com/wiki/game-id-construct-2.png" width="70%">

You can find these values within your Gamedistribution control panel after creating a new game.

<img src="https://static.gamedistribution.com/wiki/Zvkkaek.png" width="70%">


## Actions
<img src="https://static.gamedistribution.com/wiki/actions-construct-2.png" width="70%">

### Init SDK
Loads the Gamedistribution.com HTML5 SDK. Add this as soon as possible, as it is mandatory for calling any advertisements. **Only do this once!**			

### Show Ad
Correct ad-placement is key for a higher revenue potential of your game. Before you submit, make sure that your game includes a **pre-roll** and **mid-rolls**:

**Pre-roll: an ad shown before the user starts playing the game.**<br/> 
What you basically want to do is display the pre-roll as fast as possible to the user, so they don’t have the time to change their minds and close the game.<br/>
_Best practice: placing the pre-roll on buttons in the loading/splash screen (Start, Play, Continue)._<br/>

**Mid-roll: an ad shown in between game sessions.**<br/>
Ideally placed on all non-gameplay buttons, to spread the chance that users will see ads.<br/>
_Best practice: placing the mid-rolls on each button in the Game Over/Win screen (Replay, Next, Menu)._<br/>

To get the most out of your game revenue and to maintain a user friendly experience, we ask you to keep these requirements in mind when deciding on the placement of the ads: 
* Ads only display upon user input, e.g. when clicking a button
* Ads display outside of the gameplay only, to not disrupt the game experience
* Game audio is muted when the ad is displayed
* The game pauses when the ad is displayed

Don’t worry about spamming users with ads by placing ad-calls on too many buttons: we regulate the ad-interval through the SDK, so users will only see an ad when the set time-frame has passed.    

### Show Rewarded Ad
Calls a rewarded advertisement so that your user can watch the ad and gain some rewards in advance.		

### Play (Deprecated)
Sends how many times 'PlayGame' is called. If you invoke 'PlayGame' many times, it increases 'PlayGame' counter and sends this counter value. 		

### Custom Log (Deprecated)
Sends how many times 'CustomLog' that is called related to given by _key name. If you invoke 
'CustomLog' many times, it increases 'CustomLog' counter and sends this counter value. 	

## Conditions & events
<img src="https://static.gamedistribution.com/wiki/events-construct-2.png" width="70%">


                                                        
|                      |                                                             |
|----------------------|-------------------------------------------------------------|
| **On SDK loaded**    | Called when the SDK is ready.                               |
| **On Error occurs**  | Called when an error has occured.                           |
| **On Rewarded Ad preloaded**  | Called when a rewarded ad is preloaded.                           |
| **On Resume game**   | Called when an advertisement is closed or not received.     |
| **On Pause game**    | Called when an advertisement is received and ready to show. |
| **Is Showing Banner Ad** | True if currently showing an advertisement.                 |


## How to use & example

### Step 1
Right-click `Object types` in the 'Projects' tab, select `Insert New Object` and select `GamedistributionAds` in the 'Monetization' category.

<img src="https://static.gamedistribution.com/wiki/insert-gd-construct-2.png" width="70%">


### Step 2
Click _GamedistributionAds_ and insert your GameId in the 'Properties' tab (left, under **GD Account**).

<img src="https://static.gamedistribution.com/wiki/game-id-construct-2.png" width="70%">

### Step 3
Double click the GRAY area to create an event to be tied with an advertisement request. You can also tie the following steps to an existing event in your game flow. 

<img src="https://static.gamedistribution.com/wiki/JglqYIe.png" width="70%">




### Step 4

Choose 'Init SDK' as an action to tie to an event in your game flow.

<img src="https://static.gamedistribution.com/wiki/events-construct-2.png" width="70%">

### Step 5 - **Show an advertisement**
You can now call the 'Show Ad' action - whenever and as often as you want. We will make sure to reject any premature calls.

<img src="https://static.gamedistribution.com/wiki/show-ad-construct-2.png" width="70%">



### Pause/Resume

Add events for pause and resume game. You have to stop your game and mute all sound & music when you see an advertisement.

## Rewarded ads :boom: :new:
Users can watch an in-game video and receive rewards (like in-game currency, premium content, extra lives and credits, etc) in return. For detailed explanations: [Rewarded Ads are here!](https://static.gamedistribution.com/rewarded-ads-are-here/)

Recommended way of using rewarded ads is preloading the ad first and show it when your user wants to get a reward. Our SDK provides an event (`On rewarded ad preloaded`) for this purpose.

To preload a rewarded ad is also very easy! Just use our `Preload a rewarded ad` action.

<img src="https://static.gamedistribution.com/wiki/preload-rewarded-construct-2.png" width="70%">

To show the rewarded ad, simply use the `Show rewarded ad`.

<img src="https://static.gamedistribution.com/wiki/show-rewarded-construct-2.png" width="70%">

<br><br>
**IMPORTANT:** 
DO NOT FORGET TO CHECK REWARDED ADS FLAG on https://developer.gamedistribution.com for your game. Otherwise, your game is unable to request rewarded ads.
<br><br>
<img src="https://static.gamedistribution.com/wiki/rewarded-ads-flag.png" width="70%">


## Best Practice for Rewarded Ads

You can use multiple ad slots for rewarded ads and give your players multiple way of gathering rewards. Samples below is very nice way of implementing this feature.

Also, check [Superhero.io](https://html5.gamedistribution.com/9faec663ce9b4b1ba4fa6bee4abc53cd/) game to see how rewarded ads are implemented.

`Let them watch an ad to increase their attacks!` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-1.png" width="70%">
<br>

`No coin no pain? Oh, it is not. Let them gain some free coins.` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-2.png" width="70%">
<br>

`Who doesn't want a second chance?` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-3.png" width="70%">
<br>

`Your players can take their chances to gain some buffs!` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-4.png" width="70%">
<br>

`You can give away some daily gifts to your players.` <br>
<img src="https://static.gamedistribution.com/wiki/rewarded-usage-5.png" width="70%">