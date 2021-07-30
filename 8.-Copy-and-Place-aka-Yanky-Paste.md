## Yanky Paste

Our next lesson is concerned with copying text and pasting it in your desired location. Most people who copy and paste will just use their mouse. More advanced users know how to `ctrl + c` and `ctrl + v`. Neither of those are useful for moving around working with vim without a mouse. This lesson will show you the shortcut and how it all works.

## New File

Because of how much information will both be moved around, I strongly recommend creating another copy of the original poem. For this lesson, I created one called `asimplepoemyankypaste.txt`

## Simple yank and paste

Being able to copy and paste around while in normal mode is an easy process to get used to. While you are in normal mode, you can start the copy, or yank, process by typing the letter `y`. Once you type `y`, you start the yanking process. 

For example, just like `dd`, if you use `yy`, this will yank the current line your cursor is on. If you add on to the command, such as `y3`, this will yank 4 lines, including the line your cursor is on. Using a number like `y4` is saying "I want to copy this line my cursor is on and the next 3 lines down."

For pasting, this can be accomplished with `p`. When you paste a yanked text, this will add a new line below your text. If you paste underneath a blank space, this will create a new line apart from your regular text.  

- On the poem, go all the way down to the last line of the file.
- Enter insert mode with `i` and type the following: <b>Finding laughter in chaos</b>.
- Exit insert mode and copy the new line with `yy`
- Find line 51 or the line saying <b>Say, you make life worth living.</b>
- While your cursor is on that line, paste with `p`.

<br><kbd><img src="/docs/wiki/ViTimeimg/yankypaste.png"><br><i>Figure 7.1: Yanky paste for the first time.</i></kbd>

- Go back down and remove the line you created at the end of the poem and delete it using `dd`.

Now we will add a couple of more lines to move in.

- Go back to the bottom of your screen with `G`.
- Start a new line with `o` and type in the following lines

```
A time with no meaning
Chores could have been done
Or write an email
So short anyone would read it
```
<b>Note</b> After adding these four lines, you should be at 104 lines if you are counting. If you are off by some lines, that's okay.

- Using `yy`, copy <b>A time with no meaning</b> and go to line 9 or <b>We live in a time</b> with your cursor on that line. 
- Paste with `p` so the new line is right below it.

<br><kbd><img src="/docs/wiki/ViTimeimg/firstlinepaste.png"><br><i>Figure 7.2: Pasting "A time with no meaning."</i></kbd>

- Go back down and now copy <b>Chores need to be done</b>.
- Move your cursor back to line 19 or the line `It’s so long, in fact, that during the time of this poem`.
- Paste with `p`.

<br><kbd><img src="/docs/wiki/ViTimeimg/secondtimepaste.png"><br><i>Figure 7.3: Second attempt with yanky paste</i></kbd>

Now as you can paste below your cursor, you can also paste above your cursor using the character `P`. We will do this for the last of the new lines.

- Copy the third line you created using `yy`.
- Find line 26 or the line <b>When was the last time you wrote a postcard?</b> with your cursor.
- Paste the new line above using `P`.
- Move back down and yank the last line you wrote.
- Find line 34 or <b>You could have played a song</b> and place your cursor there. 
- Paste the last line with `P`.

<br><kbd><img src="/docs/wiki/ViTimeimg/thirdtimepasting.png"><br><i>Figure 7.4: Third attempt at yanky paste.</i></kbd>

## Yanking and Pasting Multiple Lines

Instead of just yanking one line, you are also able to yank a number of lines. Otherwise why worry about yanking and pasting when you could just type in (hopefully) a short string. 

For this, we will want to make a new tab for our terminal. this way we can put in new text and grab it from there without having to worry about deleting the new lines we made below

- Make a new tab by typing in navigation mode `:tabe`. This will take you over to a new tab instantly.

<br><kbd><img src="/docs/wiki/ViTimeimg/newtab.png"><br><i>Figure 7.5: Creating a new tab.</i></kbd>

- Make another new tab by using the previous command `:tabe`. So you should have three tabs open after this, with the two new tabs called `[ No Name ]`.

I only have you open three tabs to see how navigating in between tabs works. To tab over to your previous window use `gT`.

- Use `gT` five times to get the hang of moving over.

To move to the next tab on your right, type `gt`.

- Tab over using `gt` five times as well.

<blockquote> You'll probably notice it's much easier tabbing over using <b>gt</b> than going back by using <b>gT</b>.</blockquote>

For now though we only want one extra tab open.

- Go over to your last tab you opened and close it with `:q!`.
- Move back to your first new tab and go into insert mode.
- Type in the following lines on your new tab.

```
Find people you lost contact with
Make an effort to see them
Ask how they are doing
How are their children
```

<br><kbd><img src="/docs/wiki/ViTimeimg/newtabwithtext.png"><br><i>Figure 7.6: New tab with text.</i></kbd>

- Move your cursor to the top of the text you made
- Type in `y3` to copy or yank all four lines.

