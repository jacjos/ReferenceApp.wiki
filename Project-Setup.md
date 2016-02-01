Below are the tools used in the below step by step guide

- Eclipse (Luna)
- m2e - Maven Integration for Eclipse (comes with Luna distribution)
- Eclipse EGit plugin - For integration with Git and GitHub

Also note that 

- I had not installed GIT separately (other than the EGit eclipse plugin) and hence the git commands were not available through windows command line.
- Java version used was 1.7 (for those who are curious about that)

With that, here is the **Step by Step Guide**

1) Open Eclipse. Select your Eclipse Workspace - D:/LunaWorkspace in this example
2) Create the base Maven project (POM Project) - Right click on eclipse Navigator -->  New --> Other --> Maven Project
3) Here I am choosing a location outside my eclipse workspace - "D:\LunaProjects\ReferenceApp\ReferenceAppPOM". Make sure "Create a simple project (skip archetype selection) check box is selected. Click Next.
4) On the next screen, enter the artifact details of the POM project. Make sure to select the packaging as "POM"
5) Click finish
