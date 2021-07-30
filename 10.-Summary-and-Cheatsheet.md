## Summary

Reaching near the end of the vim tutorial, you should now have a solid grasp on how to work your way with any file in Vim. Understand that throughout this tutorial, I only wanted to cover the steps that you would use everyday while working with Vim. There's plenty more to cover if you're interested, but at this point you should be able to work with any file directly. 

## Cheatsheet

### Saving and Changes
| Command | Definition | Reminder |
|---|---|---|
|`:x`| Save the changes and exit (Vi's original save command. | Exit on impact. | 
|`:w`| Save the file and continue editing. | Witness my changes and continue. |
|`:wq`| Save the file and exit. | Witness my changes and quit.|
|`:q!`| Quit a file without saving any changes. | Get me outta here! |
| `u` | Removes the last addition you made. | undo. |
|`CTRL + r`| Redo a command (undo an undo). | Take control and redo my change. |
|`:tab`| Open a new tab in the terminal | Tap a tab for me |
|`gt`,`gT`| Move to the next tab, move to the previous tabs | Go towards, Go and Turn around |
|`:tab filename`| Open a new tab to edit a file already created | Tap a tab for filename |
|`:e filename`| Edit a file in the same terminal window (closes the current one) | Edit my file |

### Movement
| Command | Definition | Reminder |
|---|---|---|
|`h`| move left one space | hook left |
|`l`| move right one space | lunge right |
|`j`| move down one space | jump down |
|`k`| move up one space | knock up |
|`w`, `W` | Go to the beginning of a word, including the punctuation. Move without punctuation| walk to the window. Walk to the door.|
|`e`, `E` | Go to the end fo the line with punctuation. Go to the end of words without punctuation | end of the room. End of the house.|
|`b`, `B` | Jump back to the beginning of the word including punctuation. Move back to beginning of the word without punctuation| back of the line, back of the house. | 
|`{`, `}`| Go up a paragraph, go down a paragraph | Open up and close down |
|`gg`, `G`| Go to top of the page, go down the whole page | get going, Goodbye |
|`:num`| search for the line with line number | mode:search|
|`$`| Go to the end of the line | Got `$$` at the end of week!! |

### Insert 
| Command | Definition | Reminder |
|---|---|---|
|`i`, `I`| insert before cursor/ before line | I at the beginning, i can be anywhere |
|`a`, `A`| insert after cursor/ end of line | after me, At the end Append |
|`o`,`O`| Open new line below cursor/ Open new line above cursor | Keep it on the down l`o`w, Over my head |
| `J` | Join line below cursor to same line | Join me friend! |

### Deleting
| Command | Definition | Reminder |
|---|---|---|
|`x`,`X`| delete character right of cursor/ left of cursor | exit right, Xit left |
|`dd`| delete the current line your cursor is on | Delete and done |
|`d#`| delete the number of lines you put `#` that start from your cursor | Delete 3 or `3` |
|`cc`| cut the line your currently on and go into Insert mode | Cut and create |
|`r@`| Replace character on cursor with any character for `@` | Remove and replace |

### Copy and Paste
| Command | Definition | Reminder |
|---|---|---|
|`yy`| Yank or copy the current line your are on | You yank |
|`y#`| Yank a number of lines for `#`, including the cursor | Yank # of lines|

### Search and Replace
| Command | Definition | Reminder |
|---|---|---|
|`/pattern`| Search through pattern going forward on a document | Forward through|
|`?pattern`| Search a pattern going through backward | What did you say earlier? |
|`n`, `N`| While in search, allows you to go forward and backward, depending on pattern search | go `n`earth, follow `N`orth|
|`s/old/new/g`| Search a line with an old word or pattern and replace without confirmation | Section search old, out with old in with new global decree |
|`%s/old/new/g`| Search the entire document for old word or pattern and replace with new pattern | per section, replace the old with new global decree|
|`%s/old/new/gc`| Search the entire document for old word or pattern and replace with new pattern by confirmation | Per section, out with old in with new global decree by confirmation |
|`%s/old/new/gci`| Search the entire document for old word or pattern and replace with new pattern by confirmation case-insensitive | Per section, out with old in with new global decree by confirmation, no matter the case |
|`line#,line#s/old/new/g`| For lines numbers on `#`, replace old word or pattern with new pattern | Between these coordinates, find the spot and drop the treasure |
