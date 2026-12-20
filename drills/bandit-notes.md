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
- Command: `cat ./-`, `cd`, `ls -a`
- Takeaway: use the cd command to change the directory to the one you want, and use `-a` tag with ls to see all the files, even the ones hidden from you.

## Level 4 → 5
- Command: `file <filename>`, `ls -a`, `cat ./-`
- Takeaway: To classify which files are human readable files, use the file command to find the file type.

## Level 5 → 6 
- Command: `find -size <size>c`
- Takeaway: you can use the -size flag to find files across directories with that exact size, using c for bytes. Though k, m, and G can also be used

## Level 6 → 7
- Command: `find -group <group> -user <user> -size <size>c`, `cd /`
- Takeaway: multiple find flags can be linked together for more specific finding. Use `cd /` to access var directory and find there (as specified "somewhere in the server")

## Level 7 → 8
- Command: `grep "text" <filename>`
- Takeaway: grep can be used to locate specific words in text files.

## Level 8 → 9
- Command: `sort <filename>` `uniq -u`
- Takeaway: uniq can be used to check for repeating files, but only checks for adjacent lines. Use alongside sort with the `|` to check for lines across the whole file, and use `-u` flag to print lines that only occur once.

## Level 9 → 10 
- Command: `string <filename>`, `|`, `grep "text"`
- Takeaway: string can be used to find human readable sequences in a file, and by using a pipe (`|`) you can use one line to do multiple commands (in this case using grep to filter for the exact characters needed)

## Level 10 → 11 
- Command: `base64 -d <filename>`
- Takeaway: base64 encodes binary data or plain text into ASCII string format. The `-d` flag can be used to de-encode a file that is base64 encoded.

## Level 11 → 12 
- Command: `tr SET1 SET2`, `echo ""`
- Takeaway: `tr` can be used to transform strings based on the transformation rules given by the set1 to set2. You can combine multiple sets by writing them together, and a transformation sometimes requires to split the alphabet set into two, rather than one continuous ones if the order is being changed.

## Level 12 → 13 
- Command: ` xxd -r data1.txt | base64`
- Takeaway: Currently stuck on solving the whole problem, but xxd -r can be used to reverse the hexdump back into a binary file, and I'm thinking strings or base64 can be used to find the exact password. Notes for later, gzip is better for quick file compression and bzip2 is better for further compression.
