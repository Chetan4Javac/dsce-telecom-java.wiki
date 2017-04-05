# Concepts

## Repository

Repository refers to a central place where project files(it can be a Java program, images, configuration files etc) are stored and maintained for distribution over a network.
Repository is the master copy of the source code. Usually this will be on a HA(High Availability-24/7) server.

## Developer copy or local copy
Developer copy refers to the copy of the source code available in the repository in his local system.


For example, If **D1**, **D2** and **D3** are developers in a team **T1** developing a project **P1**. There will a repository **R1** to store the master copy of the source code.

D1 will have his own local copy of the source code in his system, D2 and D3 like wise will have their own local copy of the source code.

# How to sync local copy with the repository?

## check out
Let's say Repository **R1** is set up. (No worries! This is configuration manager's head ache not of developers.)

Developer **D1** has to perform **check out** to create a local copy in his system. Similarly, **D2** and **D3** has to perform **check out** in their respective system to have their own local copies.

## commit
Developer **D1** has done some changes in **HelloWorld.java** file. Now, this is a change in his local copy. To push this change to repository, he has to navigate to the folder where the java file is and perform **commit**.

## update
Whatever change **D1** has committed above will be available in his machine and repository.
**D2** and **D3** have to navigate to file system and perform **update**.

**Note:** It's a good practice to perform update regularly to keep the local copy in sync with repository copy.

## add
Developer **D1** has created new eclipse project **eclipse_project_1** and wants to push it to repository. **D1** has to perform **add**, otherwise it will not be available for **commit**

Note: If you are not able to understand clearly, Check below images and read the above once again.
![SVN working cycle](https://github.com/Chetan4Javac/dsce-telecom-java/blob/master/documents/diagrams/SVN%20working%20cycle.jpg)

![svn client flow](https://github.com/Chetan4Javac/dsce-telecom-java/blob/master/documents/diagrams/svn%20client.png)

![](https://github.com/Chetan4Javac/dsce-telecom-java/blob/master/documents/diagrams/svn_workflow_topology.gif)