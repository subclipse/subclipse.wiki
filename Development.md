Assumption is you will do your development in Eclipse, and use EGit to clone repository etc. Documentation for EGit is available here: https://wiki.eclipse.org/EGit/User_Guide

Subclipse requires Eclipse 4.2+ and Java 6+.  It is OK, and probably recommended, to use the latest Eclipse release but keep in mind we are supporting older Eclipse and Java versions when you write your code.

After you have cloned the repository, the next step is to import the projects into your workspace.  You can do this by right-clicking on the repository and choosing Import Projects:

![](images/import-1.png)

This will launch a wizard.  You want to choose the option to Import Existing Projects:

![](images/import-2.png)

There are many projects in the repository.  You only need to import the ones you want to work on, which would likely be the subclipse.core and subclipse.ui projects.

![](images/import-3.png)