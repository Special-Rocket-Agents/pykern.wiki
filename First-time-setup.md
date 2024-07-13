# Cloning
This should be fairly simple.

You can either use the green code button and [Download ZIP](https://github.com/Special-Rocket-Agents/pykern/archive/refs/heads/main.zip), you can clone it somewhere using git or you can use GitHub CLI.

Where you cloned the repository should be the directory `pykern`. CD or go into that directory.

Voila! You now have a new Pykern setup. The only remaining part is the installation

# The packaging
First, we need to install some external required packages, this can be done using `pip`

In windows, you can simply run `pip install -r requirements.txt` while inside the Pykern directory.

> This might be more complex on Linux and MacOS, as you _might_ need to create a Virtual Environment or use your own package manager to install the prerequisite packages. Refer to what pip says and what it might instruct you to do

# Before the run
This will depend on what system you are running but below is a list of what you need to run in your shell/terminal:
- Windows: `py main.py`
- Linux and MacOS: `python3 main.py`
> Again, this might be more complex depending on if you have created a Virtual Environment or not, you might need to refer to the VENV's binary than the system-wide one

> A working internet connection is compulsory during Pykern's setup, your internet connection should be able to access <https://github.com> and its API to download the package manager.

:warning: **WARNING:** As ironic as it might sound, **DO NOT** run the setup script, it IS the setup script but it is only called and **can NOT** be run standalone.

# First run
## Install directory
![image](https://github.com/user-attachments/assets/73ad0661-7db6-4cd7-8929-b9b7a393a869)

If you see this screen, don't get excited yet, but it signifies that you have done all the steps correctly (hopefully).

Your installation directory will reside inside the Pykern directory, give it a name, I suggest `pykern` itself
## Username
![image](https://github.com/user-attachments/assets/b76c3664-178f-4015-8efe-ee71a1a78e55)

It's as obvious as it sounds, up to you to choose! `root` is always a good option, I'll go with `arezg`

## Automagic
![image](https://github.com/user-attachments/assets/c22c1a4f-983a-44b2-8a09-6b788fdeb4ca)

This step will automatically create the directories and detect if they've been created before.

Then it will download the SIP package manager to those directories, and unfortunately where everyone gets stuck, Keep calm, we will have a troubleshooting section

## Finish

![image](https://github.com/user-attachments/assets/16f597c2-a91f-4d78-8c17-caae2b7d52b7)

You should be kicked straight to the shell! If you see this, now's the time to get excited! Congratulations, you now have a working Pykern system installation infront of you!