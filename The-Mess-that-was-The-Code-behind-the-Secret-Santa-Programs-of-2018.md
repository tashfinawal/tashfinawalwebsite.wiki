Hey, so this is just a brief explanation of what-the-heck was happening behind the scenes while we were all getting who we were the Secret Santa for. Although the back-end did not happen simultaneously in correspondence to the front-end stuff, all of it was still critical in making all of this happen. In the future, I would love to explore different methods to connect my front-end and back-end stuff to make it all more seamlessly connect and interact. Anyways, on with the show!

Please feel free to skip to the Back-End and Front-End headings if you want to skip the boring personal stuff!

# Personal
## Time
Admittedly, some of you are probably looking at this and wondering where I get all my time from. Truthfully, after I quit League of Legends, I had a ton of free time that I spent working on personal projects, school or work. This little Christmas project only took 15-30 hours of my life (difficult to keep track of time when I'm coding), but it was over the course of a month and a half. Now compare that to how often I would play league before, which was at least 2-5 hours a day. So I think I'm doing a lot better for time, because despite doing all this, I still have lots of leftover time to be productive with other stuff that isn't just for fun.
## Purpose
Why did I do all of this? Because I'm just an extra-nerd with too much time? Well actually... kinda. You see, the philosophy in my head is that you don't learn it until you apply it. For me that's typically through school projects and assignments. But I started teaching myself HTML and Javascript, which is programming used to make websites, and I realized that unless I had external objectives, I would never internalize what I was learning. It's been a few years since I taught myself Javascript and HTML, and along the way I became proficient with Python, which is a computer-based programming language, and so when the prospect of a project like this came into my head, I thought it would be a brilliant opportunity for me to develop and refine my skills if I could fuse my HTML, Javascript, CSS and Python into one neat venture that me and my friends could use. 

Thus came the Secret Santa project, simply just a fun way to make my coding abilities better. And I'll be honest, I am **very** glad I did this! Turns out my Javascript was absolutely trash, and it was nice refreshing up on it, and working with Python is always a pleasure. Plus, the satisfaction of seeing an end product and having others appreciate it is also refreshing from the everyday monotonous hustle and grind, y'know?
## Design Choices
_Why was every name given a key?_
Well, if you go to any website for Secret Santa, they can easily take the names and give who's who, and internalize all the data so that no one can ever find out who is whose Secret Santa. I could have done that, as I remarked earlier, but due to time constraints, I thought it better to approach this project with a "Blind Game Master" perspective than a "Masterless Game" perspective. This means that if I wanted, I could easily find out any name and who they are giving their presents to for both of the Secret Santa programs, and I could have even rigged the programs myself so certain people _only_ got certain other people. But I wanted to maintain total transparency, and that's where Github comes in: people can review my code and see that there's no flaws in it that could have changed the random outcome! Oh, and by choosing to assign 5-digit numbers to people's names, it made them a lot harder to identify, because I will easily recognize a person's name or even a word, but it's difficult to recognize and remember multiple 5-digit IDs. And so, when I would be working with the program, debugging and implementing the IDs, I would be using random numbers, which would mean nothing to me, and so I would be as blind as the rest of the group.

# Back-End
## Python
I'll go through this step by step, but remember, I wasn't able to deduce and figure this out on my first try; it took a lot of trial and error to get to these steps. Perhaps I could do a wiki on how I handle my problem-solving, but, for the sake of efficient reading, I am only going to touch on the steps I took.
1. First, imported modules that I would be needing, and this list only grew as I kept coding
1. Created several blank Plain Text Files that I would need for storing valuable information once the program was done running, and of course, I created more as I needed
1. Populated the "names" file with the strings of names my program would need (of course, this step can be done later)
1. Declared some variables that I would be using, such as a blank dictionary, list, and number holder
1. Opened the "names" file and exported all the names, put them into a list, turned the list into a tuple (which is an uneditable list)
1. Opened the "keys" file and for every name in the "names" tuple, I generated a random integer between 69000 and 70000 (so that all numbers would start with 69), and then wrote each key to the "keys" file
Re-opened the "keys" file and this time, I took all the keys and put them into a list
Using the "keys" list and "names" tuple, I was able to assign each key to a name

The beauty of the code is that it can be rerun with the same files again and again and there would be no problem; it would just keep re-writing over itself, so essentially I used dummy names and codes to test my program at every step. Another thing to note is that the program is brilliantly fast due to the strict coding style, which meant less bulky operating and choosing of faster operations.

# Front_End
## Javascript

## HTML