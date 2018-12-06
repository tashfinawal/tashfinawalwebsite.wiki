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

_Why does the website look so blocky and plain/lame?_
Yeah I don't blame you if your eyes hurt after looking at my website. Truth be told, I was focusing more on creating a functional website as soon as possible since I wanted to give people as much time to prepare their gifts for secret Santa! It's why I cut time from making my website more visually appealing, but I still tried to drop some nice things here and there like a splash of colour, some gifs and a banner too! But don't worry, in the coming months I plan to upgrade it's visuals and make it look more like a real website and not a plain text file.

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

### Problems
* As you may have noticed, I had to "re-open" the "keys" file. Now you may be asking, why didn't I just do that entire operation in one go? And the fact is, I tried. I searched online resources as well as Python's own "help" module, but for some reason I was not able to complete my operations in one go. I think it has something to do with the modes in which I was opening the file (reading vs writing) and how the "open file" module itself must have restrictions so that a user cannot do too many things at once lest there be a critical error.
* Another problem that I thought I had accounted for is giving someone their _own_ name from the draw. Here is the code:
`choosing = choice(recipient)`
    `if choosing != keys[i]:`
        `key_swap[keys[i]] = choice(recipient)`
This is something I thought my line handled: `if choosing != keys[i]:`. This means that if `choosing` (a variable I assigned to carry the recipient key) was not the same as the key in the `keys` list at the location of `i` (which would be a number between 0 and the max. number of keys), then `choosing` could be used as the recipient key and matched with the giver key. The recipient key in this case is the code for the person receiving the present, and as you can imagine, the giver key is the code for the person giving the present. `choice` is a module in Python that randomly picks an object from a list, or in this case, from my `recipient` list. Now if you look closely, the problem here is... I **already** assigned a random key to the variable `choosing` through `choosing = choice(recipient)`, and I checked if `choosing` was the same as the giver key, however, when I finally matched the giver key with the recipient key, I basically **chose a new random key** _without_ verifying if this new recipient key is the same as the giver key, this was done through this fatal line: `key_swap[keys[i]] = choice(recipient)`. Instead, here is what I should have done:
`choosing = choice(recipient)`
    `if choosing != keys[i]:`
        `key_swap[keys[i]] = choosing`
You can see from this that, now, the old recipient key, that was checked to see if it's the same as the giver key, is the one that is being used, **not a random new** recipient key. My OGAGBD group knows very well what happens when programmers don't properly debug, as since it was assigning a random new key without checking for duplicates, one of my friends got their own name, which was definitely embarrassing for me. I basically had to re-deal all the codes. Well now I am willing to bet my left and right kidneys, along with throwing my laptop in the garbage, that the program will never draw a duplicate again, and the code above shows why.

# Front-End
## Javascript

## HTML