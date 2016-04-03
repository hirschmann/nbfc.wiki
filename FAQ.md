[[Does NBFC support my notebook?|faq#does-nbfc-support-my-notebook]]  
[[None of the existing configs works. Can you create one for my notebook?|faq#none-of-the-existing-configs-works.-can-you-create-one-for-my-notebook]]  
[[Are there any known incompatibilities with NBFC?|faq#are-there-any-known-incompatibilities-with-nbfc]]  
[[Why does NBFC stop working when I start a game?|faq#why-does-nbfc-stop-working-when-i-start-a-game]]  
[[Can I get notified when a new version of NBFC is released?|faq#can-i-get-notified-when-a-new-version-of-nbfc-is-released]]  
<br>
***

######Does NBFC support my notebook?
Check the list of [[supported notebooks|https://github.com/hirschmann/nbfc/tree/master/Configs]].  
If there is no config for your notebook, there is still the chance, that the config of a similar model works for your notebook as well.
***
######None of the existing configs works. Can you create one for my notebook?
No, I can't - sorry.  
But you can try to create a config yourself.  

This might help you: [[Structure of a NBFC config file]]
***
######Are there any known incompatibilities with NBFC?
Some hardware monitoring tools could interfere with NBFC.  
There has also been reported some weird behavior in conjunction with ImDisk Toolkit.
***
######Why does NBFC stop working when I start a game?
On some notebooks with Nvidia Optimus technology NBFC can't control the fans as long as the dedicated GPU is active.
Currently there is no solution to this problem :(
***
######Can I get notified when a new version of NBFC is released?
Yes, you can subscribe to the [[releases feed|https://github.com/hirschmann/nbfc/releases.atom]].
***