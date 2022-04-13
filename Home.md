Welcome to the ActivationTW wiki!

Go to the Sidebar for the information you need, or scroll down.

# Setup.sh executable problems
If you are running Unix-like Operating Systems like Linux, BSD or MacOS, you might have to make Setup.sh executable, because github doesnt save unix permissions, so yeah, a reminder.

## Also, here's a detailed explanation why:

Reminder that github that inherits some git features, and this one of them thats why "git" also applies here.

Its because of some git stuff that makes it so that unix permissions are not saved due to git realizing that it probably wont work on other computers running something that cant or dont know how to decode it.

So its not saved, at least not by default, after researching there was this one thread, that said that .git_cache_meta stored file permissions, but i realized that with releases i could make versions for computers with different functionality, but with the source code, it affects everything. 

And its the source code, not meant for using as the app, but rather for development, and usually, people will know that you need to make the .sh file executable, and even if, its listed in the readme, if they didnt know it before.

Also, the reason that releases work, is because, .tar.gz, .zip, and others, they usually save unix permissions unlike git. Because it can be specific unlike git which is like a centralized repository, where others would work on it, then make releases of it on a hosting website.

# Dolphin File Manager on Linux
For some reason, there's this weird behavior that breaks Environment.Exit by... not exiting, it does work by running open in terminal on the folder, none work, the opening by clicking and selecting execute or run in konsole or any terminal... Weird Behavior, that i am not sure i can fix..

**Open in Konsole works now too, just not the other one**

**I did fix it, now at least, just by placing an exit command that worked...**