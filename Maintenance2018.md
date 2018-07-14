tl;dr: Scheduled CoCalc maintenance on **July 21st, 2018**, at around **14:00 UTC** for 2+ hours.

---

## Background

Previous summer [CoCalc migrated its infrastructure](https://github.com/sagemathinc/cocalc/wiki/KubernetesMigration).
This summer, we upgrade several important parts of it, which will require some downtime.
The round of upgrades includes:

* [Kubernetes 1.11](https://kubernetes.io/)
* [Postgres 10 Database](https://www.postgresql.org/docs/10/static/), which also involves maintenance of some large tables.
* Push all back-end services to run on [Ubuntu 18.04](https://ubuntu.com).

This will make the CoCalc service more robust, performant and secure for this fall and the next year.

Finally, **we are sorry for any inconvenience.**
It's impossible to time a pick a timing, which doesn't affect anyone...