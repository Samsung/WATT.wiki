## Commit policy

We recommend that use a 1 commit for the pull request. If you want to upload many commits in the same pull request, you have to squash or amend your commits before merging it.

### Commit message

You should add following content to your commit message:

* Title

* Description

* Signed off (You can add the signed-off using git '-s' option)

* Example
```
  WATT patch

  This is example patch for the WATT

  Signed-off-by: WATT <watt@samsung.com>
```
It would be good to comment when the commit is related to known issue.

### Coding styles

We have to abide by the following coding styles:

* Node: Node-style-guide
* Brackets: Brackets-Coding-Conventions
We recommend to run "grunt check" before uploading a pull request.

### Review policy

To merge your pull request, you have to get approved by reviewers.

### Reviewers:

KwangHyuk Kim (hyuki.kim@samsung.com), SangYong Park (sy302.park@samsung.com), Hyunduk Kim (hyunduk.kim@samsung.com), Grzegorz Wolny (g.wolny@samsung.com), Grzegorz Czajkowski (g.czajkowski@samsung.com), Lukasz Slachciak (l.slachciak@samsung.com),