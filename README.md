GIT-PROJECT
Git Hands-On Assignment: Build a "Study Notes" Repository DevOps Training: Git Basics Objective: Practice configuration, init,staging, committing, inspecting changes, and undoing changes. Time: 45 to 60 minutes Submission: Paste your terminal output of git log --oneline and your answers to the questions at the end.

pre-requisite :- before stating the setup and configuration
1. create a directory > right click and select open git Bash here

2. 
3. <img width="1916" height="1018" alt="Screenshot 2026-12-03 200618" src="https://github.com/user-attachments/assets/38257090-bcdd-4a58-ac9d-5dc812dfcb8e" />

Part 1: Setup and Configuration
1. Configure your identity: •git config -global user.name "Your Name"

2. 
3. <img width="917" height="217" alt="Screenshot 2026-12-03 200751" src="https://github.com/user-attachments/assets/14ea2f2f-5f22-4c01-941d-939069ac1940" />

configuring the username to git •git config --global user.email "you@example.com"


<img width="926" height="115" alt="Screenshot 2026-12-03 203331" src="https://github.com/user-attachments/assets/79259f9f-05db-4b36-b56f-370e96c00346" />

configuring the email id to git
3.Verify it with git config --list.


<img width="932" height="401" alt="Screenshot 2026-12-03 203405" src="https://github.com/user-attachments/assets/cbb229f0-43ed-48ce-8c91-1c64b7db921a" />

it displays the username and email that youconfigured
5.Create a folder named mynotes and move into it.


<img width="922" height="348" alt="Screenshot 2026-12-03 204155" src="https://github.com/user-attachments/assets/35a233c5-5cc0-4993-a895-8631b9cf4a80" />

we created the working directory(folder) andcd into it
7.Initialize a repository with git init.


<img width="912" height="120" alt="Screenshot 2026-12-03 204220" src="https://github.com/user-attachments/assets/adbc20db-d886-4471-b181-4a3bc5534552" />

after initialing the working directory with gitinit command - it creates the .git directory
9.Run git status and note what it says.


<img width="916" height="261" alt="Screenshot 2026-12-03 215213" src="https://github.com/user-attachments/assets/2b692d83-05e7-45d3-b6d5-bc33bd6339f3" />

It is telling that it is on the master branch and no commits yet.
Part 2: First Commits 11.Create a file README.md with a one-line description of the repo


<img width="787" height="175" alt="Screenshot 2026-12-03 220141" src="https://github.com/user-attachments/assets/35b721b7-ff6f-43e9-a0b8-46750c48ac78" />

12.Run git status. What state is the file in?


   <img width="760" height="202" alt="Screenshot 2026-12-03 220205" src="https://github.com/user-attachments/assets/79d5a82f-ad6d-42ae-819c-2edcd8068666" />
   
13.Stage it with git add README.md, then run git status again


   <img width="912" height="282" alt="Screenshot 2026-12-03 220321" src="https://github.com/user-attachments/assets/2be777ce-89a2-4568-8d99-2c3d3250928d" />
   
14.Commit with the message "Add README"


   <img width="917" height="191" alt="Screenshot 2026-12-03 220433" src="https://github.com/user-attachments/assets/b6257814-f1b0-4394-b77f-461db3f77473" />
   
15.Create two more files, devops-notes.txt and git-notes.txt, with a few lines each.


   <img width="910" height="227" alt="Screenshot 2026-12-03 220807" src="https://github.com/user-attachments/assets/f4338ceb-b647-4b16-b958-ff3149b0e152" />
   
16.Stage both using a single git add . and
commit with the message "Add devops and git notes".


<img width="912" height="360" alt="Screenshot 2026-12-03 220943" src="https://github.com/user-attachments/assets/becbbb95-bdca-4184-bc3f-23e3986e1f09" />

17.Run git log and then git log --oneline.
Note the difference in output.

<img width="886" height="317" alt="Screenshot 2026-12-03 221050" src="https://github.com/user-attachments/assets/8c1100e4-1185-4aca-997f-b430c8555902" />



Difference is in git log - it shows the info of author name, Date and Time, commit id and commit message. git log --online - it shows the info of commit id and commit message
Part 3: Understanding Diffs 18.Edit git notes.txt and add 3 new lines. Don't stage yet

