# The Developer-Only FAQ

This FAQ is for advanced questions, only of interest to those working on developing SageMathCloud.

## Pull Requests

- [Pull Request Checklist](dev-pr-checklist)

## Frequently Asked Questions:

* [How do I test stuff involving subscriptions/billing?](#billing-test)
* [How do I edit a Sage worksheet in raw mode?](#raw-mode)

### <a name="billing-test"/> Question: How do I test stuff involving subscriptions/billing?

Sign up for Stripe.com. Assuming you've made yourself an admin add your test keys on your account settings page. Then restart your hub. Now test using cards at https://stripe.com/docs/testing You can only use each card once even if you've deleted it.

### <a name="raw-mode"/> Question: How do I edit a Sage worksheet in raw mode?

Go to a terminal and type `ln -s <name>.sagews <name>.txt; open <name>.txt` 

**Warning:** It may seriously confuse the sync system, adversely affecting Timetravel. In any case, last save will update the other one.

[![Analytics](https://ga-beacon.appspot.com/UA-34321400-3/wiki/Developer-FAQ)](https://github.com/igrigorik/ga-beacon)