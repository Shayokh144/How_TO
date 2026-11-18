# macOS Terminal Aliases: Zsh vs. Bash

When creating shortcuts (aliases) in your macOS terminal, you need to add them to the correct configuration file. The file you use depends on which "shell" (command-line interpreter) your Mac is currently using.

Starting with macOS Catalina (10.15) in 2019, Apple changed the default shell from **Bash** to **Zsh**.

## 1. How to Know if Your Mac Uses Zsh or Bash

To find out which shell you are currently using, open your **Terminal** app and run the following command:

```
echo $SHELL

```

**Understanding the output:**

* If the output is `/bin/zsh`, your Mac uses **Zsh**. You will configure aliases in `~/.zshrc`.

* If the output is `/bin/bash`, your Mac uses **Bash**. You will configure aliases in `~/.bash_profile` (or `~/.bashrc`).

## 2. How to Add an Alias in Zsh (`~/.zshrc`)

If your Mac uses Zsh, follow these steps to add an alias:

### Step 1: Open the configuration file

Open your terminal and open the `.zshrc` file in the `nano` text editor:

```
nano ~/.zshrc

```

### Step 2: Add your alias

Use your arrow keys to scroll to the bottom of the file. Add your alias using this format:

```
alias your_shortcut="your long command here"

```

*(Example: `alias update="brew update && brew upgrade"`)*

### Step 3: Save and Exit

1. Press `Control + O` (the letter O) to save.

2. Press `Return` (or `Enter`) to confirm the file name.

3. Press `Control + X` to exit nano.

### Step 4: Reload the configuration

Apply the changes to your current terminal window by running:

```
source ~/.zshrc

```

## 3. How to Add an Alias in Bash (`~/.bash_profile`)

*Note: On macOS, Bash primarily uses `~/.bash_profile` for terminal login sessions, though some setups might use `~/.bashrc`.*

### Step 1: Open the configuration file

Open your terminal and open the `.bash_profile` file:

```
nano ~/.bash_profile

```

### Step 2: Add your alias

Scroll to the bottom and add your alias exactly the same way as Zsh:

```
alias your_shortcut="your long command here"

```

### Step 3: Save and Exit

1. Press `Control + O` to save.

2. Press `Return` (or `Enter`) to confirm.

3. Press `Control + X` to exit.

### Step 4: Reload the configuration

Apply the changes to your current terminal window by running:

```
source ~/.bash_profile

```