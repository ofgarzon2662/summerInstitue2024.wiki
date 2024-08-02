Git Flow is a Git branching model that organizes project development with distinct branches for features, releases, and hotfixes. It ensures a structured workflow, maintaining stability in the main and develop branches for production-ready and integration code.

# Understanding Git Flow

![image](https://github.com/user-attachments/assets/e497d572-d356-4e58-bf98-4e22c4ba0f97)

## How It Works

1. **Start a new functionality/feature**

   When starting the development of a new functionality, a branch is created from the develop branch. It is recommended to name the branch after the functionality.

2. **Error in Production - Nasty bug appears**

   If a critical error occurs in production, a hotfix branch is created from the latest version of the master branch. The error is then fixed in this branch.

3. **Correction and Integration**

   When the correction is completed, it is integrated into the main branch, creating a new version.

4. **Merge into Develop**

   The branch in which the error was resolved is also merged into the develop branch.

5. **Completion of New Functionality**

   Upon completing a new functionality, the functionality branch is integrated into the develop branch. It is recommended to fetch the latest version of the develop branch to resolve conflicts before merging the functionality into develop.

6. **New Version Release**

   When a new version is to be released, a release branch is created where tests are conducted, and any potential errors are corrected.

7. **Updating Develop with Fixes**

   The fixed errors are also updated in the develop branch by merging the release branch into the develop branch.

8. **Publishing the Version**

   When the version is ready, it is published to the master branch by merging the release branch into the master branch.

