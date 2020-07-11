-- ===============  INSTRUCTION MANUAL  ================== 

To set it up, require it in the script(s) you need it for, obviously.
Now, you need to make a new easimation object by using easimation.New() [documentation above]

ex. local anim = easimation.New(script:WaitForChild("Animation"), humanoid)

Now you have an easimation object with access to the functions and events, as well as the original AnimationTrack. You're only gaining,
and not losing here.


Demonstrations of each function:

	local anim = easimation.New(script:WaitForChild("Animation"), humanoid)
	
	Playing the animation:
	anim:Play(1, 1, TweenInfo.new(1.5, Enum.EasingStyle.Quint, Enum.EasingStyle.Out))
	
	Stopping the animation:
	anim:Stop(TweenInfo.new(2, Enum.EasingStyle.Quad, Enum.EasingStyle.Out))
	
	Easing the weight (let's assume its current weight is 0):
	anim:EaseWeight(1, TweenInfo.new(1.5, Enum.EasingStyle.Quint, Enum.EasingStyle.Out)) -- eases the weight to 1 after 1 second
	
	Easing the speed (let's assume its current speed is 0):
	anim:EaseSpeed(-1, TweenInfo.new(1.5, Enum.EasingStyle.Quint, Enum.EasingStyle.Out)) -- eases the speed to -1 after 1.5 seconds


Once again, thanks for using my module! PM me on the DevForum @rek_kie or reply to the DevForum post if there are any bugs. Enjoy!