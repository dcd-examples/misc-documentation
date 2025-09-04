
# Adding MySQL to Path on macOS

To add MySQL to your system's PATH variable on macOS, enabling you to run MySQL commands directly from the Terminal, follow these steps:

- **Identify your shell:** Determine whether your macOS system uses Zsh (the default for newer macOS versions) or Bash. You can check this by opening Terminal and running `echo $SHELL`. If the output contains `zsh`, you are using Zsh; if it contains `bash`, you are using Bash.
- **Locate the MySQL binary directory:** The standard installation location for MySQL binaries on macOS is `/usr/local/mysql/bin`. However, if you installed MySQL using a different method (e.g., Homebrew, XAMPP), the path might differ. Verify the correct path to your MySQL `bin` directory.
- **Edit your shell configuration file**

**For Zsh:** Open the `~/.zshrc` file using a text editor like Nano:

```
nano ~/.zshrc
```

**For Bash:** Open the `~/.bash_profile` file using a text editor like Nano:

```
nano ~/.bash_profile
```

**Add the MySQL path to the file:** Add the following line to the end of your shell configuration file, replacing `/usr/local/mysql/bin` with the actual path to your MySQL `bin` directory if it's different:

```
export PATH="/usr/local/mysql/bin:$PATH"
```

This line appends the MySQL `bin` directory to your existing `PATH` variable.

- **Save and close the file:**
    
    - In Nano, press `Ctrl+X`, then `Y` to confirm saving, and `Enter` to save the file.


- **Apply the changes:**
    
    Load the updated configuration into your current Terminal session:


**For Zsh**

```
source ~/.zshrc
```


**For Bash**

```
source ~/.bash_profile
```


**Verify the installation:** Confirm that MySQL commands are now accessible by running a simple command like:

```
mysql --version
```

This should display the installed MySQL version without a "command not found" error.