# 1.6 Understanding Command Errors

When working in the Terminal, you will occasionally encounter error messages. This is a normal part of working with the command line. 

Error messages provide information that can help you identify what went wrong and determine how to correct the problem. 

In this section, you will intentionally produce common command-line errors, examine the resulting messages, and practice correcting the commands. 

## Exercise 1: Command Not Found

A common cause of command-line errors is misspelling a command. 

### Guided Practice

At the command prompt, type `whomai` and press Return.

### Observe

You should see an error message similar to:

`-bash: whomai: command not found`

If you are working in the Terminal on a Mac, you may instead see:

`zsh: command not found: whomai`

### Explanation

Although the wording differs between Bash and zsh, both error messages indicate that the shell could not find a command named `whomai`.

In this example, the command `whoami` was misspelled. 

Now type `whoami` and press Return. 

The correctly spelled command should display your current username. 

### Independent Practice

At the command prompt, type `pwwd` and press Return.

1. Examine the error message.
2. Identify why the command failed.
3. Correct the command and execute it successfully.
4. Observe the output.

### Key Takeaway

A `command not found` error indicates that the shell could not locate the command you entered. 

When you encounter this error, first check the spelling and capitalization of the command. 

### Check Your Understanding

1. What does a `command not found` error mean?
2. Why did the command `whomai` fail?
3. What is the correct command for displaying your current working directory?
4. Will Bash and zsh always display identical error messages?

<details>
<summary>Reveal answers</summary>

1. The shell could not locate the command you entered.
2. The command `whoami` was misspelled.
3. `pwd`
4. No. Different shells may use different wording to describe the same error.
</details>

<br>

---

## Exercise 2: No Such File or Directory

A command can be spelled correctly and still produce an error. 

For example, if you attempt to navigate to a directory that does not exist, the shell will display an error message. 

Unlike the error encountered in Exercise 1, the problem is not with the command itself, but with the directory specified as its argument. 

### Guided Practice

The `cd` command is used to change your current working directory. 

Before attempting to change directories, type `pwd` and press Return. 

Take note of your current working directory. 

At the prompt, type `cd BOOST_12345` and press Return. 

### Observe

You should see an error message similar to:

`-bash: cd: BOOST_12345: No such file or directory`

If you are working in the Terminal on a Mac, you may instead see:

`cd: no such file or directory: BOOST_12345`

### Explanation

In this example, `cd` is a valid command. However, the directory  `BOOST_12345` does not exist within your current working directory. 

The shell recognizes the command but cannot complete the requested action. 

### Verify Your Current Working Directory

Did the unsuccessful `cd` command change your current working directory?

To find out, type `pwd` and press Return. 

You should still be in the same working directory as before. 

Because the `cd` command failed, your current working directory did not change. 

The `pwd` command is a useful tool for verifying your location within the file system. 

### Independent Practice

1. Press the Up Arrow key twice (or until the unsuccessful `cd BOOST_12345` command appears at the prompt).
2. Edit the command so that it reads `cd .` and press Return.
3. Type `pwd` and press Return.
4. Examine the output.

In this example, the period (`.`) represents your current working directory. 

The corrected command executes successfully but leaves you in your current working directory. 

Notice that a successfully executed command does not always produce visible output. 

### Check Your Understanding

1. Why did `cd BOOST_12345` fail?
2. Did the unsuccessful command change your working directory?
3. Which command can you use to verify your current working directory?
4. What does the period (`.`) represent in `cd .`?
5. Does a successfully executed command always produce visible output?

<details>
<summary>Reveal answers</summary>

1. The specified directory does not exist within the current working directory.
2. No.
3. `pwd`
4. The current working directory.
5. No. Some commands execute successfully without displaying output.

</details>
