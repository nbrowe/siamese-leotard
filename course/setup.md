# Day-one setup

Before you start Module 1, you'll need Git set up on your computer and a way to sign in to GitLab. This takes about half
an hour, and you only do it once on each computer.

On Windows, run every command on this page in Git Bash.

Items marked **Confirm** depend on your network. Your instructor can tell you the answer.

## 1. Check your version of Git

```bash
git --version
```

You need version 2.27 or later. If yours is older, or Git isn't found, look for your computer here:

| Computer | What to do |
|---|---|
| RHEL 7 | Run `scl enable rh-git227 bash`, then check again. If that works, add `source scl_source enable rh-git227` to the end of your `~/.bashrc` file, so you get the newer version every time. **Confirm** |
| RHEL 9 | Ask your administrator to install the `git` package. |
| Windows | Make sure you're in Git Bash and not in Command Prompt. |

## 2. Tell Git who you are

Git puts your name and email address on every commit. Use the email address from your GitLab account, so that GitLab
can tell which commits are yours:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 3. Choose sensible settings

```bash
git config --global core.autocrlf input
git config --global pull.rebase false
```

- **The first line** keeps Windows line endings out of your projects. Windows and Linux mark the end of a line
  differently, and mixing them makes it look like every line in a file has changed.
- **The second line** tells `git pull` to merge when you and a coworker both have new commits. Without it, newer versions
  of Git stop and ask you to choose.

Git sometimes opens an editor, and by default it's Vim. If you use VS Code, you can have Git open that instead:

```bash
git config --global core.editor "code --wait"
```

## 4. Create an SSH key

An **SSH key** lets you sign in to GitLab without typing a password. It has two halves. The public half goes to GitLab, and
the private half stays on your computer.

1. Run `ls ~/.ssh`. If you see a file called `id_rsa.pub`, you already have a key, so go to step 3.
2. Create a key. Press Enter to accept the suggested location, then choose a passphrase:

    `ssh-keygen -t rsa -b 4096`

    This type of key also works on computers that use stricter government security settings, known as FIPS mode.

3. Show the public half, then copy all of it:

    `cat ~/.ssh/id_rsa.pub`

4. In GitLab, select your avatar, then **Edit profile**. Select **Access > SSH keys**, then **Add new key**.
5. Paste the key, give it a title such as "Work laptop", and select **Add key**.

**Never share the file called `id_rsa`.** It's the private half. Only the file that ends in `.pub` is safe to copy.

Now check that it works:

```bash
ssh -T git@gitlab.example.com
```

The first time, SSH asks whether you trust the server. Compare the fingerprint it shows with the one from your
administrator, then type `yes`. **Confirm** You should see a message that welcomes you by name.

## 5. Set up certificates, if you need to

You can skip this if you use SSH, as this course does. If you use an address that starts with `https://` and Git complains
about a certificate, your computer doesn't recognize your network's own certificates yet. Ask your administrator for the
certificate file, then tell Git where it is: **Confirm**

```bash
git config --global http.sslCAInfo /path/to/certificates.pem
```

You may find advice online to turn off `http.sslVerify`. Don't. It hides the warning by removing the protection.

## 6. Set up VS Code

VS Code finds Git by itself. Open a folder that contains a Git project, select **Source Control** on the left, and check that
it lists your changes.

Git also comes with a simple window of its own, which some people find handy for choosing what to commit. Run `git gui` to
try it. This course doesn't use it.

## 7. Make your first push

This creates a small project that belongs only to you, and proves that everything works.

1. In GitLab, select **Create new** in the upper-right corner, then **New project/repository**, then **Create blank
   project**.
2. Name it `practice`. Under **Project URL**, choose your own name. Select **Initialize repository with a README**, then select
   **Create project**.
3. On the project's page, select **Code** and copy the SSH address. Use it in the first command here:

```bash
git clone git@gitlab.example.com:your-name/practice.git
cd practice
echo "I'm learning Git." >> README.md
git add README.md
git commit -m "Say what this project is for"
git push
```

Refresh the project's page in GitLab. If you can see your sentence, you're ready for
[Module 1](01-getting-familiar-with-git.md), which explains what you just did.

## If something went wrong

| What happened | What to do |
|---|---|
| "Permission denied (publickey)" | GitLab doesn't recognize your key. Check that you copied all of the `.pub` file in step 4. |
| "Host key verification failed" | You didn't type `yes`, or the server has changed. Ask your administrator before you go further. |
| "Could not resolve hostname" | The server's address is wrong, or you aren't on the right network. |
| "Please tell me who you are" | Go back to step 2. |
| Git still says it's an old version on RHEL 7 | Open a new terminal, so that it reads your `~/.bashrc` file again. |
