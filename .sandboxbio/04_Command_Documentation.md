
# Section 1.7 – Accessing Command Documentation

As you begin working with the command line, you will encounter commands that are unfamiliar or difficult to remember. Fortunately, many commands include documentation that explains what they do and how to use them.

One way to access this documentation is through the `man` command.

The command `man` stands for **manual**. It displays documentation, commonly called a **manual page** or **man page**, for a specified command.

Learning how to access command documentation is an important skill in bioinformatics. You do not need to memorize every command or its available options. Instead, you should know how to find the information you need.

---

## Exercise 1: Accessing a Manual Page

### Guided Practice

Recall that the `pwd` command displays your current working directory. Let's explore the documentation available for this familiar command.

In the Terminal, type the following command and press Return:

`man pwd`

Notice that the Terminal now displays documentation rather than the usual command prompt.

You are viewing the manual page for the `pwd` command.

### Understanding a Manual Page

Locate the following three sections within the documentation:

- **NAME:** Provides the command name and a brief description of what it does.
- **SYNOPSIS:** Shows the general structure of the command, including available options.
- **DESCRIPTION:** Provides additional information about the command and how it can be used.

Take a moment to read the information provided in each section.

Notice that the SYNOPSIS section contains the following:

`pwd [OPTION]...`

Recall from Section 1.4 that options modify how a command behaves. The square brackets indicate that options are optional.

You do not need to understand every option listed in the documentation at this point.

### Navigating a Manual Page

While viewing a manual page, you can use your keyboard to move through the documentation.

Try each of the following:

1. Press the **Spacebar** to move forward through the documentation.
2. Press the **Down Arrow** three times to view additional information.
3. Press the **Up Arrow** three times to return to the previous position.

Notice how the information displayed in the Terminal changes as you navigate through the manual page.

### Exiting a Manual Page

To exit the manual page, press the lowercase `q` key.

The `q` key stands for **quit**. You do not need to press Return.

Notice that the normal command prompt reappears. You are now ready to enter another command.

**Remember:** While viewing a manual page, you are navigating documentation rather than entering commands at the shell prompt.

### Independent Practice

Now that you have learned how to access and navigate a manual page, try locating documentation for another command introduced in Section 1.4.

Complete the following tasks:

1. Open the manual page for the `whoami` command.
2. Locate the NAME, SYNOPSIS, and DESCRIPTION sections.
3. Read the DESCRIPTION section to determine what information the command provides.
4. Use the Spacebar and arrow keys to explore the documentation.
5. Identify at least one available command option.
6. Exit the manual page and return to the command prompt.
7. Execute the `whoami` command and observe its output.

Compare the output of the `whoami` command with what you learned from its manual page.

### Key Takeaway

You do not need to memorize every command or its available options. Knowing how to locate, navigate, and interpret command documentation will help you work more independently and confidently in bioinformatics.

### Check Your Understanding

Before revealing the answers, try answering the following questions:

1. What is the purpose of the `man` command?
2. What command would you enter to access the manual page for `whoami`?
3. What type of information is provided in the SYNOPSIS section of a manual page?
4. Which section provides additional information about what a command does and how it can be used?
5. Which key should you press to exit a manual page and return to the command prompt?
6. Why is knowing how to access command documentation an important skill in bioinformatics?

<details>
<summary>Reveal answers</summary>

1. The `man` command displays documentation for a specified command, commonly called a manual page or man page.

2. `man whoami`

3. The SYNOPSIS section shows the general structure of a command, including its options and arguments, when applicable.

4. The DESCRIPTION section provides additional information about what a command does and how it can be used.

5. Press the lowercase `q` key to exit the manual page and return to the command prompt. You do not need to press Return.

6. Knowing how to access command documentation allows you to learn unfamiliar commands, identify available options, troubleshoot problems, and work more independently without having to memorize every command.

</details>

