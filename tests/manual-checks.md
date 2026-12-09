# Manual checks

The scripts in this folder test the labs and the website. These checks need a person.

## Windows

Run this in Git Bash, from the `railcar` folder:

```bash
tests/test-labs.sh
```

Labs whose tools aren't installed should say so, and every line should start with `pass`. If one doesn't, save the output of these commands with it:

```bash
git --version
bash --version
tests/test-labs.sh > lab-results.txt 2>&1
```

If Python and its `markdown` package are installed, also run `tests/test-build.sh`.

## Quiz answers

Run `python3 build.py`, then open `public/01-getting-familiar-with-git.html` in Firefox. In GitLab, open
`course/01-getting-familiar-with-git.md`.

| # | Do this | Expected result | Firefox | GitLab |
|---|---|---|---|---|
| 1 | Scroll to **Check yourself** | The answers are hidden behind **Show the answers** | | |
| 2 | Select **Show the answers** | A numbered list with bold letters appears, not raw Markdown | | |
| 3 | Close the answers, then open the print preview | The answers are shown on the page | | n/a |
| 4 | Close the print preview | The answers are hidden again | | n/a |

## VS Code

Run this once each on RHEL 9 and Windows 11. Start with a fresh lab:

```bash
./labs/lab reset upstream-conflict
code ~/railcar-labs/upstream-conflict/work
```

| # | Do this | Expected result | RHEL 9 | Win 11 |
|---|---|---|---|---|
| 1 | Select **Source Control** | `braking.adb` and `test_braking.adb` are under **Changes** | | |
| 2 | Select `braking.adb` | Both versions are shown side by side | | |
| 3 | Select the branch name in the bottom left corner, then **Create new branch**, and enter `wet-track` | The name changes to `wet-track`, and both files are still under **Changes** | | |
| 4 | Select **+** beside **Changes**, type a message, and select **Commit** | The button changes to **Publish Branch** | | |
| 5 | In the terminal, run `git fetch`, then `git merge --no-edit origin/main` | `braking.adb` is under **Merge Changes** | | |
| 6 | Select the file, then **Resolve in Merge Editor** | Both versions and a result are shown | | |
| 7 | Combine the two lines, then select **Complete Merge** | The file moves to **Staged Changes** | | |
| 8 | In the terminal, run `./test.sh` | All three tests pass | | |
| 9 | Select **Commit**, then **Publish Branch** | `./labs/lab check upstream-conflict` passes | | |

If a name on the screen doesn't match, update the VS Code section of the module.

## Git GUI

Run this once each on RHEL 7, RHEL 9, and Windows 11 (Git Bash). It takes about
10 minutes per machine and uses a throwaway repo, so it can't affect real work.

### Setup

On RHEL 7, first confirm that `git --version` reports 2.27 or later.

```bash
mkdir ~/git-gui-test && cd ~/git-gui-test
git init --bare server.git
git clone server.git work
cd work
git symbolic-ref HEAD refs/heads/main
git config user.name "GUI Test"
git config user.email "gui-test@example.com"
git config core.autocrlf false
seq 1 20 > notes.txt
git add notes.txt
git commit -m "Add notes"
git push -u origin main
```

### Tests

Run the commands in a terminal inside `~/git-gui-test/work`. Mark each result
pass or fail.

| # | Do this | Expected result | RHEL 7 | RHEL 9 | Win 11 |
|---|---|---|---|---|---|
| 1 | Run `git gui &` | The window opens and shows `main` as the current branch | | | |
| 2 | Run `sed -i -e 's/^1$/one/' -e 's/^20$/twenty/' notes.txt`, then press F5 in Git GUI | `notes.txt` is under Unstaged Changes, and its diff has two separate changes | | | |
| 3 | Right-click the first change and choose **Stage Hunk For Commit** | `notes.txt` is in both the Unstaged and Staged lists | | | |
| 4 | Enter the message `Change line 1` and click **Commit** | `git show` contains only the line 1 change | | | |
| 5 | Click the icon beside `notes.txt`, then commit it as `Change line 20` | `git status` reports a clean working tree | | | |
| 6 | Select **Amend Last Commit**, change the message to `Change last line`, and commit | `git log --oneline` shows three commits, with the new message on top | | | |
| 7 | Choose **Branch > Create**, enter `test/gui`, and click **Create** | `git branch --show-current` prints `test/gui` | | | |
| 8 | Choose **Remote > Push** and push `test/gui` | `git ls-remote origin` lists `refs/heads/test/gui` | | | |
| 9 | Run the conflict commands below, press F5, then choose **Merge > Local Merge** and merge `main` | Git GUI reports a conflict in `notes.txt` | | | |
| 10 | Select `notes.txt`, right-click its diff, choose **Use Local Version**, then commit | `sed -n 10p notes.txt` prints `ten (branch)`, and `git log -1 --format=%p` prints two commit IDs | | | |
| 11 | Choose **Repository > Visualize All Branch History** | `gitk` opens and shows the merge | | | |

Conflict commands for test 9:

```bash
git switch main
sed -i 's/^10$/ten (main)/' notes.txt
git commit -am "Change line 10 on main"
git switch test/gui
sed -i 's/^10$/ten (branch)/' notes.txt
git commit -am "Change line 10 on the branch"
```

### Cleanup

Close Git GUI and `gitk`, then run:

```bash
cd ~ && rm -rf ~/git-gui-test
```

### If something fails

Record the output of `git --version`, the test number, and any error text. If
test 1 or 11 fails with "not a git command" or "command not found", the
`git-gui` or `gitk` package is probably missing.
