Below are the tools used in the below step by step guide

- Eclipse (Luna)
- m2e - Maven Integration for Eclipse (comes with Luna distribution)
- Eclipse EGit plugin - For integration with Git and GitHub

Also note that 

- I had not installed GIT separately (other than the EGit eclipse plugin) and hence the git commands were not available through windows command line.
- Java version used was 1.7 (for those who are curious about that)

With that, here is the ***Step by Step Guide***

**Stage 1 : Creating the base project structure in Eclipse**

1. Open Eclipse. Select your Eclipse Workspace - D:/LunaWorkspace in this example
2. Create the base Maven project (POM Project) - Right click on eclipse Project Explorer -->  New --> Other --> Maven Project
[[https://github.com/jacjos/ReferenceApp/blob/master/ReferenceAppPOM/Guide/Images/1_NewMavenProject_Location.png]]
3. Here I am choosing a location outside my eclipse workspace - "D:\LunaProjects\ReferenceApp\ReferenceAppPOM". Make sure "Create a simple project (skip archetype selection) check box is selected. Click Next.
4. On the next screen, enter the artifact details of the POM project. Make sure to select the packaging as "POM"
5. Click finish.
6. Right click on the newly created POM project - ReferenceAppPOM and select New --> Other --> Maven Module
7. Provide the Module Name you would want to use (ReferenceAppWeb in this example). Make sure that the Parent Project is correctly listed as ReferenceAppPOM. Click Next
8. Select 'maven-archetype-webapp' as the archetype to use and click next.
9. Provide the rest of the artifact details and click Finish
10. Right click on the created Web project (maven module) and check the right compiler settings are selected. In my case I had to manullay correct the Java version and runtimes from the "Project Facets". Also if you get a warning "Version is duplicate of parent version" for your pom.xml, you may safely remove the version definition inside the pom file and the module will inherit the patent pom project's version number.
11. Lets create one more java project (maven module) which the Web project would be depending on. Right click on the parent POM project New --> Other --> Maven Module. Follow the prompts. This time we can choose "maven-archetype-quickstart". Once all details are entered (ref screenshot), click finish and we can see the new module (ReferenceAppBusiness in this example) in eclipse Project Explorer
12. To add ReferenceAppBusiness module as a dependency for the ReferenceAppWeb module, open the pom.xml of ReferenceAppWeb and added the ReferenceAppBusiness as a dependency. Make sure to use the correct artifact details of ReferenceAppBusiness, while adding it as a dependency.
13. At this point the basic structure of Reference Application is created. If you go to the file system, you can see that the 2 modules are placed inside the Parent Maven (POM) Project. However in eclipse Project Explorer view, you can see that the Modules are flattened out and can been seen at the same level as that of the Parent POM project. Also, if you expand the POM project you can see both the modules also appearing there as well. Dont worry, its not a copy, but the same source files/folders displayed in a convinient way by eclipse.

**Stage 2 : Adding the Project and modules to local Git Repository**

Now that the basic project structure is created, lets add it to the SCM of choice - GIT in this case. Keep in mind that at this stage we are adding it to a GIT repository in your on local disk. (Remember GIT is a DVCS - Distributed Version Control System)

1. In Eclipse Project Explorer, select all 3 Projects/Modules created (ctrl+click). Right Click --> Team --> Share --> Git. On this screen select the checkbox which says "Use or create repository in parent folder of project". Now, in the text box for the location of the Git repository, make sure that the parent folder where your POM project resides, is selected ("D:\LunaProjects\ReferenceApp\" in this example)
2. Click on "Create Repository button. A .git directory gets created in the file system, at the selected location. Click on the Finish  button.
3. At this stage the Git repository has been created and the projects/module have been linked/staged. You would be seeing a decorator suffix with each module/project name in Eclipse Project Explorer view indicating that it has been linked to the repo. To Commit the files, right click on the projects/modules --> Team --> Commit.Provide a commit message. Make sure to select all the files you would like to commit (or use the select all check box present)

**Stage 3 : Adding the files to GitHub**

1. Create a GitHub Repository - ReferenceApp in this example. Copy the repostory URL to the clipboard
2. At step# 3 of Stage 2 above, instead of clicking on Commit button, Click on "Commit & Push". You will be prompted to enter the remote repo details. Since you had copied the GitHub Repo URL, it would automatically prefil the repo details. Enter the GitHub account details. Click on Next
3. Select HEAD as the source ref and master[branch] as the Destination ref. Click on "Add Spec". Make sure, "Force Update" is selected and click Next and then click on Finish.
