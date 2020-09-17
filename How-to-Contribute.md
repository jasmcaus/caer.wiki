How to contribute to the Caer repository
==========================================

As an enthusiastic coder, we suppose you want to contribute some code to the Caer Python Package. For that purpose the Caer project now has a mirror on the GitHub, to simplify everyone's life! All bug fixes, new functionality, new tutorials etc. are (and should be) submitted via GitHub's mechanism of pull requests.

Before you start contributing you should
----------------------------------------

-   Make sure you agree to contribute your code under Caer MIT license.

-   If you are submitting a new algorithm implementation, do a quick search over internet to see whether the algorithm is patented or not. 

-   If you are going to fix a bug, check that it's still exists. 

-   Make sure that nobody beat you into fixing or reporting the issue by doing a search on the Github [Caer issues page](https://github.com/jasmcaus/caer/issues), and making sure that there isn't someone working on it. In the latter, you might provide support or suggestion in the issue or in the linked pull request.

-   If you have a question about the software, then this is **NOT** the right place. In order to post a decent question from the start, feel free to read the official [documentation](http://github.com/jasmcaus/caer/documentation.md).

Before you open up anything on the Caer GitHub page, be sure that you are at the right place with your problem.


Making a good pull request
--------------------------

Following these guidelines will increase the likelihood of your pull request being accepted:

1.  Before pushing your PR to the repository, make sure that it builds perfectly fine on your local system.
2.  Add enough information: like a meaningful title, the reason why you made the commit and a link to the issue page if you opened one for this PR.
3.  Scope your PR to one issue. Before submitting, make sure the diff contains no unrelated changes. If you want to cover more than one issue, submit your changes for each as separate pull requests.
4.  If you have added new functionality, you should update/create the relevant documentation, as well as add tests for it to the testsuite.
5.  Try not to include "oops" commits - ones that just fix an error in the previous commit. If you have those, then before submitting [squash](http://git-scm.com/book/en/Git-Tools-Rewriting-History#Squashing-Commits) those fixes directly into the commits where they belong.
6.  Make sure to choose the right base branch and to follow the [[Coding_Style_Guide]] for your code.
7. Make sure to add test for new functionality or test that reproduces fixed bug with related test data. Please do not add extra images or videos, if some of existing media files are suitable.


Testing and merging pull requests
---------------------------------

2. Once you submit a pull request, one of Caer's developers will review your code. They may ask you to modify your pull request as needed. Please provide a timely response for reviewers (within weeks, not months), otherwise, your submission could be postponed or even rejected.


Happy End
---------

1. Once the reviewer is fine with the pull request, a special approval comment :+1: is put, which signals Caer maintainers to merge your pull request.
2. Last, but certainly not the least! Make sure you get due credit. We try to highlight all the contributions and list major ones in the [[ChangeLog]] and release announcements, but sometimes we may inadvertently forget to do that. Please do not hesitate to remind us, and we will update the ChangeLog accordingly.

Happy Contributing!
