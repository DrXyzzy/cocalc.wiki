# Developer Pull Request Checklist

To submit a pull request for review add the tag "PR-needs-review" to the request (and remove "PR-needs-work" if it is there).

When you are going to submit a pull request review, here's a list of things to check before submitting it:

- [ ] Ensure there are no debugging console.log messages.  (Sometimes there are good reasons to have console.log or console.warn messages, but such instances are rare.)
- [ ] Make sure that any code you're introducing is actually used.
- [ ] Make sure non-obvious code has some sort of comments, so it's possible for somebody else to understand the code.
- [ ] (It would be nice to have:) Some sort of test of the code... at this stage automated testing of everything is definitely not a requirement. 