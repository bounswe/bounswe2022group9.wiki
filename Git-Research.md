## Resources

Resources that are used to prepare this research are given below.

* [Git Official Documentation](https://git-scm.com/doc) 
* [GitHub Official Documentation](https://docs.github.com/en)
* [Git and GitHub for Beginners (Youtube Video)](https://www.youtube.com/watch?v=RGOj5yH7evk)

So let's dive into it.

![](https://miro.medium.com/max/1400/1*tlP5Ec6K9hK5wl7B2d7cXw.png)

## Git

According to the official web site, "Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency". It is the most widely used version control system in development today. Most of the programmers use this system in their business life. By using git, we can track code changes in our projects. Saving initial and updated versions of our code into git can help us to look back all changes that we made over time. Therefore, we can figure out what we did in our code throughout time.

### Some Basic Git Commands

#### Creating a New Repository

* **init:** Initialize the git repository on local machine.

      git init

#### Checking Out A Repository

* **clone:** Bring the repository hosted on the GitHub into your local machine. For cloning our repository, you can simply write to the terminal

      git clone https://github.com/bounswe/bounswe2022group9.git

#### Adding & Committing

* **add:** Track the files and changes in git. For example, after modifying README.md file in the local machine you can write to the terminal

      git add README.md

* **commit:** Save the files in git. To commit changes in README.md file you can write to the terminal

      git commit -m "Updated README.md file" 

#### Pushing & Pulling Changes

* **push:** Upload git commits to GitHub. You can simply write

      git push

* **pull:** Download changes from GitHub repository to local machine. You can write to the terminal

      git pull

#### Branching

* **branch:** Create a new branch named "your_branch_name"

      git branch your_branch_name

* **checkout:** Switch to branch "your_branch_name" using this command

      git checkout your_branch_name

* **checkout -b:** Use this command to create branch "your_branch_name" and switch to it

      git checkout -b your_branch_name

* **branch -d:** Delete branch "your_branch_name" with this command

      git branch -d your_branch_name

#### Merging

* **merge:** To merge branch "your_branch_name" to your active branch, you can write

      git merge your_branch_name

## GitHub

The definition written in the official GitHub documentation page is "GitHub is a code hosting platform for version control and collaboration. It lets you and others work together on projects from anywhere." GitHub makes a perfect visualization of git version control system. It is one of the most common development platform to host and review code, to manage large-scaled projects and to build software among many programmers.

## Additional Resources

* [A Simple Guide to Git](https://rogerdudler.github.io/git-guide/) 
* [A Visualization Tool/Playground For Git](https://git-school.github.io/visualizing-git/)