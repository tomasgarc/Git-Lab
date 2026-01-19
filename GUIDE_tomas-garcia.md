# Git Practice Guide – Juan

## Branch Creation
To create my feature branch, I used the following command:

git checkout -b feature/juan

This command creates a new branch and switches to it.

## Staging and Committing Changes
First, I checked the status of the repository:

git status

Then I staged the file:

git add GUIDE_juan.md

Finally, I committed the changes:

git commit -m "Add Git practice guide"

## Merge Conflict Resolution
A merge conflict happens when two branches modify the same part of a file.

To resolve it:
1. Git marks the conflicting sections in the file.
2. I manually edited the file choosing the correct changes.
3. I removed the conflict markers.
4. I staged and committed the resolved file.
