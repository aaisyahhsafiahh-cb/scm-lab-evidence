\# Session 1 Reflection



\## 1. Why is commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits.



Commit history is useful because it allows developers to track changes made to a project over time. It helps identify when a particular issue was introduced and which changes may have caused it. For example, in my repository, I can refer to the commit history to see when I added the README file, session notes and teammate file. This makes it easier to understand previous changes and troubleshoot problems during software maintenance.



\## 2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.



Git is a version control system that runs on a computer and helps developers track changes in the project files. GitHub is an online platform that hosts Git repositories and provides collaboration features. In the GitHub Skills exercise, I learned how to use GitHub features such as branches and pull requests. Meanwhile, in my `scm-lab-evidence` repository, I used Git commands to manage my local project and synchronise changes with GitHub.



\## 3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?



Using a separate branch and pull request reduces the risk of introducing incomplete or incorrect changes directly into the main branch. Developers can work on their changes separately without affecting the main version of the project. A pull request also allows changes to be reviewed before they are merged which helps maintain the stability and quality of the main branch.



\## 4. State which pf your commands changed only your computer and which changed GitHub?



Commands such as `git init`, `git add` and `git commit` were used to manage changes in local repository. Commands such as `git status` and `git log` were used to check the status and commit history. The `git clone` and `git pull` commands communicated with GitHub to obtain repository content and updates on my computer. Meanwhile, `git push` uploaded my committed changes to GitHub, updating the remote repository.



\## 5. Corrected Concept Table



| Term | Your definition in one sentence |

| Repository | A project folder that contains all project files and their full version history. |

| Working tree (working directory) | The files in the project folder that can be viewed, created and edited. |

| Staging area (index) | A place where specific changes are selected to be included in the next commit. |

| Commit | A saved snapshot of project changes that includes a message, author and date. |

| Branch | A movable pointer to a line of commits that allows developers to work on changes separately. |

| Merge | The process of combining changes from two branches into one branch. |

| Remote | A copy of the repository stored on another server, such as GitHub. |

| Push / Pull / Clone | Push uploads commits to a remote repository, pull downloads and integrates remote changes, and clone creates a local copy of a remote repository. |

