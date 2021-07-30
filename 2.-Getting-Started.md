## Installation

Vim should already be installed on your system. If not, go ahead and run the command `sudo apt install vim` to install the program on your system. The installation shouldn't take too long.

## A Poem through Vim

For learning how Vim works, were going to be working with a poem below on some of the commands. I included a couple of commands before we start diving into the different modes on the next section. Let's go ahead and start with the steps below.

- Create a new file by `vim filename`. I decided to name my file `asimplepoem.txt`. This will open a new blank terminal window for you.
- Copy the paste the text below from the poem <i>A Very Long Poem</i> by Marty S. Dalton into the terminal with `CTRL+SHIFT+V`.

```
This poem is very long
So long, in fact, that your attention span
May be stretched to its very limits
But that’s okay
It’s what’s so special about poetry
See, poetry takes time
We live in a time
Call it our culture or society
It doesn’t matter to me cause neither one rhymes
A time where most people don’t want to listen
Our throats wait like matchsticks waiting to catch fire
Waiting until we can speak
No patience to listen

But this poem is long
It’s so long, in fact, that during the time of this poem
You could’ve done any number of other wonderful things
You could’ve called your father
Call your father
You could be writing a postcard right now
Write a postcard
When was the last time you wrote a postcard?
You could be outside
You’re probably not too far away from a sunrise or a sunset
Watch the sun rise
Maybe you could’ve written your own poem
A better poem
You could have played a tune or sung a song
You could have met your neighbor
And memorized their name
Memorize the name of your neighbor
You could’ve drawn a picture
(Or, at least, colored one in)
You could’ve started a book
Or finished a prayer
You could’ve talked to God
Pray
When was the last time you prayed?
Really prayed?

This is a long poem
So long, in fact, that you’ve already spent a minute with it
When was the last time you hugged a friend for a minute?
Or told them that you love them?
Tell your friends you love them

…no, I mean it, tell them

Say, I love you

Say, you make life worth living
Because that, is what friends do
Of all of the wonderful things that you could’ve done
During this very, very long poem
You could have connected
Maybe you are connecting
Maybe we’re connecting
See, I believe that the only things that really matter
In the grand scheme of life are God and people
And if people are made in the image of God
Then when you spend your time with people
It’s never wasted
And in this very long poem
I’m trying to let a poem do what a poem does:
Make things simpler
We don’t need poems to make things more complicated
We have each other for that
We need poems to remind ourselves of the things that really matter
To take time
A long time
To be alive for the sake of someone else for a single moment
Or for many moments

Cause we need each other

To hold the hands of a broken person
All you have to do is meet a person
Shake their hand
Look in their eyes

They are you

We are all broken together
But these shattered pieces of our existence don’t have to be a mess
We just have to care enough to hold our tongues sometimes
To sit and listen to a very long poem
A story of a life
The joy of a friend and the grief of friend
To hold and be held
And be quiet

So, pray
Write a postcard
Call your parents and forgive them and then thank them
Turn off the TV
Create art as best as you can
Share as much as possible, especially money
Tell someone about a very long poem you once heard
And how afterward it brought you to them
```

## Saving in Vim

Before we start going overboard with changes and commands, let's first teach you how to save when you are working on a document in Vim. Vim gives us a couple of different options when it comes to saving. Throughout the tutorial, you'll be making myriad changes. Knowing how to save and undo changes can help with any headaches following along.

- Save your document by typing `:x` or `:wq` while on the document. This will save and exit your current terminal.
- If you want to keep you document open, then you can just save by using `:w`. Your current terminal window will stay open on the file but your changes will be kept in place.
- To exit a file without saving any changes, you can just use `q!`. That exclamation point tells the file that you want to get out this file now, no matter what you've done.

<br><kbd><img src="/docs/wiki/ViTimeimg/Savingdoc.png"><br><i>Figure 1.1: Saving doc and exiting.</i></kbd>

- Go ahead and make a copy of this file and call it `asimplepoem_backup.txt`. You should be able to do this by using the copy command

```console
cp asimplepoem.txt asimplepoem_backup.txt
```
We're making this file in case we need make any mistakes that we don't remember going through the tutorial. 

Now reopen your document using the command `vim poemname.txt`, or from the example above, `vim asimplepoem.txt` to bring the command interface back up for the next couple of lessons.

## Undo and Redo

Another important command you need to remember is knowing how to do an undo and a redo (also known as an undo an undo). 

Vim likes to keep you hands and modes in order. This helps prevent new users from clicking on every letter to figure out why you can't add information into your text file. There's several buttons that can take you into insert mode, visual mode, and others. 

When you need to undo a command, while in normal mode, you can just press `u`. Seems pretty easy to understand right? The letter `u` represents "undo". Now wheat do you think would be the redo option? It's not as clear as you think.

To make a redo edit, while in normal mode, use the combination `CTRL + r` to address a redo. Keep in mind that this is also performed in the normal mode, not in any other mode.

## Cheatsheet 

Through the tutorial, you will also be building up a cheatsheet that corresponds with all the different commands you've had the chance to exercise. You got a couple form saving and editing the file. 

| Command | Definition | Reminder |
|---|---|---|
|`:x`| Save the changes and exit (Vi's original save command. | Exit on impact. | 
|`:w`| Save the file and continue editing. | Witness my changes and continue. |
|`:wq`| Save the file and exit. | Witness my changes and quit.|
|`:q!`| Quit a file without saving any changes. | Get me outta here! |
| `u` | Removes the last addition you made. | undo. |
|`CTRL + r`| Redo a command (undo an undo). | Take control and redo my change. |