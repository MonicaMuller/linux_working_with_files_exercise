<p align="center">
<img src="https://i.imgur.com/IaocaW1.png" height="40%" width="60%" alt="Linux"/>
</p>

# Linux Exercise: Working with Files

In this exercise, I...

Credit to Colt Steele’s Udemy course, **The Linux Command Line Bootcamp: Beginner to Power User**, for providing both the exercise and the knowledge needed to complete it.
<br />

## The Commands

- `` — 
  - `` — 

## The Exercise

### Part 1

1. Use a command to print out the entire contents of the `poem.txt` file. Use an option so that the output also includes line numbers.
2. That is a headache to read all at once! Read poem.txt using `less` instead.
    - a. Scroll down one line at a time
    - b. Scroll up one line at a time
    - c. Scroll down one "page" at a time
    - d. Scroll up one "page" at a time
3. Search within `less` for the term "Dog". Can you find the line that contains it?
    - **BONUS:** Can you run a case-insensitive search? The poem contains both "dog" and "Dog" on separate lines.
4. Now it's time to do some research! Find the option to tell `less` to open with line numbers displayed. Open `poem.txt` this way.
5. Then find the "command" you can type into less to go to exactly 50% of the way through the file.
6. Use a command to find the number of words in `poem.txt`
7. Run a command to print out the first 4 lines of `poem.txt`
8. Run a command to print out the last 8 lines of `poem.txt`

### Part 2

1. Run a command to print out the lines in `purchases.txt` in reverse order (last line printed first)
2. Run a command to print out the lines in `purchases.txt`, sorted alphabetically.
3. Run a command to count the number of lines in `purchases.txt`
4. Run a command to print out the lines in `purchases.txt`, sorted by the price (the final column) in the dataset in REVERSE order (highest price to lowest price)

## What I Did

### Part 1

**1. Use a command to print out the entire contents of the `poem.txt` file. Use an option so that the output also includes line numbers.**
<p>
<img src="https://i.imgur.com/vMhqaNZ.png" height="100%" width="100%"/>
</p>

I used `man cat` to consult the manual page for the `cat` command, where I learned that the `-n` option numbers all output lines. I then used `cat -n poem.txt` to display the entire contents of the file in the terminal with line numbers.

<br />
<br />


**2. That is a headache to read all at once! Read `poem.txt` using `less` instead.**
<p>
<img src="https://i.imgur.com/cyLYMaI.png" height="100%" width="100%"/>
</p>

I used `less poem.txt` to view the contents of the file one screen at a time, allowing me to navigate through the text in parts rather than displaying the entire file at once.

I then practiced navigating through the file using the following keyboard shortcuts:

| Task | Keyboard Shortcuts |
| --- | --- |
| 2a. Scroll down one line at a time | `Down Arrow` or `j` |
| 2b. Scroll up one line at a time | `Up Arrow` or `k` |
| 2c. Scroll down one page at a time | `Page Down`, `Space`, or `f` |
| 2d. Scroll up one page at a time | `Page Up` or `b` |

<br />
<br />

**3. Search within `less` for the term "Dog". Can you find the line that contains it?**
<p>
<img src="https://i.imgur.com/DvGGRin.png" height="100%" width="100%"/>
</p>

I pressed `/` while viewing `poem.txt` in `less`, typed `Dog`, and pressed `Enter` to search for the term. Since the search was case-sensitive, it matched the capitalized instance of `Dog` and highlighted it in the text.

**BONUS: Perform a case-insensitive search to find both "dog" and "Dog".**
<p>
<img src="https://i.imgur.com/x9U46Tx.png" height="100%" width="100%"/>
</p>
<p>
<img src="https://i.imgur.com/lGZLn7Z.png" height="100%" width="100%"/>
</p>

I used `man less` to consult the manual page, where I learned that the `-I` option makes searches case-insensitive. This option can be specified when initially executing the `less` command or toggled by typing `-I` while already viewing the contents of a file. I used the latter method and searched for `Dog` again, allowing me to find both the lowercase instance of `dog` and the capitalized instance of `Dog`.

<br />
<br />

**4. Now it's time to do some research! Find the option to tell `less` to open with line numbers displayed. Open `poem.txt` this way.**
<p>
<img src="https://i.imgur.com/OyloXkZ.png" height="100%" width="100%"/>
</p>

I used `man less` to access the manual page for the `less` command and searched for the option that displays line numbers. After finding that `-N` displays a line number at the beginning of each line, I used `less -N poem.txt` to open the file with line numbers displayed, as shown in the terminal's title bar at the top of the screenshot.

<br />
<br />

**5. Then find the "command" you can type into `less` to go to exactly 50% of the way through the file.**
<p>
<img src="https://i.imgur.com/HtxIPIH.png" height="100%" width="100%"/>
</p>

I found this task a bit more challenging and used a combination of the `less` man page and Google to figure out how to accomplish it. After doing some research, I used `less -N poem.txt`, as shown in the terminal's title bar, to display the contents of the file with line numbers so I could identify which line I was taken to. I learned that typing a number followed by either `%` or `p` while viewing a file in less navigates to that percentage of the way through the file. I then typed `50%`, which took me to line 68.

<br />
<br />

**6. Use a command to find the number of words in `poem.txt`**
<p>
<img src="https://i.imgur.com/nPQSOpy.png" height="100%" width="100%"/>
</p>

I used `wc -w poem.txt` to count the number of words in the file. The `-w` option tells the `wc` command to display only the word count. The output confirmed that `poem.txt` contained 839 words.

<br />
<br />

**7. Run a command to print out the first 4 lines of `poem.txt`**
<p>
<img src="https://i.imgur.com/c9bsplZ.png" height="100%" width="100%"/>
</p>

I used `head -4 poem.txt` to display the first four lines of the file. By specifying `-4`, I was able to override the default behavior of the `head` command, which displays the first ten lines.

<br />
<br />

**8. Run a command to print out the last 8 lines of `poem.txt`**
<p>
<img src="https://i.imgur.com/PK9S6Bl.png" height="100%" width="100%"/>
</p>

I used `tail -8 poem.txt` to display the last eight lines of the file. Similar to `head`, the `tail` command displays ten lines by default, but specifying `-8` allowed me to display only the last eight lines.

<br />
<br />


### Part 2

**1. Run a command to print out the lines in `purchases.txt` in reverse order (last line printed first)**
<p>
<img src="https://i.imgur.com/f7eqb2f.png" height="100%" width="100%"/>
</p>

I first used `cat purchases.txt` to display the contents of the file in their original order so I would have a reference for comparison. I then used `tac purchases.txt` to display the lines in reverse order and compared the two outputs to confirm that the command worked as expected.

<br />
<br />

**2. Run a command to print out the lines in `purchases.txt`, sorted alphabetically.**
<p>
<img src="" height="100%" width="100%"/>
</p>

Lorem ipsum

<br />
<br />

**3. Run a command to count the number of lines in `purchases.txt`**
<p>
<img src="" height="100%" width="100%"/>
</p>

Lorem ipsum

<br />
<br />

**4. Run a command to print out the lines in `purchases.txt`, sorted by the price (the final column) in the dataset in REVERSE order (highest price to lowest price)**
<p>
<img src="" height="100%" width="100%"/>
</p>

Lorem ipsum

<br />
<br />

<p>
✨ Lorem ipsum
</p>
