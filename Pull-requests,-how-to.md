We are going to use a template for the pull requests.
To see the current version of said template, see [this file](https://github.com/bixlabs/documentation/blob/master/PULL_REQUEST_TEMPLATE.md).

Above we'll show how this file looks and the sections it has and which information goes inside each of them:

 
-------------

## Story / Task

Here goes the link and info of the task/story.  
Example:

see [Project-Task|Story](link())

## Migrations

YES | NO


## What this PR does?

Here goes the overview; the explanation of what the PR does, make it concise.  Don't assume reviewers have familiarity with the history.


### Before 

Here goes the explanation of the previous state/ or the bug.
(Add screenshot if necessary)

### After

Here goes what the application does after the new changes.

### Related PRs
List related PRs against other branches:

branch | PR
------ | ------
other_pr_production | [link]()
other_pr_master | [link]()


## How to test / reproduce

- Here goes the steps to do the test.
- Other step.

## TODOs
- [ ] Tests
- [ ] Documentation




At last, @mention team members you want involve, if necessary.



------------
## How to install the file as a template in your repository:

[see](https://help.github.com/articles/creating-a-pull-request-template-for-your-repository/)

1. In the main page of the repository we click in the button `Create New File`  
1. We save it as `PULL_REQUEST_TEMPLATE.md` in the root of the project inside of a *hidden directory*    `./.github/PULL_REQUEST_TEMPLATE.md`.
1. We copy the raw content of [this file](https://github.com/bixlabs/documentation/blob/master/PULL_REQUEST_TEMPLATE.md) there. If we want, we can remove the explanation of each section so it won't appear every time we create a pull request inside our project.
1. Commit the file directly to `master`.  

-------------------

## Sources
* [Pull request templates make code review easier](https://quickleft.com/blog/pull-request-templates-make-code-review-easier/).
* [How to write the perfect pull request](https://github.com/blog/1943-how-to-write-the-perfect-pull-request).
* [GitHub Introduces Issue and Pull Request Templates](https://wptavern.com/github-introduces-issue-and-pull-request-templates)
* [Creating a pull request template for your repository](https://help.github.com/articles/creating-a-pull-request-template-for-your-repository/).
