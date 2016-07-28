# Permissions, Legalities, Authorizations, and Related Matters

**Remember:** if you don't find what you need, or if you'd like to ask a question, then please email [help@sagemath.com](mailto://help@sagemath.com) at any time. We'd love to hear from you! Please include a link (the URL address in your browser) to any relevant project or document, as part of your email.

**List of Questions:**

* [I would like to use SageMathCloud with my 300+ Calculus Students. Can you handle that kind of load?](#massive)
* [May I use SageMathCloud for commercial purposes?](#com)
* [May I use SageMathCloud for SageMath development?](#sagedev)
* [How Do I Cite SageMathCloud?](#citations)
* [What can I store in a project?](#storage-space)
* [What's my sudo/root password?](#root)
* [How can I create public projects on SageMathCloud?](#public)
* [If I "share" a file, does it become public to everyone and/or searchable?  Or is the only way to get to it via a link and a SageMath account?](#share-file)
* [What if my question isn't answered above?](#no-answer)

### <a name="massive"/>Question: I would like to use SageMathCloud with my 300+ Calculus Students. Can you handle that kind of load?

Go for it!  We have substantial excess capacity.   For example, [UCLA used SageMathCloud in their 400+  Calculus class](http://www.math.ucla.edu/~dupuy/calc2fall2013/calc2.html), and dozens of other 100+ courses are using SageMathCloud.  See https://github.com/sagemathinc/smc/wiki/Teaching

### <a name="com"/>Question: May I use SageMathCloud for commercial purposes?

(Updated May 13, 2015).

**YES**. You may use all SageMathCloud projects for commercial purposes (e.g., "for personal or company gain"). SageMathCloud runs entirely on Google Compute Engine Virtual Machines that are paid for by a private company (SageMath, Inc.). Also, all data is stored and offsite backups are done on hardware owned by SageMath, Inc. 

Please see our [privacy policy](https://cloud.sagemath.com/policies/privacy.html).

### <a name="sagedev"/>Question: May I use SageMathCloud for Sage development?

**YES**. You may use SageMathCloud projects for Sage development. Instructions on how to go about doing this can be at the page
[SageMath-Development-on-SageMathCloud.md](SageMath-Development-on-SageMathCloud.md)

### <a name="citations"/>Question: How do I cite SageMathCloud?

When writing a research paper, a conference talk, or a book, it is very helpful and appropriate to cite SageMathCloud. In the `BibTeX` language, one could write.

```
@manual{sage,
  Key          = {SageMathCloud},
  Author       = {SageMath, Inc.},
  Title        = {SageMathCloud Online Computational Mathematics},
  note         = {{\tt https://cloud.sagemath.com/}},
  Year         = {2016},
}
```

Of course, you should change 2016 to whatever year (or years) during which you used SageMathCloud.

In ordinary text, one would write

SageMath, Inc., *SageMathCloud Online Computational Mathematics*, 2016. https://cloud.sagemath.com/.

### <a name="storage-space"/>Question: What can I store in a project?

The available webspace is a courtesy to be able to run your computational projects online. It's not for downloading arbitrary stuff from the internet. For more details about our policies, please read https://cloud.sagemath.com/policies/terms.html

### <a name="root" /> Question: What's my sudo/root password?

1. You cannot have sudo/root access, because you are on a shared machine and such a global privilege only for administrators. To install a python package locally, do `pip install --user` ...
1. To get internet access, please subscribe to one of the memberships. This page tells you more about this. https://cloud.sagemath.com/policies/pricing.html
1. If you tell us which package you need, we might be able to install it system wide for you.

### <a name="public"/>Question: How can I create public projects on SageMathCloud?

You can make individual files and folders public.  Pull up information for a file (click the info icon), and click on "Share Publicly".  Once you do this, simply share the URL that is displayed in the top of your browser when you look at the file (or directory).  Anybody else who views that link will see the file, and can create an account and copy it to their own project.

You can also publish Jupyter notebooks via a Publish button -- see [this video](http://youtu.be/QcOK-LRCW38).

### <a name="share-file" /> Question: If I "share" a file, does it become public to everyone and/or searchable?  Or is the only way to get to it via a link and a SageMath account?

When you click "Share Publicly" in the info dialog for a file or directory, then yes, it does become public to everyone (as the name "publicly" suggests).   It is *NOT* searchable (via Google, say) right now, but may become searchable later, when I implement something to encourage that.  The only way to get it today is via a link, after you share it publicly.  But that is temporary. The person getting the link does *not* need a SageMath account -- try opening the link in private browsing mode to see.

### <a name-"no-answer"/>Question: What if my question isn't answered above?

Email [help@sagemath.com](mailto://help@sagemath.com) with lots of details about your question. Do not hesitate to immediately email us, because we are eager to hear from you!


[![Analytics](https://ga-beacon.appspot.com/UA-34321400-3/wiki/LegalPermissions.md)](https://github.com/igrigorik/ga-beacon)