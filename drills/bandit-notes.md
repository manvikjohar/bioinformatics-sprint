# Bandit Notes

## Level 0 
- Command: `ssh`
- Takeaway: ssh creates encrypted connection between your computer and another machine. Combine with username @ ip address to shortlist location. port tells you which specific place to login within that location.

## Level 0 → 1
- Command: `ls`, `cat readme`
- Takeaway: `ls` lists files in the current folder; `cat` prints what's in the file.

## Level 1 → 2
- Command: `cat ./-`
- Takeaway: A filename starting with `-` gets treated as a flag unless you prefix it with `./`. Use Ctrl + D to conclude the command, so you can try the revised cat command

## Level 2 → 3
- Command: `cat ./- ""`
- Takeaway: A filename with spaces can be read as separate file names. Wrapping the filename in "" or '' treats it as a single file name

## Level 3 → 4 
- Command: `cat ./-` `cd` `ls -a`
- Takeaway: use the cd command to change the directory to the one you want, and use `-a` tag with ls to see all the files, even the ones hidden from you.

## Level 4 → 5
- Command: `ls -a` `cat ./-`
- Takeaway: currently stuck on parsing which one is the human readable file. Learned that you can use cat on multiple file names, now I have to decide which file contains human readable text. 
