## Intro to Java

Now, let's use Git to update our practice space
~~~
$ cd ~/Desktop/FIRST (or use your gofirst alias)
$ cd java-tutorials
$ git checkout master
$ git pull origin master
~~~

We now have the latest version of java-tutorials. Let's go back to your dev branch and work from there.
~~~
$ git checkout dev-<name>
$ git merge master
~~~

We are now going to compile and execute our very first java program.
~~~
$ javac HelloWorld.java
$ java HelloWorld
~~~
What output do you see? Use your VI skills to update the message.
