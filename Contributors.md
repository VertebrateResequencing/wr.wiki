Contributions in the form of pull requests are welcome. If you'd like to aid in wr's development, this document provides a guide for getting started as a new developer. It's suggested you go through this document in order, but skip sections if you're already familiar with them.

## Learn to use wr
Before developing for wr, it's useful to have the context of what it does and how it's used.

1. Read through the [README.md](https://github.com/VertebrateResequencing/wr/blob/master/README.md)
2. Try starting the manager in local mode and adding jobs
3. If you've got LSF or OpenStack environments, try starting the manager in those modes and adding jobs
4. If you've got an S3 bucket, try adding jobs that use wr's built-in S3 mounting
5. If you've got an OpenStack environment, try following the full [OpenStack walkthrough](https://github.com/VertebrateResequencing/wr/wiki/OpenStack-Walkthrough)

## Git & GitHub
To get wr's source code, make changes and contribute them back, you'll need to use Git and make GitHub pull requests.

1. Start with learning the [basics of Git](https://git-scm.com/book/en/v2/Getting-Started-Git-Basics)
2. Learn about [GitHub](https://guides.github.com/activities/hello-world/)
3. Fork the wr repository in to your own account
4. Clone your GitHub fork to your development machine
5. Create a branch for any piece of work you start on, based on the develop branch
6. Add the main wr repository as an "upstream" remote, and keep your branch up-to-date with upstream changes by rebasing your changes on top
7. Add tests for any code you change or add
8. Commit and push your changes to your github fork
9. Submit a pull request to the main wr repository, being sure to compare against the develop branch