<img width="892" height="231" alt="Screenshot 2026-12-03 221344" src="https://github.com/user-attachments/assets/b5d25302-1c10-4a8e-bb47-fb36a0f3a094" />


19.Run git diff. What do you see?

<img width="1287" height="925" alt="Screenshot 2026-12-03 222330" src="https://github.com/user-attachments/assets/782988bd-0991-46bd-9e3b-721497cf50b5" />

Difference - we can see that it shows the content of working directory and staging area 20.Run git diff HEAD. Compare it with the previous output.

<img width="1212" height="942" alt="Screenshot 2026-12-03 222921" src="https://github.com/user-attachments/assets/74c971c9-03b3-4ab1-b3a3-57b10bea2da3" />

git diff: Working directory vs. Staging area(only unstaged changes) git diff HEAD:
Working directory vs. Last commit (HEAD) (both staged and unstaged changes combined) 
21.Stage the file with git add git notes.txt

<img width="1027" height="237" alt="Screenshot 2026-12-03 223101" src="https://github.com/user-attachments/assets/3737424c-6db4-451c-af7e-4946c0aaf65c" />

note - The file is in staging area. 
22.Run gitdiff. Is anything shown now? Why or why not?

<img width="1012" height="97" alt="Screenshot 2026-12-03 223124" src="https://github.com/user-attachments/assets/d45f7b1d-4a34-45b6-90bd-99b7630d7df6" />

   git diff is showing nothing because you just ran git add git-notes.txt, which staged your remaining edits (new line 1 and new line 2).
Now your working directory and staging area match again—both contain all five added lines (Line 1 through Line 3 and new line 1 through new line 2). 
Since git diff only compares working directory vs. staging area, there are no unstaged differences left to display.
23. Run git diff --staged and git diff HEAD.
What do you see?

<img width="863" height="247" alt="Screenshot 2026-12-03 223152" src="https://github.com/user-attachments/assets/4341f7ce-185b-45a6-9dca-74611c421c7c" />

`git diff --staged` (which is an alias for `git diff --cached`) compares your **staging area** against your **local repository (`HEAD`, the latest commit)**.
In your screenshot, after you ran git add git-notes.txt, all five added lines (Line 1, Line 2, Line 3, new line 1, and new line 2) were placed into the staging
area. Because your last commit (HEAD) doesn't have any of those five lines yet, git diff --staged shows all five of them as additions (+)—meaning these are the exact changes that will be recorded if you run git commit right now

Quick recap of what you're seeing here
* Staging area vs. Local repo (HEAD):
git diff --staged shows all 5 added
lines because they are staged and not
yet committed.
* Working directory vs. Staging area:
git diff shows nothing because
git add git-notes.txt brought the
working directory and staging area into
sync.
Once you run git commit, those staged changes become part of HEAD, so git  diff --staged will show nothing too
Here, git diff HEAD is comparing your working directory directly against your local repository (HEAD, your latest commit).
Because you already staged all five added lines (Line 1, Line 2, Line 3, new  line 1, and new line 2) with git add -notes.txt, your working directory and area currently match. That means:
* git diff shows nothing (working
directory = staging area)
* git diff --staged shows all 5 added
lines (staging area vs. HEAD)
* git diff HEAD also shows all 5 added
lines (working directory vs. HEAD).
Right now, git diff HEAD and git diff --staged look identical because all of your uncommitted changes are staged. The difference between them only becomes visible when you have both staged and unstaged changes at the same time—for example, if you edit git-notes.txt again without running git add afterward, git  diff --staged would show only what's staged, while git diff HEAD would show both the staged and the new unstaged edits together.
25. Now edit git-notes.txt again (add 1 more line) without staging it.

<img width="791" height="491" alt="Screenshot 2026-12-03 223836" src="https://github.com/user-attachments/assets/73c91623-e9f5-45a3-8a83-6f114e3bcd58" />

27.Run git diff, git diff --staged and git diff HEAD. Explain what each one shows, since this is the important step.

