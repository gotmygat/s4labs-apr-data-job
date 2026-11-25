# S4 Labs APR data job

This repository holds one scheduled job and nothing else. Every 6 hours it checks out the
S4 Labs site repository, reads public data from the Base chain, and pushes the refreshed
data files that the dashboards on [apr.s4labs.xyz](https://apr.s4labs.xyz) are built from.

No application code and no secrets live here. The job reaches the site repository with a
deploy key that can write to that one repository only.
