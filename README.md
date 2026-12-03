GIT-PROJECT
Git Hands-On Assignment: Build a "Study Notes" Repository DevOps Training: Git Basics Objective: Practice configuration, init,staging, committing, inspecting changes, and undoing changes. Time: 45 to 60 minutes Submission: Paste your terminal output of git log --oneline and your answers to the questions at the end.

pre-requisite :- before stating the setup and configuration
1. create a directory > right click and select open git Bash here
2. <img width="1916" height="1018" alt="Screenshot 2026-12-03 200618" src="https://github.com/user-attachments/assets/38257090-bcdd-4a58-ac9d-5dc812dfcb8e" />
Part 1: Setup and Configuration
1. Configure your identity: •git config -global user.name "Your Name"
2. <img width="917" height="217" alt="Screenshot 2026-12-03 200751" src="https://github.com/user-attachments/assets/14ea2f2f-5f22-4c01-941d-939069ac1940" />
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
