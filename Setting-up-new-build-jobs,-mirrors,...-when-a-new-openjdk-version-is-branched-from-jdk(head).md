Prerequistes:
* Write access to be able to push to the Adoptium mirror repositories (permission group ???).
* Access to Jenkins utils jobs: https://ci.adoptopenjdk.net/job/build-scripts/job/utils/

## Create the new adoptium mirror
1. OLD use "otterdog" below...: Request from the Eclipse Help Desk a new adoptium github repository is created:
  - OLD: New repository: https://github.com/adoptium/jdk\<NN\>
  - OLD: Access permissions should be the same as existing repostories, eg.copy https://github.com/adoptium/jdk18u
  - OLD: Example Help Desk issue: https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/1405

1. Create the new adoptium github repository using **otterdog**, see: https://github.com/adoptium/ci-jenkins-pipelines/issues/717#issuecomment-1584354164

2. Once the new repository has been created, populate it with a mirror of the upstream openjdk repository:

`git clone --mirror git@github.com:openjdk/jdkNN.git`

`cd jdkNN.git`

`git push --mirror git@github.com:adoptium/jdkNN.git`

Ignore any errors attempting to push to branch "main".
Verify repository populated successfully with branch "master".

3. Delete any upstream "pr/nn" branches

4. Clone the new adoptium repo:

git clone git@github.com:adoptium/jdkNN.git

5. Create the "dev" branch with necessary patches:

`git checkout -b dev origin/master`

Apply "Adoptium" patches, "Files changed" => https://github.com/adoptium/jdk/compare/master...dev

Commit changes and push:

`git push origin dev`

6. Create the "release" branch with necessary patches:

`git checkout -b release origin/master`

Apply "Adoptium" patches, "Files changed" => https://github.com/adoptium/jdk/compare/master...release

Commit changes and push:

`git push origin release`

7. Create the skara mirror job:
  - Duplicate existing job https://ci.adoptopenjdk.net/view/git-mirrors/job/git-mirrors/job/git-skara-jdk/
  - Name git-skara-jdkNN, also edit Build->Execute shell command to call:

`bash ./skaraMirror.sh jdkNN`

8. Build the new git-skara-jdkNN job. It should now mirror any new upstream openjdk commits to master, merge with dev, and create the release branch. Verify the job completes successfully and the repository content looks correct.

9. If "main" branch was auto-created as "default" branch: Raise an Eclipse Help Desk issue to change the "default" branch to "master", and to delete the "main" branch.

## Ensure the temurinNN-binaries repository is created
1. Does https://github.com/adoptium/temurinNN-binaries exist?
2. If not create an Eclipse Help Desk issue to create a new repository using [temurin18-binaries](https://github.com/adoptium/temurin18-binaries) as an example for permissions.
3. Create README.md based on https://github.com/adoptium/temurin18-binaries/README.md

## If jdk(head) has forked to next jdk version, generate new jdk(head) build jobs
1. Create the new jdkNN head pipeline config, eg:https://github.com/adoptium/ci-jenkins-pipelines/pull/720
2. Update JAVA_VERSION in build job generator https://ci.adoptium.net/job/build-scripts/job/utils/job/pipeline_jobs_generator_jdk/ to the new jdk version
3. Run the updated pipeline_jobs_generator_jdk
4. Repeat for the evaluation_ pipeline_jobs_generator as well.

## Create pipeline_jobs_generator_jdkNN job and configuration
1. Create the pipeline job configuration: https://github.com/adoptium/ci-jenkins-pipelines/tree/master/pipelines/jobs/configurations , using the previous version file contents as a basis:
  - Create jdkNN.groovy
  - Create jdkNN_pipeline_config.groovy
  - Create PR and merge
2. Duplicate an existing job: https://ci.adoptopenjdk.net/job/build-scripts/job/utils/job/pipeline_jobs_generator_jdk17u/ and name pipeline_jobs_generator_jdkNN
3. Change JAVA_VERSION parameter to "jdkNN"
4. Build the pipeline_jobs_generator_jdkNN job, and ensure the new pipeline build jobs are created: https://ci.adoptopenjdk.net/job/build-scripts/job/jobs/
5. Repeat for the evaluation_ and release_ pipeline_jobs_generator's as well.

## Run a test pipeline build
1. Build the newly generate pipeline job : https://ci.adoptopenjdk.net/job/build-scripts/job/openjdkNN-pipeline/
2. Verify all build successfully

## Update jdk head pipeline_jobs_generator_jdk job to next head version
1. https://ci.adoptopenjdk.net/job/build-scripts/job/utils/job/pipeline_jobs_generator_jdk/configure, update JAVA_VERSION to the new jdk(head) version.
2. Run the updated job to update the jdk(head) build jobs

## Update website-v2 to support jdkNN
1. https://github.com/adoptium/website-v2

## Update refactor_openjdk_release_tool to support jdk new head version
1. Go to Configure for job https://ci.adoptopenjdk.net/job/build-scripts/job/release/job/refactor_openjdk_release_tool/ and add the new jdk head to the VERSION choices parameter
2. Create an Eclipse Help Desk issue to create the new jdk head binaries repo, base on previous, eg.https://github.com/adoptium/temurin19-binaries (eg.https://gitlab.eclipse.org/eclipsefdn/helpdesk/-/issues/1504)


***