<blockquote> When you are yanking multiple lines, your cursor will also grab the line you are currently on automatically. Using the previous command `y3` will grab the three lines below your cursor as well as the line with the cursor on it, so four lines total.</blockquote>

- Jump back over to your previous tab.
- Got back to line 47 or the line with <b>When was the last time you hugged a friend for a minute?</b>
- Paste the new lines above with `P`.

<br><kbd><img src="/docs/wiki/ViTimeimg/newyankytext.png"><br><i>Figure 7.7: Yanking new text.</i></kbd>

Notice how at the bottom, the terminal tells us four new lines were added. When you're adding any new content from a different file, it'll list down the action. Each time you've pasted a line you copied, you should get a confirmation message below.

For any new text we want to add for the poem, we will add it to the separate document instead of adding it to the bottom of the poem.

- Go down to the first line you first created with the four lines being  either line 109 or the line <b>A time with no meaning</b>.
- Delete the other four lines by typing `d3`. A message should appear below indicating how many lines got removed. Look at the screenshot below.

<br><kbd><img src="/docs/wiki/ViTimeimg/fourfewerlines.png"><br><i>Figure 7.8: Four fewer lines.</i></kbd>

Now jump back to your new tab. There's two more blocks I want you to produce in the new tab that you will yank and paste on the other terminal.
Block 1

```
Instead of reading this mind-numbing poem
Write down your dreams
Have you accomplished them?
Look at the goals you set
```
Block 2

```
Listen to the wind
Sense the atmosphere
Live within the moment

```

<br><kbd><img src="/docs/wiki/ViTimeimg/Blockquotes.png"><br><i>Figure 7.9: Block quotes.</i></kbd>

- Yank the first block quote lines with `y3`. This should yank those four lines
- Find line 70 or the line <b>A long time</b>.
- Paste with `p`.
- Make a new space at the beginning and ending of the quote as well. You should have the new screen below.

<br><kbd><img src="/docs/wiki/ViTimeimg/blockquote1.png"><br><i>Figure 7.10: First block quote.</i></kbd>

Now go back over to your other tab and go to the second quote you wrote.

- Yank the second quote block and go back to your poem tab.
- Find line 102 or the line <b>Create art as best as you can</b>.
- Paste the line with `P`. Format the lines so the block lines are by themselves like below.

<br><kbd><img src="/docs/wiki/ViTimeimg/blockquotes2.png"><br><i>Figure 7.11: Second block quote.</i></kbd>

After this lesson, you should have a good understanding on how to yank and paste text from both your terminal as well as changing in between tabs. You've got more added to your cheat sheet below.

## Cheatsheet

| Command | Definition | Reminder |
|---|---|---|
|`:x`| Save the changes and exit (Vi's original save command. | Exit on impact. | 
|`:w`| Save the file and continue editing. | Witness my changes and continue. |
|`:wq`| Save the file and exit. | Witness my changes and quit.|
|`:q!`| Quit a file without saving any changes. | Get me outta here! |
| `u` | Removes the last addition you made. | undo. |
|`CTRL + r`| Redo a command (undo an undo). | Take control and redo my change. |
|`h`| move left one space | hook left |
|`l`| move right one space | lunge right |
|`j`| move down one space | jump down |
|`k`| move up one space | knock up |
|`i`, `I`| insert before cursor/ before line | I at the beginning, i can be anywhere |
|`a`, `A`| insert after cursor/ end of line | after me, At the end Append |
|`x`,`X`| delete character right of cursor/ left of cursor | exit right, Xit left |
|`dd`| delete the current line your cursor is on | Delete and done |
|`d#`| delete the number of lines you put `#` that start from your cursor | Delete 3 or `3` |
|`cc`| cut the line your currently on and go into Insert mode | Cut and create |
|`w`, `W` | Go to the beginning of a word, including the punctuation. Move without punctuation| walk to the window. Walk to the door.|
|`e`, `E` | Go to the end fo the line with punctuation. Go to the end of words without punctuation | end of the room. End of the house.|
|`b`, `B` | Jump back to the beginning of the word including punctuation. Move back to beginning of the word without punctuation| back of the line, back of the house. | 
|`{`, `}`| Go up a paragraph, go down a paragraph | Open up and close down |
|`gg`, `G`| Go to top of the page, go down the whole page | get going, Goodbye |
|`:num`| search for the line with line number | mode:search|
|`$`| Go to the end of the line | Got `$$` at the end of week!! |
|`yy`| Yank or copy the current line your are on | You yank |
|`y#`| Yank a number of lines for `#`, including the cursor | Yank # of lines|
|`:tab`| Open a new tab in the terminal | Tap a tab for me |
|`gt`,`gT`| Move to the next tab, move to the previous tabs | Go towards, Go and Turn around |
|`:tab filename`| Open a new tab to edit a file already created | Tap a tab for filename |
|`:e filename`| Edit a file in the same terminal window (closes the current one) | Edit my file |

