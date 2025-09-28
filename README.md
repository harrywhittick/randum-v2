# randum-v2
A Python Pygame based random number generator. also its feature rich unlike v1.

How to install? 

As github only allows 25mb files, im forced to use google drive to upload this. here you go!

https://drive.google.com/file/d/14NVfSruwtklug7-Orjt8n3uCUX_WXgiO/view?usp=sharing

_**What's new?**_

for a start, (this is the coolest part) you can now enter your own max number without updating the app with pyinstaller 6 million times!
<img width="939" height="634" alt="image" src="https://github.com/user-attachments/assets/45204404-46cd-4381-b599-7a1eced980b0" />
next, ~~we~~ I added a second simple theme- white with orange accents. yay!

and the best part? bug fixes. 
(i found this myself because i'm the only person using this so far)

#1 clearing random.txt would **not** reset the counter in python.
<img width="941" height="695" alt="image" src="https://github.com/user-attachments/assets/cda648ae-5aa3-4871-a754-2b5c5f5d1727" />

i also made the window bigger. yay!



additional images:

<img width="941" height="686" alt="image" src="https://github.com/user-attachments/assets/5f884e4c-3aef-4ea3-8b51-1b5b8e9207cf" />
<img width="941" height="695" alt="image" src="https://github.com/user-attachments/assets/2989e95a-b425-4ec8-9d1f-4ba597cb683c" />



_**NOTES**_

Same as v1:

How to install
    You'll need Python for this. If you don't have it, install it from this link: https://www.python.org/downloads/release/python-3137/ (latest install as of 27/09/2025)
    Once that's installed, run this command in command prompt: pip install pygame pyinstaller
    Wait for that to finish, then unzip this file to a chosen place. Remember this.
    Double click the exe file and it'll show up! ** If for any reason you want to change the number its maxed too (base is 100000) do the following:**
    Open the python file included with notepad or (preferably) Notepad++ or Visual Studio Code
    Change this (line 31) number = random.randint(1, 100000) to random.randint(1, your_number_here)
    Save the file again (ctrl+s)
    Run pyinstaller --onefile random_number_1.0.py in command prompt IN THE DIRECTORY THAT YOU'VE INSTALLED THIS.
    Wait for that to finish, then it'll update the app. Run it again and the chosen max will be set. ** Security notes: **
    If a SmartScreen for security shows up, ignore it. This code is super simple.
    I've made this for simplicity, not for money/data. I don't care about hacking you.
