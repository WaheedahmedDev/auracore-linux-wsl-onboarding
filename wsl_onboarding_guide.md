# Welcome to AuraCore Boot Camp: Your First Steps in the Terminal

**Subject:** Getting ready for next week: set up Linux on your laptop (30 minutes, step by step)

Hi everyone,

Welcome to AuraCore Technologies! We're really glad you're joining the AI & Machine Learning Boot Camp. Before we get to IoT devices and connected infrastructure, we want everyone to start from the same solid footing, and that starts with the operating system our servers run on.

Most of you have only worked with Windows, where you click on folders and icons. That's completely normal. On our servers, you'll work with a **command line interface** instead: a window where you type short instructions and the computer answers back. It looks strange for about a day. After that it feels fast.

A bit of background so the "why" makes sense: our servers run Linux, which is **open source**. That means its code is public, and thousands of people around the world read it, test it, and improve it. Linux is also closely related to Unix, an older system it was inspired by, which is why it's so stable and why we trust it.

Your company laptop runs Windows, so we use the **Windows Subsystem for Linux (WSL)**. It's a feature that lets you run a real Linux environment inside Windows, with no second computer and no complicated setup.

Nobody expects you to memorize anything here. Follow the steps in order and you'll be fine.

---

## Part 1: Set Up WSL (3 steps)

### Your checklist

- [ ] **Step 1: Open PowerShell as Administrator**
- [ ] **Step 2: Install WSL**
- [ ] **Step 3: Restart and launch Linux**

### Step 1: Open PowerShell as Administrator

1. Click the Windows **Start** menu.
2. Type `PowerShell`.
3. Right-click **Windows PowerShell** and choose **Run as administrator**.
4. If Windows asks "Do you want to allow this app to make changes?", click **Yes**.

### Step 2: Install WSL

In the blue PowerShell window, type this command and press **Enter**:

```bash
wsl --install
```

This turns on the Windows features WSL needs and downloads the default Linux distribution (Ubuntu). It can take a few minutes, so let it finish.

### Step 3: Restart and launch Linux

1. Restart your laptop. This part matters, because the changes only apply after a restart.
2. Once you're logged back in, open the Start menu and search for **Ubuntu**. You can also type `wsl` in a normal terminal window.
3. The first time it opens, Ubuntu will ask you to choose a **username** and a **password**. Pick something you'll remember. When you type the password, nothing appears on screen, not even dots. That's normal, so just type it and press Enter.

When you see a line ending in `$`, you're in. This is your **command line interface**, and it's waiting for your first command.

> **Stuck?** Don't worry. Post the exact error message in `#bootcamp-support` and the Infrastructure team will help.

---

## Part 2: Where Am I? Understanding the File System

In Windows, your files live on drives like `C:\`. Linux works differently. Everything sits in one big tree that starts at a single point called the **root** directory, written as a single forward **slash** (`/`).

Two things to know:

- **Root (`/`)** is the very top of the tree. Everything on the system lives under it. Unless you're an administrator, you shouldn't change anything here.
- **Home (`~`)** is your personal workspace, usually at `/home/your_username`. This is where your boot camp projects, datasets and scripts belong. Whenever you open WSL, you start here.

One small difference from Windows: Linux separates folders with a forward slash (`/`), while Windows uses a backslash (`\`).

Two commands will help you find your way around:

```bash
pwd          # shows which folder you're in right now
cd ~         # takes you back to your home directory from anywhere
```

---

## Part 3: Looking Around with `ls`

The `ls` command (short for "list") shows you what's inside the folder you're currently in. Try it:

```bash
ls
```

You'll see a list of files and folders. But `ls` on its own doesn't show everything.

### Finding hidden files with `ls -a`

In Linux, any file or folder whose name starts with a dot (for example `.bashrc`) is **hidden** by default. These are usually important configuration files, so you'll want to know how to find them.

To reveal them, add the `-a` flag. The `a` stands for "all":

```bash
ls -a
```

Now you'll see the hidden files too, such as `.bashrc`. Compare the two outputs side by side. That's the quickest way to understand it.

You can also combine flags. `ls -la` gives you a detailed list that includes hidden files. We'll look at the detailed part in the security guide that comes with this email.

---

## Part 4: Getting Help When You're Stuck

Here's a secret: professionals don't remember every command either. They know where to look. Linux has help built in, and you have two options:

| Tool | Use it when... | Example |
|---|---|---|
| `--help` | You need a **quick syntax check**, a short reminder of what flags exist | `ls --help` |
| `man` | You need a **detailed manual**, the full explanation of everything a command can do | `man ls` |

### Quick reminder with `--help`

Add `--help` after any command and you get a short summary printed straight to your screen:

```bash
ls --help
```

### Full manual with `man`

Type `man` (short for "manual") followed by the command name. This opens a reading view with every option explained:

```bash
man ls
```

Use the arrow keys to scroll. **Press `q` to quit** and return to your prompt. Lots of beginners get stuck here the first time, so it's worth remembering now.

A good rule of thumb: try `--help` first, and reach for `man` when you want the whole story.

---

## Your Quick Reference

| Command | What it does |
|---|---|
| `wsl --install` | Installs WSL (run once, in PowerShell as Administrator) |
| `pwd` | Shows your current folder |
| `cd ~` | Goes to your home directory |
| `ls` | Lists files and folders |
| `ls -a` | Lists everything, including hidden files |
| `ls --help` | Quick syntax reminder |
| `man ls` | Full manual (press `q` to exit) |

---

## Before Day One

1. Complete the 3-step setup above and make sure Ubuntu opens.
2. Run `pwd`, `ls` and `ls -a` once, just to see what they show.
3. Read the second part of this guide, **security_best_practices.md**. It explains file permissions and why your data must stay in your home directory.

If you get through all of that, you're ahead of the game. If you hit a wall, ask. Everyone in the cohort is learning this for the first time, and the team is happy to help.

See you next week!

Best regards,
Elena Rostova
Infrastructure & Training

**Helpful links:**
- [Install Linux on Windows with WSL (Microsoft)](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Command line for beginners (Ubuntu)](https://ubuntu.com/tutorials/command-line-for-beginners)
