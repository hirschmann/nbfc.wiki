* [[Does NBFC support my notebook?|faq#does-nbfc-support-my-notebook]]  
* [[None of the existing configs works. Can you create one for my notebook?|faq#none-of-the-existing-configs-works-can-you-create-one-for-my-notebook]]  
* [[Is there a way to reset my notebook if something went wrong?|faq#is-there-a-way-to-reset-my-notebook-if-something-went-wrong]]  
* [[Are there any known incompatibilities with NBFC?|faq#are-there-any-known-incompatibilities-with-nbfc]]  
* [[Why does NBFC stop working when I start a game?|faq#why-does-nbfc-stop-working-when-i-start-a-game]]  
* [[Can I get notified when a new version of NBFC is released?|faq#can-i-get-notified-when-a-new-version-of-nbfc-is-released]]
* [[Is it possible to use different profiles for charging and battery mode?|faq#Is-it-possible-to-use-different-profiles-for-charging-and-battery-mode]]

<br>

***

#### Does NBFC support my notebook?

Check the list of [[supported notebooks|https://github.com/hirschmann/nbfc/tree/master/Configs]].  
If there is no config for your notebook, there is still the chance, that the config of a similar model works for your notebook as well.
***

#### None of the existing configs works. Can you create one for my notebook?

No, I can't - sorry.  
But you can try to create a config yourself.  

This might help you: [[How to create a NBFC config]]
***

#### Is there a way to reset my notebook if something went wrong?

Usually, if you disable the fan control service, it will reset the EC (which controls the fans).  
If this does not work, you can reset the EC manually.

If the notebook has a removable battery:  
Turn off the notebook, unplug it and remove the battery for about 20-30 seconds.

In case the battery is not removable:  
Turn off the notebook, unplug it and press and hold the power button for 10-15 seconds.
If that doesn't work, search in your notebook's user manual for a way to reset it.
***

#### Are there any known incompatibilities with NBFC?

In general, some hardware monitoring tools could interfere with NBFC.  
These tools have reportedly (on some systems) caused weird behavior in conjunction with NBFC, or prevented NBFC from starting: ImDisk Toolkit, HWiNFO, MSI Afterburner with an older version of Rivatuner statistics server
***

#### Why does NBFC stop working when I start a game?

On some notebooks with Nvidia Optimus technology NBFC can't control the fans as long as the dedicated GPU is active.
Currently there is no solution to this problem :(
***

#### Can I get notified when a new version of NBFC is released?

Yes, you can subscribe to the [[releases feed|https://github.com/hirschmann/nbfc/releases.atom]].
***

#### Is it possible to use different profiles for charging and battery mode?

Yes, have a look at [Power Event Provider](https://github.com/hirschmann/powereventprovider#using-events-as-scheduled-task-triggers)
***