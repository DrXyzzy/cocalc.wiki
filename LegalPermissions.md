# Permissions, Legalities, Authorizations, and Related Matters

**Remember:** if you don't find what you need, or if you'd like to ask a question, then please email [help@sagemath.com](mailto://help@sagemath.com) at any time. We'd love to hear from you! Please include a link (the URL address in your browser) to any relevant project or document, as part of your email.

**List of Questions:**

* [I would like to use CoCalc with my 300+ Calculus Students. Can you handle that kind of load?](#massive)
* [May I use CoCalc for commercial purposes?](#com)
* [May I use CoCalc for SageMath development?](#sagedev)
* [How Do I Cite CoCalc?](#citations)
* [What can I store in a project?](#storage-space)
* [What's my sudo/root password?](#root)
* [What if my question isn't answered above?](#no-answer)

### <a name="massive"/>Question: I would like to use CoCalc with my 300+ Calculus Students. Can you handle that kind of load?

Go for it!  We have substantial excess capacity.   For example, [UCLA used CoCalc in their 400+  Calculus class](http://www.math.ucla.edu/~dupuy/calc2fall2013/calc2.html), and dozens of other 100+ courses are using CoCalc.  See https://github.com/sagemathinc/cocalc/wiki/Teaching

### <a name="com"/>Question: May I use CoCalc for commercial purposes?

(Updated May 13, 2015).

**YES**. You may use all CoCalc projects for commercial purposes (e.g., "for personal or company gain"). CoCalc runs entirely on Google Compute Engine Virtual Machines that are paid for by a private company (SageMath, Inc.). Also, all data is stored and offsite backups are done on hardware owned by SageMath, Inc. 

Please see our [privacy policy](https://cocalc.com/policies/privacy.html).

### <a name="sagedev"/>Question: May I use CoCalc for Sage development?

**YES**. You may use CoCalc projects for Sage development. Instructions on how to go about doing this can be at the page
[SageMath-Development-on-CoCalc.md](SageMath-Development-on-CoCalc)

### <a name="citations"/>Question: How do I cite CoCalc?

When writing a research paper, a conference talk, or a book, it is very helpful and appropriate to cite CoCalc. In the `BibTeX` language, one could write.

```
@manual{sage,
  Key          = {CoCalc},
  Author       = {SageMath, Inc.},
  Title        = {CoCalc Collaborative Computation Online},
  note         = {{\tt https://cocalc.com/}},
  Year         = {2016},
}
```

Of course, you should change 2016 to whatever year (or years) during which you used CoCalc.

In ordinary text, one would write

SageMath, Inc., *CoCalc Online Computational Mathematics*, 2016. https://cocalc.com/.

### <a name="storage-space"/>Question: What can I store in a project?

The available webspace is a courtesy to be able to run your computational projects online. It's not for downloading arbitrary stuff from the internet. For more details about our policies, please read https://cocalc.com/policies/terms.html

### <a name="root" /> Question: What's my sudo/root password?

1. You cannot have sudo/root access, because you are on a shared machine and such a global privilege only for administrators. To install a python package locally, see [How to Install Python Packages into CoCalc](How-to-Install-Python-Packages-into-CoCalc)
1. To get internet access, please subscribe to one of the memberships. This page tells you more about this. https://cocalc.com/policies/pricing.html
1. If you tell us which package you need, we might be able to install it system wide for you.

### <a name="no-answer"/>Question: What if my question isn't answered above?

Email [help@sagemath.com](mailto://help@sagemath.com) with lots of details about your question. Do not hesitate to immediately email us, because we are eager to hear from you!


[![Analytics](https://ga-beacon.appspot.com/UA-34321400-3/wiki/LegalPermissions)](https://github.com/igrigorik/ga-beacon)