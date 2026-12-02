# 1.6 Understanding Command Errors

When working in the Terminal, you will occasionally encounter error messages. This is a normal part of working with the command line. 

Error messages provided information that can help you identify what went wrong and determine how to correct the problem. 

In this section, you will intentionally produced common command-line errors, examine the resulting messages, and practice correcting the commands. 

## Excercise 1: Command Not Found

A common cause of command-line errors is misspelling a command. 

### Guided Practice

At the command prompt, type 'whomai' and press Return.

### Observe

You should see an error message similar to:

'bash: whomai' command not found'

If you are working in the Terminal on a Mac, you may instead see:

'zsh: command not found: whomai'

### Explanation

Although the wording differs between Bash ans zsh, both error messages indicate that the shell could not find a command named 'whomai'.

In this example, the command 'whoami' was misspelled. 

Now type 'whoami' and press Return. 

The correctly spelled command should display your current username. 

### Independent Practice

At the command prompt, type 'pwwd' and press Return.

1. Examine the error message.
2. Identify why the command failed.
3. Correct the command and execute it successfully.
4. Observe the output.

### Key Takeaway

A 'command not found' error indicates that the shell could not locate the command you entered. 

When you encounter this error, first check the spelling and capitalization of the command. 

### Check Your Understanding

1. What does a 'command not found' error mean?
2. Why did the command 'whomai' fail?
3. What is the correct command for displaying your current working directory?
4. Will Bash and zsh always display identical error messages?

<details>
<summary>Reveal answers</summary>

1. The shell could not located the command you entered.
2. The command 'whoami' was misspelled.
3. 'pwd'
4. No. Different shells may use different wording to describe the same error.
<details>
  
</details>