<img width="791" height="491" alt="Screenshot 2026-12-03 223836" src="https://github.com/user-attachments/assets/0de5eb17-8786-44df-84a4-4ac921cd50e0" />
<img width="997" height="607" alt="Screenshot 2026-12-03 224548" src="https://github.com/user-attachments/assets/2d82d532-5821-4de3-b37b-fcc944663a21" />

In these screenshots, `git-notes.txt` is split across all three Git areas at once:
* Last commit (HEAD): Has only the
original text (This file contains the 
details about the git file).
* Staging area (index): Has Line 1
through Line 3 plus new line 1 and
new line 2 (staged earlier).
* Working directory (git-notes.txt on
disk): Has all of the above plus extra 
line 1 and extra line 2 added in vi
What each command shows right here
* git diff (Working directory vs.
Staging area): Shows **only +extra 
line 1 and +extra line 2**,
because those are the only changes
made since the last git add.
* git diff --staged (Staging area vs.
HEAD): Shows **+Line 1, +Line 2,
+Line 3, +new line 1, and +new 
line 2**—the exact changes staged
for the next commit, without extra 
line 1 or extra line 2.
* git diff HEAD (Working directory vs.
HEAD): Shows all seven added lines
(Line 1–Line 3, new line 1–new 
line 2, and extra line 1–extra 
line 2), combining both staged and
unstaged changes against your last commit.
 29.Stage and commit with the message
"Update git notes".

<img width="997" height="607" alt="Screenshot 2026-12-03 224548" src="https://github.com/user-attachments/assets/0f6438ae-cd11-4230-9ca7-16bc1c8b292c" />

Part 4: Undoing Changes with git restore 31.
Edit devops-notes.txt and write some wrong
content, such as "This is a mistake".

<img width="882" height="502" alt="Screenshot 2026-12-03 225024" src="https://github.com/user-attachments/assets/d03d32cb-9b25-4229-ace5-7867610a14b3" />

32.Run git status, then discard the change
with git restore devops-notes.txt.

<img width="727" height="262" alt="Screenshot 2026-12-03 225113" src="https://github.com/user-attachments/assets/9957a220-a92d-4d30-b0c0-d475db7cf7b2" />

33.Open the file and confirm the change is
gone

<img width="672" height="70" alt="Screenshot 2026-12-03 225205" src="https://github.com/user-attachments/assets/db0fd98f-f574-445d-8e95-310d7e8e0ad7" />

34.Edit README.md and stage it with git
add README.md.

<img width="1016" height="367" alt="Screenshot 2026-12-03 225453" src="https://github.com/user-attachments/assets/b09161e3-6aeb-47ce-aeff-52f34f2db1da" />

35.Unstage it using git restore --staged
README.md. Run git status to confirm the
file is modified but no longer staged.

<img width="1037" height="612" alt="Screenshot 2026-12-03 225654" src="https://github.com/user-attachments/assets/8b9b57d5-1e4e-4e5b-80df-2daa8d53e545" />

note - the stage is changed from stagged
area to working directory area but the
content of the file remains unchanged. 36.
Discard the edit as well with git restore
README.md.

<img width="910" height="332" alt="Screenshot 2026-12-03 225829" src="https://github.com/user-attachments/assets/f16e280e-5e11-490d-b3bd-c5b6a6ad354a" />

note - the last line(now running the part - 4
Undoing changes with git restore) that was
added is removed now. Part 5: Undoing
Commits with git reset 37.Add a new line to
README.md, then stage and commit it as
"Update README".

<img width="836" height="397" alt="Screenshot 2026-12-03 230125" src="https://github.com/user-attachments/assets/5610eeb8-3f94-43a6-97bb-3f890c48cc8c" />

38.Add a new line to devops-notes.txt, then
stage and commit it as "Update devops
notes".

<img width="1018" height="606" alt="Screenshot 2026-12-03 230509" src="https://github.com/user-attachments/assets/520802cb-d4ed-4b39-b253-50f74c8ebf3c" />

39.Add one more line to devops-notes.txt,
then stage and commit it as "Update devops
notes again".

<img width="907" height="661" alt="Screenshot 2026-12-03 230818" src="https://github.com/user-attachments/assets/540d38d6-68d2-4a45-92bf-8043399d4c33" />

40.Run git log --oneline. You should see 3
new commits.

