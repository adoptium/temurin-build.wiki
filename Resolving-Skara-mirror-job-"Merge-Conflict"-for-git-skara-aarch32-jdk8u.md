##  Problem
Occasionally the [git-skara-aarch32-jdk8u](https://ci.adoptopenjdk.net/view/git-mirrors/job/git-mirrors/job/adoptium/job/git-skara-aarch32-jdk8u) mirror job for the https://github.com/adoptium/aarch32-jdk8u mirror repo will fail due to a merge conflict in the common/autoconf/generated-configure.sh file for the "release" branch.
The likely cause is an adoptium patch which causes a re-gen of this file, conflicts with an upstream change.

## Prereqs
* Write(push) authority to the mirror repo: https://github.com/adoptium/aarch32-jdk8u

## Solution
1. Clone mirror-scripts:

`git clone https://github.com/adoptium/mirror-scripts.git`

2. Run the mirror script:

`bash ./skaraMirror.sh aarch32-port-jdk8u git@github.com:adoptium/aarch32-jdk8u.git`

It should fail with the merge conflict the same as the jenkins job.
Possibly .hgtags or common/autoconf/generated-configure.sh.

3. The merge conflict will come from trying to merge a tag into the release branch, eg:

`"Merging build tag $tag into release branch"`

4. Resolve the conflict by going into the merge workspace repo (workspace/aarch32-port-jdk8u) and complete the merge by running autogen.sh to re-gen the common/autoconf/generated-configure.sh file:

`cd workspace/aarch32-port-jdk8u`

`git status` (check conflict is as expected)

5. If common/autoconf/generated-configure.sh is in conflict, run:

`bash common/autoconf/autogen.sh`

6. If .hgtags is also in conflict, edit the file, go to the bottom and resolve .hgtags to contain both HEAD and upstream tags, ensure only one occurrence of each tag exists.

7. Add and commit the resolved conflict:

`git add common/autoconf/generated-configure.sh`

`git add .hgtags`

`git commit -s -m"Resolve merge conflict"`

8. Complete the merge by tagging the resultant commit, **replacing ${tag} with the tag from the "Merging build tag _$tag_ into release branch" message from the skaraMirror.sh script output**:

`git tag -a "${tag}_adopt" -m "Merged ${tag} into release"`

9. Push the resolved conflict to the remote repo:

`git push --tags origin release`

10. Now delete the "workspace" directory and repeat from point (2.) to see if it now succeeds, if not there is probably another conflict, thus repeat steps 3-9 above.

