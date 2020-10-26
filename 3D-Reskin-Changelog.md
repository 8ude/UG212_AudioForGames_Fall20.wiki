This project has had a few revisions; I'm going to document them here in case people are unable to pull the changes:

## October 26:

**Hoverbot Explosion** sound issue:

The old hoverbot explosion sound wasn't removed from the project, and we aren't making good use of the parameters that have been set up.

Search your project folder for the **VFX_HoverBot_Explosion** prefab

![image](https://user-images.githubusercontent.com/6278122/97196359-c26c5900-1782-11eb-901d-e5215e971a3b.png)

In the inspector, scroll down to the AudioSource component.  Right click and select "Remove Component"

![image](https://user-images.githubusercontent.com/6278122/97196465-e29c1800-1782-11eb-9810-af9d57b57541.png)

Right now in the fmod project, our enemy destroy sound has a parameter called "EnemyType" with two options: regular and boss.  These correspond to values 0.0 and 1.0, respectively.

Since this explosion is just for a normal enemy, we can set the parameter on this explosion prefab accordingly.  Go to Initial parameter values, click "Add", and find the EnemyType parameter.  Set it's initial value to 0.0 using the slider.

![image](https://user-images.githubusercontent.com/6278122/97196788-41fa2800-1783-11eb-8753-6792b5c5b19e.png)

Then, we can change it to 1.0 on our Turret Boss enemy, which uses the prefab called VFX_Explosion

![image](https://user-images.githubusercontent.com/6278122/97197121-a5845580-1783-11eb-8fe5-aedfd31567fa.png)

***


**Player Lose** sound issue:

In the Secondary Scene, on the **ReskinGameAudio** game object

![image](https://user-images.githubusercontent.com/6278122/97185336-4d932200-1776-11eb-85bb-a1c073829ca9.png)

Look at the scriptable object called **FMODReferences**.  Scroll down to _Player Take Damage_ and _Player Lose_.  Use the magnifying glass to change the _Player Lose_ sound so it looks like this picture:

![image](https://user-images.githubusercontent.com/6278122/97185502-803d1a80-1776-11eb-9f3f-743c5bf6b1d7.png)


***


**Player Take Damage** sound issue:

Apparently this was never properly scripted!

Add the following script around line 203 of PlayerCharacterController.cs (you don't need the comments):

![image](https://user-images.githubusercontent.com/6278122/97193969-f98d3b00-177f-11eb-8d37-190c54309738.png)

Lets look at what this code is doing:
* when the player is damaged, the health script sends out an onDamaged event, and passes along a few parameters.  we don't use those values for our sound, but we need to account for them.
* we're telling FMOD to "PlayOneShot" which means that FMOD will play a sound, and let it play to the end, then release it from memory.  This isn't a great method to use for ambiences, loops, or other sounds that will stay around for awhile.
* the first argument of the "PlayOneShot" code is a string, which tells FMOD which sound to play.  I have an script called ReskinGameAudio.cs, and all it does is hold references to FMOD events.  FMOD references events via strings, which can be long and difficult to remember.  

I find it useful to encode these into variables, so I can use Visual Studio (my IDE) autocomplete and never have to worry about typos in my code.  So, ReskinGameAudio.instance.audioRefs.PlayerTakeDamage is the same as typing "event:/PlayerCombat/PlayerTakeDamage".  The only difference is I don't have to remember any names, which becomes really useful when you have a lot of events.

* the second argument of the PlayOneShot code is a parameter reference ("PlayerHealth"), and the third is the value that we want to set the parameter to (our players current health, referenced on the m_Health script).  

Here, I do need to remember the exact name of my parameter as it appears in FMOD.

* I actually slightly modified the fmod source code in the FMODUnity.RuntimeManager script.  You can select the "PlayOneShot" method and (in Visual Studio), right click and select "Go To Definition (F12)"

![image](https://user-images.githubusercontent.com/6278122/97189110-9f3dab80-177a-11eb-8d22-9b9c713f9128.png)

If you look at lines 999-1079 of RuntimeManager.cs, you can see the code that I've changed for this assignment.  I usually do this for every project that uses FMOD, and I followed this tutorial to do so.

You can see that there are a number of methods called PlayOneShot, and PlayOneShotAttached (which is the 3D version of PlayOneShot).  This is called Overloading, where you program the same method to do different things based on what kind of arguments it receives.  

Here, I've overloaded the methods so that they can take _Parameters_, which we can then use in FMOD to affect changes to sound.

If you ever need to re-integrate the FMOD Unity plugin, or want to use this for a different project, I highly recommend you implement these overloads!  You can use the [RuntimeManager.cs script from this project](https://github.com/8ude/UG212_AudioForGames_Fall20/blob/master/SampleFPS/Assets/Plugins/FMOD/src/Runtime/RuntimeManager.cs) if you're on FMOD v. 2.01.05, or just grab lines 999-1079.  Parameters are one of the most useful parts of FMOD studio, and most of your audio events are probably going to be "One Shots"

Lastly, on line 146, add a line of code to subscribe to the OnDamaged event on the player's health script:

![image](https://user-images.githubusercontent.com/6278122/97194528-9fd94080-1780-11eb-960a-b1f7a43de111.png)


***

**Low Health sound issue**:

It turns out our low health sound keeps playing even when they player heals themselves.  Fortunately, this is a pretty easy fix.

In FMOD Studio, go to the PickupHealth event, under the PlayerPowerups Folder

Click on the Command Instrument in the second track from the top.  

![image](https://user-images.githubusercontent.com/6278122/97198221-f6e11480-1784-11eb-820f-e20e4678b766.png)

Right now, it's not doing anything.  Change the command type to Stop Event, and change the target to Event > UISounds > LowHealth

![image](https://user-images.githubusercontent.com/6278122/97198127-d9ac4600-1784-11eb-851a-ce85b4d0f1ba.png)

Make sure to save and build for your changes to take effect.















