DOCKER
Scenario 1) Create Your Own Image
Question
Create your own Docker image using a Dockerfile.
Assign 2 more different tags to the image and remove 1 tag without deleting the actual image.
Scenario 2) Pull Existing Image
Question
Pull an existing Docker image from Docker Hub (if image name is not specified, use any 
public image).
Assign 2 more different tags to the image and remove 1 tag.
GIT
Rollback
Scenario 1: Revert to First Commit
Revert the repository back to the state of the first commit without deleting commit history.
Requirements:
• The original commits must remain visible in history. 
• The current project files should match the first commit after the revert. 
• Use the Git revert operation. 
Scenario 2 Reset to First Commit
Reset the repository back to the first commit by removing later commits from the branch 
history.
Requirements:
• The repository should contain only the first commit after reset. 
• Later commits should no longer appear in the current branch history. 
• Use the Git reset operation.
Merge –not answered 
Question
Create a Git repository with 2 branches.
Modify the same file differently in both branches, commit the changes, and merge them into 
the main branch.
Resolve the merge conflict manually and verify the final merged content and commit history.
ANSWERS 
DOCKER
Scenario 1) Create Your Own Image
Question
Create your own Docker image using a Dockerfile.
Assign 3 different tags to the image and remove 1 tag without deleting the actual image.
Step 1 — Create Project Folder
mkdir docker - tag - demo
Creates a new directory for Docker project files.
Step 2 — Move Inside Folder
cd docker-tag-demo
Enter the project directory.
Step 3 — Create Dockerfile
vim Dockerfile
Opens a new file named Dockerfile.
Now add this inside the file (any image you want or mentioned)
FROM alpine
CMD ["echo", "Hello from Custom Docker Image"]
What this does
• FROM alpine
Uses lightweight Alpine Linux as base image. 
• CMD [...]
Runs the command automatically when the container starts. 
Save file: :wq
Step 4 — Build Docker Image
docker build - t myimage:v1 .
Builds a Docker image from a Dockerfile.
Explanation
• docker build → Creates image 
• -t → Adds tag/name 
• myimage:v1 → Image name + tag 
• . → Current directory contains Dockerfile 
Step 5 — Verify Image
docker images
Displays all Docker images available locally.
You should see:
myimage v1
Step 6 — Add Second Tag
docker tag myimage:v1 myimage:v2
Creates another tag pointing to the same image.
Step 7 — Add Third Tag
docker tag myimage:v1 myimage:lates t
Adds a third tag named latest.
Step 8 — Verify All Tags
docker images
You should see:
myimage v1
myimage v2
myimage latest
All may have the same IMAGE ID.
Step 9 — Remove One Tag (any specified)
docker rmi myimage:v2
Removes only the v2 tag reference.
Actual image still exists because other tags remain.
Step 10 — Verify Again
docker images
Scenario 2) Pull Existing Image
Question
Pull an existing Docker image from Docker Hub (if image name is not specified, use any 
public image).
Assign 3 different tags to the image and remove 1 tag.
Step 1 — Pull Docker Image
docker pull ubuntu
Downloads the official ubuntu image from Docker Hub into local system.
Step 2 — Verify Pulled Image
docker images
Displays all locally available Docker images.
You should see:
ubuntu latest
Step 3 — Create First Custom Tag
docker tag ubuntu :latest ubuntu :v1
Creates new tag v1 for same ubuntu image.
Step 4 — Create Second Custom Tag
docker tag ubuntu :latest ubuntu :v2
Creates another tag v2.
Step 5 — Create Third Custom Tag
docker tag ubuntu :latest ubuntu :backup
Creates third tag backup.
Step 6 — Verify All Tags
docker images
You should see:
ubuntu latest
ubuntu v1
ubuntu v2
ubuntu backup
All tags may have the same IMAGE ID.
Step 7 — Remove One Tag
docker rmi ubuntu :v2
Removes only the v2 tag reference.
Actual image still exists because other tags remain.
Step 8 — Verify Again
docker images
GIT
Rollback
Scenario 1: Revert to First Commit
Revert the repository back to the state of the first commit without deleting commit history.
Requirements:
• The original commits must remain visible in history. 
• The current project files should match the first commit after the revert. 
• Use the Git revert operation. 
Step 1 — Check Commit History
git log -- oneline
Displays all commits in short format.
Example:
a3f9c21 Third commit
b7d4e11 Second commit
c1a2b33 First commit
Step 2 — Revert Latest Commit
git revert HEAD
git revert HEAD~2
Creates a new commit that undoes changes from latest commit.
Explanation
• HEAD → latest commit 
• git revert → reverses changes without deleting history 
Step 4 — Verify Project State
ls
or
cat <filename>
Checks that files now match first commit content.
Step 5 — Verify Commit History
git log --oneline
You will see something like:
e4f7d12 Revert "Third commit"
d2a8f91 Revert "Second commit"
a3f9c21 Third commit
b7d4e11 Second commit
c1a2b33 First commit
Important Concept
git revert:
• Keeps history safe 
• Creates new commits that undo previous changes 
• Does NOT remove old commits 
Used when you want rollback without rewriting history.
Scenario 2 Reset to First Commit
Reset the repository back to the first commit by removing later commits from the branch 
history.
Requirements:
• The repository should contain only the first commit after reset. 
• Later commits should no longer appear in the current branch history. 
• Use the Git reset operation.
The image shows a Git repository initially containing 3 commits (1st, 2nd, and 3rd commit) 
and files first.txt, second.txt, and third.txt.
The command:
git reset -- hard <commit_id >
was executed to reset the repository back to the first commit.
After the reset:
• only first.txt remains 
• second.txt and third.txt are removed 
• git log --oneline shows only the 1st commit 
This demonstrates that git reset --hard permanently moved the branch back to the first 
commit and removed later commit from current branch history.
⚠️ CAUTION: GIT RESET --HARD PERMANENTLY DISCARDS 
COMMITS AND UNCOMMITTED CHANGES FROM THE CURRENT 
BRANCH. USE IT CAREFULLY, ESPECIALLY IN SHARED 
REPOSITORIES, BECAUSE REMOVED COMMITS MAY BECOME 
DIFFICULT TO RECOVER LATER.
Merge
Question
Create a Git repository with 2 branches.
Modify the same file differently in both branches, commit the changes, and merge them into 
the main branch.
Resolve the merge conflict manually and verify the final merged content and commit history.
Solve yourself