# Configure for Push and Pull Operations

To configure global parameters for push and pull operations, you use the git config --global command. These settings are stored in your user's home directory (e.g., ~/.gitconfig on macOS/Linux or C:\Users\Username\.gitconfig on Windows) and apply to every repository on your machine.

## Core Identity (Mandatory)
Before pushing, Git requires an identity to attach to your commits.

Set Name: git config --global user.name "Your Name"

Set Email: git config --global user.email "your_email@example.com"

### Steps to Configure Username and password

1. Open VS Code. Go to Explorer. Right Click on the file. In the options click on "Open in Integrated Terminal".

<img width="1910" height="1014" alt="image" src="https://github.com/user-attachments/assets/f1b18962-f42f-44f5-b8a1-ff234af46bae" />

<img width="1162" height="903" alt="image" src="https://github.com/user-attachments/assets/b2aac917-7ef7-497c-ad43-c683798a1c14" />

<img width="1802" height="721" alt="image" src="https://github.com/user-attachments/assets/86aa5cfb-0771-4945-b68a-358ad033ba59" />

2.In Launch profile select Git bash.
<img width="1895" height="973" alt="image" src="https://github.com/user-attachments/assets/403873e9-ba14-4586-8bb5-439020f7ed58" />

3. Now enter the commands to configure username and email.

<img width="1902" height="971" alt="image" src="https://github.com/user-attachments/assets/0595ad4e-fa83-47dc-b9ad-c7fb4db80cdf" />

<img width="1918" height="976" alt="image" src="https://github.com/user-attachments/assets/dcda4eaa-af3b-4657-a1b7-cae0cb2eb223" />

4. In the readme file there are some changes to be commited.

<img width="1914" height="986" alt="image" src="https://github.com/user-attachments/assets/df4ce418-d465-4b54-b7d6-6a6d24b121c2" />

<img width="1901" height="862" alt="image" src="https://github.com/user-attachments/assets/ecd69175-4b10-4824-ac2d-9e668fc648a1" />

5. Now commit the changes with message.

<img width="1900" height="541" alt="image" src="https://github.com/user-attachments/assets/fcd990de-10e8-425c-94c8-1a6d74144778" />

<img width="1912" height="1000" alt="image" src="https://github.com/user-attachments/assets/9e878a1c-3b03-4b8f-be32-3284db957d45" />

6. Still the changes are not reflecting in the Github as they are not synchronized. Still the origin is behind the latest commit. Now click on Sync changes.

<img width="1907" height="977" alt="image" src="https://github.com/user-attachments/assets/f4bc33eb-cf3a-44e0-a399-c67f3f3faf2a" />

<img width="1899" height="797" alt="image" src="https://github.com/user-attachments/assets/a3237048-8ff8-4d86-bc1f-ed41f78b64c0" />

<img width="1898" height="981" alt="image" src="https://github.com/user-attachments/assets/279e1a6f-c729-4b73-932c-d7eee14e4a99" />

Now the changes are in Sync with Github.

7. Click on the History to see the commit details.

<img width="1888" height="876" alt="image" src="https://github.com/user-attachments/assets/1791827f-101c-45ee-aa8d-2a20f858426a" />

<img width="1895" height="723" alt="image" src="https://github.com/user-attachments/assets/9b9f50cc-411e-4c86-8dea-2063f906d5d4" />

<img width="1901" height="847" alt="image" src="https://github.com/user-attachments/assets/6a0c6e17-bcc4-416a-98bf-e4f7ed90d7c2" />

## Global "Push" Configurations
These settings determine how Git handles the git push command when you don't specify a branch or remote.

Default Push Behavior
This defines which branches are pushed by default.

Simple (Recommended/Default): Pushes only the current branch to its upstream, and only if the names match. git config --global push.default simple

Current: Pushes the current branch to a branch of the same name on the remote, regardless of upstream configuration. git config --global push.default current

Auto-Setup Remote
If you often create new local branches and hate typing --set-upstream origin <branch>, use this:

Auto-Track: git config --global push.autoSetupRemote true (This automatically sets up the tracking relationship on the first push.)

## Global "Pull" Configurations
These settings change how git pull (which is a fetch + merge) behaves.

Rebase vs. Merge
Rebase (Cleaner History): Instead of creating a "Merge branch..." commit every time you pull, this reapplies your local commits on top of the incoming changes. git config --global pull.rebase true

Fast-Forward Only: This ensures that git pull only succeeds if it can be done without a merge commit or rebase. git config --global pull.ff only