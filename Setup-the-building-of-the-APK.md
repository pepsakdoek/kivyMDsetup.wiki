2020-05-17

I want to test setting up the building of the APK. The docs recommend a VM with XUbuntu 18.04 (support ending 2021 O_o)

I got the VM, and installed Xubuntu as recommended.  I had some trouble getting the resolution right (it's still not 1920x1080p), but for now I'll work with what I have.  Later Note: **You need bigger than the default 10gb to make this work. I set it to 20gb ( I used 16gb, I recommend setting it larger than 20gb), hoping that should work** (resized it to 40gb)

There is a bash script here that you should run: 
https://github.com/HeaTTheatR/KivyMD-data/blob/master/install-kivy-buildozer-dependencies.sh

I being hard-ass opened it up and ran each command on it's own. Some of them too a bit longer to start than I anticipated, so I had to repeat them, but all is going fine so far.

I am curious though since it doesn't tell me to install kivyMD... I guess it is part of the venv that I installed for the local install.

After buildozer is installer

run buildozer init

then

buildozer android debug deploy run

the first time it seems to be installing dependencies

After all that I got an APK... but it crashes. I'll need to check how to debug.

New day: Still not getting the APK to execute on my machine.  I build the most basic hello world kivy app, and that fails too, so I have to believe I am missing a library or something on the VM








