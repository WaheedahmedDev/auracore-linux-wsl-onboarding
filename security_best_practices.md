# File Security Basics: Permissions and Your Home Directory

This is the second part of your onboarding guide. Once WSL is running, there are two security habits to learn early: how to **read file permissions**, and **where to keep your data**. Both take only a few minutes, and both will save you trouble later.

---

## 1. Reading Permissions with `ls -l`

Every file and folder in Linux has a set of rules about **who** can do **what** with it. You can see those rules with the `ls` command and the "long format" flag:

```bash
ls -l
```

The output looks something like this:

```text
-rw-r--r-- 1 trainee trainee 4096 Oct 12 10:00 sensor_data.csv
drwxr-xr-x 2 trainee trainee 4096 Oct 12 10:05 models
```

Look at the block of 10 characters at the far left, for example `-rw-r--r--`. That's the permission string. It looks like noise at first, but it breaks into four simple parts.

### The three rights: read, write, execute

| Letter | Meaning | What it lets you do |
|---|---|---|
| `r` | **Read** | Open and view the file (or list a folder's contents) |
| `w` | **Write** | Change or delete the file (or add files to a folder) |
| `x` | **Execute** | Run the file as a program (or enter a folder) |
| `-` | *(nothing)* | That right is not given |

### How to split the 10 characters

```text
 -   rw-   r--   r--
 |    |     |     |
 |    |     |     +-- Characters 8-10: Others (everyone else on the system)
 |    |     +-------- Characters 5-7: Group
 |    +-------------- Characters 2-4: Owner (you)
 +------------------- Character 1: file type
```

- **Character 1: the type.** A dash (`-`) is a regular file. A `d` is a directory (folder).
- **Characters 2-4: the Owner.** What you can do with it.
- **Characters 5-7: the Group.** What people in your assigned user group can do.
- **Characters 8-10: Others.** What everyone else on the system can do.

### Let's decode the two examples

**`-rw-r--r--` (sensor_data.csv)**

- `-` is a regular file.
- `rw-` means the owner can read and write.
- `r--` means the group can only read.
- `r--` means others can only read.

So you can edit this dataset, and everyone else can look at it but not change it.

**`drwxr-xr-x` (models)**

- `d` is a directory.
- `rwx` means the owner can read, write and execute (enter the folder, add or change files).
- `r-x` means the group can read and execute, but not write.
- `r-x` means others can read and execute, but not write.

### Try it yourself

```bash
cd ~
ls -l
```

Pick any file and decode its permission string using the table above. Once you can do that, you always know who has access to your datasets and training scripts.

> **Tip:** You can combine flags. `ls -la` shows the same detailed view, plus hidden files.

---

## 2. Security Guideline: Keep Your Data in `/home`

### The big picture

In Linux, the whole file system is a single tree. The very top of it is the **root** directory, written as a single forward **slash** (`/`). Every folder on the system lives somewhere under it.

As an AuraCore trainee, you have your own isolated workspace at:

```text
/home/your_username
```

### The rule

> **All sensitive data, IoT datasets and training models must be stored exclusively inside your own `/home` directory. Never store them in the root directory (`/`) or in system-level folders.**

### Why this rule exists

**1. Security and isolation**

Files in your `/home` directory automatically get the right ownership and permissions, the same kind you just learned to read with `ls -l`. That protects your data from other users on the system. If you put sensitive files outside this protected area, they lose that protection. They could end up readable or executable by other users and by other system processes, even though you never intended that.

**2. System stability**

The root directory and its subfolders (such as `/bin`, `/etc` and `/var`) hold critical operating system files. Saving files, running scripts or changing things there by accident can permanently break your WSL environment. If that happens, you'd have to reinstall and you could lose your work.

### A simple way to remember it

- `/home/your_username` is your house. Keep your things inside it.
- `/` (root) and folders like `/etc` are the building's machine room. Leave it alone unless you're an administrator.

### Quick habit check

Run these two commands at the start of a session:

```bash
pwd
cd ~
```

`pwd` shows where you are, and `cd ~` takes you straight back home. If `pwd` prints something that doesn't start with `/home/your_username`, move home before you create or save anything.

---

## Summary Checklist

- [ ] I can run `ls -l` and find the 10-character permission string
- [ ] I know what `r`, `w` and `x` mean
- [ ] I can tell the owner, group and others apart in the string
- [ ] I store all sensitive data and models in `/home/your_username`
- [ ] I never save my own files in the root directory or in system folders like `/etc`

Questions about any of this? Post them in `#bootcamp-support`. Nobody will think a question is silly, because everyone is new to it.
