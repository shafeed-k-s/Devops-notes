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


<img width="910" height="373" alt="Screenshot 2026-12-03 220928" src="https://github.com/user-attachments/assets/3a8e9ef5-961c-43f7-bcb6-d01372b1fb1d" />

17.Run git log and then git log --oneline.
Note the difference in output.


<img width="912" height="360" alt="Screenshot 2026-12-03 220943" src="https://github.com/user-attachments/assets/becbbb95-bdca-4184-bc3f-23e3986e1f09" />

Difference is in git log - it shows the info of author name, Date and Time, commit id and commit message. git log --online - it shows the info of commit id and commit message
Part 3: Understanding Diffs 18.Edit git notes.txt and add 3 new lines. Don't stage yet


<img width="886" height="317" alt="Screenshot 2026-12-03 221050" src="https://github.com/user-attachments/assets/8c6b1548-6249-4442-9ad6-45e865341e34" />

19.Run git diff. What do you see?
   
