# I'm using OS X, and I want to be able to edit files in my CoCalc project on my laptop using my own local editor

One way to solve this problem is to use sshfs to mount your CoCalc project directly on your own computer using sshfs.   Though sshfs does not come with OS X, it is easy to install as follows:

1. Go to the website https://osxfuse.github.io/
2. Download and install **BOTH** of the packages listed there: FUSE and SSHFS.  These are both very easy to install.
3. Configure ssh access from your computer to CoCalc, e.g., as [explained here](http://blog.sagemath.com/cocalc/2017/09/08/using-ssh-with-cocalc.html).
4. Now open the OS X Terminal and type `sshfs project-id-no-dashes@ssh.cocalc.com: target_dir` to mount.
For example, here I am doing this on my laptop:
```
WilliamsMacBook:~ wstein$ mkdir project
WilliamsMacBook:~ wstein$ sshfs 45f4aab576984ac89f639fd307401ad7@ssh.cocalc.com: project
WilliamsMacBook:~ wstein$ ls project
a			hal.term		narrow-j2.png		sagews-test-report.prom	smc-util		tmp
bin			hsy.term		narrow-jc.png		smc			smc-util-node		tmp2
cc-notebook-demos	ipywidgets.ipynb	notes.md		smc-build		smc-webapp		traceback-j2.png
dev.sagews		jeng.term		npm-debug.log		smc-clone		term			traceback-pre.png
dev.tasks		jupyter2.tasks		psage			smc-k8s			term.term		vpthon.ipynb
dev.time		jupyter2.time		sagews-test-report.json	smc-master		term2.term		wstein.term
```
5. When done, unmount:
```
WilliamsMacBook:~ wstein$ umount project
WilliamsMacBook:~ wstein$ ls project
```

You may want to type `man sshfs` to see some of the options.