<img width="907" height="153" alt="Screenshot 2026-12-03 230854" src="https://github.com/user-attachments/assets/494e245e-1f39-44ef-8a3d-c71cb87cfc3e" />

41.Soft reset: run git reset --soft HEAD~1.
Check git status and git log --oneline. Where
did the last change to devops-notes.txt go?

<img width="968" height="612" alt="Screenshot 2026-12-03 231111" src="https://github.com/user-attachments/assets/7109cae9-b483-4d80-9965-eb26b2d2583c" />

The last change ("The new line again 
added to Devops file") moved back into
your Staging Area (Index) and remained
intact in your Working Directory.
What git reset --soft 
HEAD~1 did in your terminal
* Local Repository (HEAD): Rolled back
one commit from 1f6f4d5 (Update 
devops notes again) to 6c13e47
(Update devops notes), removing the
latest commit from git log -
oneline.
* Staging Area (Index): Kept the changes
from that undone commit staged, which
is why git status shows modified: 
devops-notes.txt in green under
Changes to be committed:.
* Working Directory: Left the file
untouched on disk, as confirmed by
cat devops-notes.txt still showing
"The new line again added to 
Devops file". In short, a --soft reset
undoes only the commit itself—leaving
your work completely safe and already
staged for a new commit (for example, if
you want to reword the commit message
or combine it with additional edits)

42. Commit it again as "Redo devops notes
update"

<img width="840" height="313" alt="Screenshot 2026-12-03 231234" src="https://github.com/user-attachments/assets/7b0f5ef2-b22f-4ab4-9fc4-509489278a60" />

43.Mixed reset: run git reset HEAD~1. Check
git status. Where is the change to devops
notes.txt now?

<img width="866" height="300" alt="Screenshot 2026-12-03 231317" src="https://github.com/user-attachments/assets/63ca3805-d1dc-4aae-82e8-c0c4c70623cd" />

The change to devops-notes.txt is now in your Working Directory only (unstaged), and has been cleared out of both your Local Repository (HEAD) and your Staging Area
(Index). What git reset HEAD~1 (mixed reset) did in your terminalLocal Repository (HEAD): Rolled back one commit (6c13e47 -> d04adaf).Staging Area (Index): Rese the staging area to match the older commit, unstaging all changes (which is why Git output Unstaged changes after reset: M devops-notes.txt and git status shows modified: devops-notes.txt in red under Changes not staged for commit:).Working Directory: Kept all your actual file edits intact on disk ("The new line added to Devops file" and "The new line again added to Devops file" are both still in devops-notes.txt), ready for you to review or selectively git add again. Because --mixed is Git's default mode when you omit a flag (git reset HEAD~1 is identical to git reset --mixed HEAD~1), it undoes both the commit and git add, leaving your work safe as unstaged modifications in your working directory 44.Stage and commit it again

<img width="806" height="396" alt="Screenshot 2026-12-03 231433" src="https://github.com/user-attachments/assets/c245e616-8177-4c3c-9ecc-9a1cf20dfb79" />

45.Hard reset: run git reset --hard HEAD~1.
Check git status, git log --oneline, and open
devops-notes.txt to see whether the last line
you added is still there.

<img width="903" height="558" alt="Screenshot 2026-12-03 231750" src="https://github.com/user-attachments/assets/0f7bd629-efaf-4e83-941a-6e4409a0599c" />
<img width="897" height="301" alt="Screenshot 2026-12-03 231923" src="https://github.com/user-attachments/assets/cf6dfc22-80da-4a81-ad75-3efeb5b54900" />

note - This line "The new line again added to Devops file" is removed. Questions to Answer 
1. What is the difference between the working directory, the staging area, and therepository?
2. Answer - Working Directory (Working Tree): The actual project folder on
your computer where you create, edit, and save files directly (for example, editing git notes.txt or devops-notes.txt in vi). It reflects your current, live file edits—including unstaged changes
Staging Area (Index): A preparation layer managed by Git (git add) where you place specific changes that you want included in your next commit. You can stage part of your changes while keeping other edits unstaged.
Repository (Local Repo / Commit History):
The .git database storing permanent snapshots (commits) of your project over time, with HEAD pointing to the latest commit on your current branch.
