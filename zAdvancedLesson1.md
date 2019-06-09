# Develop freezebot software
A freezebot uses a two-wheel drivetrain and two  touch sensors (red for stop and green for go)
## Steps
   * Go to your terkel working directory (hint: you can use your goterkel alias if you set it up)
   * Go to the master branch in terkel (hint: if you set up your prompt to show your branch, you can see if you are on your master branch.  If you are not, you can use "git checkout master")
   * From your master branch, create a new branch called "freezebot". If you already have a 'freezebot' branch, call it something else.  (hint: git checkout -b freezebot)
   * Check your remote branches to see if you have a remote repository called java-rnrr (hint: git remote -v)
   * If you don't have a remote repository then add one. (hint: git add java-rnrr https://github.com/java-rnrr/terkel.git). You can verify that you have added it by 'git remote -v'
   * Then pull the 'freezebot' branch from the java-rnrr remote repository into your current 'freezebot branch' (hint: git pull java-rnrr freezebot).  A pull first fetches the 'freezebot' branch into your local repository, then it merges the 'freezebot' branch from your local repository into your current working branch.
    