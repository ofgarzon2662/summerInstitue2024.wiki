### Workflow: GitHub Flow

## Repositories

| Name | Location (url/directory) | Purpose |
|------------------------|--------------|-----------------|
|MISW4201-202314-Frontend-Group02|https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202314-Frontend-Grupo02|Remote repository management for the frontend application of Recetario|
|MISW4201-202314-Backend-Group02|https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202314-Backend-Grupo02|Remote repository management for the backend application of Recetario|

## Branches

| Branch Name | Purpose |
|------------------------|--------------|
|main|Contains each version of the product. The latest version in this branch is deployed in production|
|develop|Branch where new product features are integrated. Contains the detailed history of the product's evolution|
|feature - *|Temporary branch for the development of each user story; the "*" will be replaced with the Jira identifier|

## Agreements

| Action| Who | When | Where |
|------------------------|--------------|-----------------|-----------------|
| Commit messages must include the user story identifier associated with the development – text indicating adjustments| Any team member | Commit | Local and remote repository according to functionality|
|Before starting the development of a new user story, a new branch should be created from develop and pull from the remote repository of the same |Any team member | Pull | Local repository |
|Notify teammates when merging to the remote develop branch via Slack |Any team member | Merge| Remote repository|
|If a merge conflict occurs, notify teammates and meet to resolve the conflict | Any team member | Merge-Conflicts| Remote repository|
|The work repository will use Git Action, so it is established that to merge between the feature and develop branches, the commit message should include "HU-Finalizada," and to commit from develop to main, the comment should contain the word "Release." | Any team member | Commit - Push |Remote repository|
