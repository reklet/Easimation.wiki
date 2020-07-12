
███████╗░█████╗░░██████╗██╗███╗░░░███╗░█████╗░████████╗██╗░█████╗░███╗░░██╗
██╔════╝██╔══██╗██╔════╝██║████╗░████║██╔══██╗╚══██╔══╝██║██╔══██╗████╗░██║
█████╗░░███████║╚█████╗░██║██╔████╔██║███████║░░░██║░░░██║██║░░██║██╔██╗██║
██╔══╝░░██╔══██║░╚═══██╗██║██║╚██╔╝██║██╔══██║░░░██║░░░██║██║░░██║██║╚████║
███████╗██║░░██║██████╔╝██║██║░╚═╝░██║██║░░██║░░░██║░░░██║╚█████╔╝██║░╚███║
╚══════╝╚═╝░░╚═╝╚═════╝░╚═╝╚═╝░░░░░╚═╝╚═╝░░╚═╝░░░╚═╝░░░╚═╝░╚════╝░╚═╝░░╚══╝  **V1.0**
ＭＯＤＵＬＥ ＢＹ ＲＥＫ＿ＫＩＥ ７／１１／２０


**IMPORTANT NOTE:** For those of you who don't know, when using AnimationTrack weight and you want animations to
"stop playing", make sure you NEVER set it to 0 if you're planning to adjust the weight to something higher again.
Set it to a really small number like .000001, because once you set an AnimationTrack's weight to 0, the server
won't account for the animation anymore, **and the animation won't replicate.** It's a weird ROBLOX thing, it's not 
anyone's fault.


Anyways hello, and thanks for getting my **Easimation** module! Here's some **documentation and how to use it:**


# **DOCUMENTATION:**

## **EVENTS**

• _**easimation.Played/easimation.Stopped**_ - fired when the tween starts/stops when using easimation:Play() and easimation:Stop() (before the tween is actually visible)

• _**easimation.PlayCompleted/easimation.StopCompleted**_ - fired when the tween finishes when using easimation:Play() and easimation:Stop()

• _**easimation.WeightEaseStarted**_ - fired when the easing starts when using easimation:EaseWeight()

• _**easimation.WeightEaseCompleted**_ - fired when the easing tween completes when using easimation:EaseWeight()

• _**easimation.SpeedEaseStarted**_ - fired when the easing starts when using easimation:EaseSpeed()

• _**easimation.SpeedEaseCompleted**_ - fired when the easing tween completes when using easimation:EaseSpeed()

• _**easimation.Eased**_ - fired during easing constantly when the value is being updated (kind of like a Changed event)


## **FUNCTIONS**


## **easimation.New(animation, humanoid)**

	• Returns an easimation object with access to the easing functions, the easing events (listed above), and the original animation track. 
	  You still have access to the original AnimationTrack's functions and properties, and you can access them by indexing the easimation
	  object like this:

      ex. easimation["animTrack"].IsPlaying --> would still be true or false


### **easimationObject:Play(finalWeight, speed, tweenInfo)**

	• After getting your easimation object by using easimation.New(), then you can use easimationObject:Play() where finalWeight is the 
  	  weight to ease to. :Play() eases from "0" to finalWeight, with tweenInfo specified by you. speed is the Speed to play
      the animation at, obviously. Weights after 1 are the same visually, so if you enter a weight higher than 1 and want the same nice
      tween effect, this module tweens the weight to 1 and then sets the weight to your specified weight right after.


## **easimationObject:Stop(tweenInfo)**

	• After getting your easimation object by using easimation.New(), then you can also use easimationObject:Stop()
      where tweenInfo is the Tween info to ease with. It tweens from its current weight to 0.


**VIDEO THAT DEMONSTRATES ROBLOX'S NORMAL :Play() and :Stop(), which has no customization with easing and is forced linear:**
https://streamable.com/egkj6e

**VIDEO DEMONSTRATING EASIMATION'S :Play() and :Stop() with customizable easing:**
https://streamable.com/7ud163


## **easimationObject:EaseWeight(finalWeight, tweenInfo)**

	• After getting your easimation object by using easimation.New(), then you can also use easimationObject:EaseWeight(),
      where tweenInfo is the Tween info to ease with and finalWeight is the weight to tween to from its current weight.

**VIDEO DEMONSTRATING EASIMATION'S :EaseWeight():**
https://streamable.com/9c79h9

## **easimationObject:EaseSpeed(finalSpeed, tweenInfo)**

	• After getting your easimation object by using easimation.New(), then you can also use easimationObject:EaseSpeed(),
      where tweenInfo is the Tween info to ease with and finalSpeed is the speed to tween to from its current speed.

**VIDEO DEMONSTRATING EASIMATION'S :EaseSpeed():**
https://streamable.com/e74yl3
