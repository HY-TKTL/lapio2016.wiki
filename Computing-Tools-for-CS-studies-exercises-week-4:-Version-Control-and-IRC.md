# Versionhallinta ja IRC

On the first week we took a quick look at a version control system named `git`. This week we'll dive in a bit more. We'll also be looking at IRC and irssi, the IRC client. THe exercises this week are fun and easy :). We'll also be making you a profile in the world-famous [lapio-gallery](https://coolnesss.github.io/lapio-galleria/).

# [github]

In week one we cloned a git repository from Github and looked at it's code. It's time to take a step further. Register yourself an account on [Github](https://github.com/) with a nickname of your choice. If you already have an account, please login.

If you can't remember what Github is, you can go back to the first week assignment **[git]** and recap.

# [project]

Create a folder on your computer where you will store your own project. Your project can contain almost anything, for example code, text, music or something else. Generate some files and folders there that are part of your project.

# [code-to-github]

Now create a repository for yourself on Github. Think of a funny name for it and [Pick a licence for it](https://help.github.com/articles/open-source-licensing/). [You should use](http://www.pcworld.com/article/209891/10_reasons_open_source_is_good_for_business.html) an open source licence.

Transfer the project you made in the previous assignment to your repository by following the [instructions](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/).

# [git-pull]

Go to the Github website online and add a file or two to your folder. The contents don't matter. Go back to the folder on your own computer now. Do you see the files you just added?

Get the missing files to your computer using the command `git pull`.

# [github-fork]

Fork the [Lapio-Gallery repository](https://github.com/Coolnesss/lapio-galleria). Instructions on how to fork can be found [here](https://help.github.com/articles/fork-a-repo/).

[Clone](https://help.github.com/articles/fork-a-repo/#step-2-create-a-local-clone-of-your-fork) your fork to your own computer as you did on week one in the exercise [\[git\]](https://github.com/HY-TKTL/lapio2016/wiki/Computing-Tools-for-CS-studies-exercises-week-1%3A-Department%27s-Ubuntu-environment#git).

# [my-info]

Add a new [JSON](https://en.wikipedia.org/wiki/JSON) file to the folder called `profiles` in your fork.
Name it so that there's no conflicts between anybody's files. You can use your name or your login id, for example `myid.json`

Look at the `template.json`-file and change the  `name`-, `picture`-, `ircnick`-, `description`- and `homepage`-fields to match your information.

# [git-commit]

When you're done, commit your changes to version control (name the commit descriptively!) and push your commit to the master-branch of your fork. Instructions can be found for example [here](https://help.github.com/articles/adding-a-file-to-a-repository-from-the-command-line/).

In actual projects you should not push to master branch if you're going to make a pull request, like we are in the next assignment.

# [github-pull-request]

Once you've pushed your changes you can make a
[pull request](https://help.github.com/articles/about-pull-requests/).

Follow the  [instructions](https://help.github.com/articles/creating-a-pull-request/#creating-the-pull-request). Remember to give your pull request a descriptive title.

Once you've done the pull request, the changes that it makes to the repository can be merged to the original repository. This can be done only by users with push-rights to the repository, such as the paja-instructors.

Your pull request will also be reviewed before the merge. Remember to check your GitHub notifications, in case you get any feedback on your pull request. If you did, fix the errors.

Once your pull request has been merged, your profile will be visible at https://coolnesss.github.io/lapio-galleria/.

# [irssi-recap]

On week 1 we left a screen running on a department server, containing our irc-session. We also made an alias called `irc` that connects to the server and resumes the screen.

Make sure that that alias works, and if for some reason it doesn't let you back into your irssi session, redo the assignment and make it work!

# [irssi-nickcolor]

We'll be installing some scripts to irssi (our IRC-client) that will make our lives easier. Let's start by searching from the irssi-script index https://scripts.irssi.org/ a script called `nickcolor.pl`. It will colour the names of everyone chatting on any channel with different colours, so that we can see who's saying what more clearly.

Download the .pl script from the site and save it to the folder that is mentioned on the site. Now open your own screen that has irssi open (using the alias) and run the command `script load nickcolor.pl`. Have a look at your channels. The next time someone says something, they'll be coloured!

# [irssi-more-scripts]

Have a look at the index page and download a couple of scripts from there. Occasionally melkki or some other department server you are using might crash. What could you do so that you wouldn't have to rejoin all your channels each time this happens? Find a script that fixes this issue.

# [irc-channels]

Now that your irssi is perfect, you can think of channels you are not yet on. Almost every course has a course channel where you can find help for your assignments.
Check the [freshmen-wiki](http://fuksiwiki.tko-aly.fi/Kurssikanavat), for channels that you are not yet on. The page is in Finnish, but you can see names of english courses and their channels next to them. Join any channels you are not yet on that are of interest to you!

# [Feedback]

Give out [course feedback](https://ilmo.cs.helsinki.fi/kurssit/servlet/Valinta?kieli=en)!!  You’ll get an exercise point!

End of exercises.

There's still the personal feedback where you go through what you should have learned and what you did learn. Further instructions will be given on the course page during week 39.

Checkpoint

Last week we had a couple of risky exercises. It is possible that you have abandoned cronjobs running around paja computers & some shady unprotected ssh keys in your home dir. Or maybe your .htaccess file has slipped into the wrong dir and prevents the world from seeing your website. Let us get these fixed.



1. Check that you have applied a passphrase to your ssh key.
2. Check that you have no cronjobs running.
3. Check that your home dir is not gigantic due to the wget-images script. If you have large files / directories that are not useful to you, delete them all.

Check your points on https://lapiostats.herokuapp.com and tell a paja-instructor or email the course lecturer if something is off.

Have a very lovely autumn and cheers for your other ongoing studies! Remember to thank the paja instructors if they were of assistance.