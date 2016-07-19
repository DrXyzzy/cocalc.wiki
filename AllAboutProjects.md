# All about Projects!

Add the following:
* @hsy's question
* how to add a new project
* how to add collaborators
* hiding projects
* deleting projects
* changing the title and description
* quotas

List of Questions:

* [I want to categorize my projects](#hashtags)
* [How can I move a file from one project to another?](#move-between-projects)
* [How can I create public projects on SageMathCloud?](#public)
* [If I "share" a file, does it become public to everyone and/or searchable?  Or is the only way to get to it via a link and a SageMath account?](#share-file)
* [How Do I Restart a project?](#"how-to-restart")
* [I can access some of my files/projects in my SageMathCloud account but not others in that same account. What's wrong?](#some-files-not-others)
* [What can I store in a project?](#storage-space)
* [I created an ssh key in my project; how do I easily copy it?](#ssh-key-copy)
* [I would like to use hashtags to describe my projects](#hashtags)
* Large-Scale Scientific Computations:
  * [I want to start long-running numerically intensive computations on SageMathCloud.  What are the current limitations?](#limits)
  * [I need some scratch space](#scratch)
  * [I want to see all processes running in my project](#top)
  * [I want to know how much memory I am using](#smem)
  * [How do I raise the limit on the number of output messages per cell in a Sage worksheet?](#mesglimit)

* [I want to XXX, but I don't see XXX above](#fundamental-theorem)

* Highly related is the file ["How to SSH into your own SageMathCloud project"](SSH-Instructions.md)


### <a name="move-between-projects" /> Question: How can I move a file from one project to another?

This is currently done with the "copy" command, not the "move" command. That's for the safety of your files. If you like, you can copy the file from one project to another, and then delete the original.

### <a name="public"/>Question: How can I create public projects on SageMathCloud?

You can make individual files and folders public.  Pull up information for a file (click the info icon), and click on "Share Publicly".  Once you do this, simply share the URL that is displayed in the top of your browser when you look at the file (or directory).  Anybody else who views that link will see the file, and can create an account and copy it to their own project.

You can also publish Jupyter notebooks via a Publish button -- see [this video](http://youtu.be/QcOK-LRCW38).

### <a name="share-file" /> Question: If I "share" a file, does it become public to everyone and/or searchable?  Or is the only way to get to it via a link and a SageMath account?

When you click "Share Publicly" in the info dialog for a file or directory, then yes, it does become public to everyone (as the name "publicly" suggests).   It is *NOT* searchable (via Google, say) right now, but may become searchable later, when I implement something to encourage that.  The only way to get it today is via a link, after you share it publicly.  But that is temporary. The person getting the link does *not* need a SageMath account -- try opening the link in private browsing mode to see.

### <a name="how-to-restart"/>How Do I Restart a project?

First, when the project is open, you should see an icon with a wrench marked "settings." This is near the top of the window, towards the left about 1/4th of the way across your screen. Click on that wrench.

Second, there is a box with several items in it, called "Project Control." There is an icon with some gears next to that. Often you have to scroll-down to find that box.

Third, inside that box, there is a button marked "Restart Project..." with a lightening bolt. Click that. By the way, the reason a lightening bolt was used is that this is not a minor operation: all computations will be stopped (in UNIX-language, that means "all processes will be killed") and you will lose any data that is unsaved. Then again, the cloud-storage system in SageMathCloud saves very often. On the other hand, it will update the project code, and start the project running again.

Fourth, after you click on the "Restart Project..." icon, a warning pops up. Read the warning, and then click on "Restart Project Server" if you want to restart the project. Otherwise, hit "cancel."

Fifth, give the project a good 30 seconds to restart. A lot has to happen, and it might take some time.


### <a name="some-files-not-others"/>Question: I can access some of my files/projects in my SageMathCloud account but not others in that same account. What's wrong?

Sometimes this can happen if you are using multiple SageMathCloud accounts in the same browser. This can happen even if you are not using two different accounts simultaneously.

We have a short help page, [Tips for using more than one SageMathCloud account](TipsForMoreThanOneAccount.md) which discusses this. The suggestions there will make it work very smoothly for you.

### <a name="storage-space"/>Question: What can I store in a project?

The available webspace is a courtesy to be able to run your computational projects online. It's not for downloading arbitrary stuff from the internet. For more details about our policies, please read https://cloud.sagemath.com/policies/terms.html

### <a name="ssh-key-copy"/> Question: I created an ssh key in my project; how do I easily copy it?

If you type `ssh-keygen` in a terminal, then you'll generate an ssh key, which you might use with github (say) or sage's trac to easily push and pull to repositories.  To copy this ssh key, you could type `cat .ssh/id_rsa.pub` and copy in the terminal, but you'll have to manually delete a bunch of newlines.  Alternatively, do the following:

  1. In the project file list, click on the icon that looks like an eye in the middle on the right side of the screen to reveal hidden files (those that start with a dot).

  2. Click on the `.ssh` directory -- you can easily find it by typing "ssh" in the search box labeled "choose files..." on the left.

  3. Click on `id_rsa.pub`, then highlight everything and copy as usual.

  4. Click the eye again to turn off viewing hidden files.

Alternatively, type this into the small "terminal command" box in "files": `cat ~/.ssh/*.pub`. Below the box, you can conveniently copy/paste it!

You can also type the following into a full terminal: `open ~/.ssh/id_rsa.pub`

### <a name="hashtags"/>Question: "I would like to use hashtags to describe my projects" or "I want to categorize my projects"

You can put `#foo` in the title or description of any project.  When you view your list of projects a button will appear for each hashtag, which you can click to show only projects with that tag.  There is also excellent support for hashtags in task lists (SageMathCloud's todo list functionality).

### <a name="limits"/>Question: I want to start long-running numerically intensive computations on SageMathCloud.  What are the current limitations?

Open your project and click on Settings.  The default limitations are listed under "Quotas" in the lower left.  These can be raised, as mentioned there.  Notes:

1. Projects on free non-members only Virtual Machines will get restarted regularly (these are hosted on Google preemtible instances).  You can check if a VM rebooted by typing "uptime".   crontab files are persistent.

3. If a project isn't used (via the web-based UI) for the idle timeout (as listed in quotas), then all processes in that project are terminated and the user is removed (so ssh into the project also is not possible).  You can [pay to raise](https://cloud.sagemath.com/policies/pricing.html) the idle timeout.

### <a name="scratch"/>Question: I want some scratch space

Use /tmp.  Files in /tmp may be deleted at any time, and aren't backed up.

### <a name="top"/>Question: I want to see all processes running in my project

Type exactly the following in a full terminal (+New--> Terminal) to see all processing running in a project:

    htop

You can kill things, etc.  See <http://linux.die.net/man/1/htop>.

### <a name="smem"/>Question: I want to know how much memory I am using

Type exactly the following in a full terminal (+New--> Terminal):

    smem -tk

It lists all processes and the bottom line shows the total sum.
The last `RSS` column is probably the most interesting one, for more consult `man smem`.   The total used memory is also listed under 'Project usage and quotas" in project settings.


### <a name="mesglimit"/>Question: How do I raise the limit on the number of output messages per cell in a Sage worksheet?

    import sage_server
    sage_server.MAX_OUTPUT_MESSAGES=100000

See [this published worksheet](https://cloud.sagemath.com/projects/4a5f0542-5873-4eed-a85c-a18c706e8bcd/files/support/2014-11-01-155354-too-many-messages.sagews) for more details.

Also, type `sage_server.[tab key]` to see information about other limitations.

### <a name="fundamental-theorem"/> Question: I want to XXX, but I don't see XXX above.

Do not hesitate to email THE LINK TO YOUR PROJECT TO help@sagemath.com or <https://groups.google.com/forum/?fromgroups#!forum/sage-cloud>
