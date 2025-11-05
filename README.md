# creating the branches

emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout -b dev
Switched to a new branch 'dev'

emmanuelepiola@MBPdiEmmanuele git_exercise % git branch 
* dev
  main

emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
emmanuelepiola@MBPdiEmmanuele git_exercise % ls
emmanuelepiola@MBPdiEmmanuele git_exercise % touch foo.yaml
emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout dev
Switched to branch 'dev'
emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

# creating the foo.yaml files

emmanuelepiola@MBPdiEmmanuele git_exercise % ls
README.md       foo.yaml
emmanuelepiola@MBPdiEmmanuele git_exercise % git add .
emmanuelepiola@MBPdiEmmanuele git_exercise % git commit -m "create foo.yaml"
[main a78c006] create foo.yaml
 Committer: Emmanuele Piola <emmanuelepiola@MBPdiEmmanuele.localdomain>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 4 insertions(+)
 create mode 100644 foo.yaml
emmanuelepiola@MBPdiEmmanuele git_exercise % git push origin main
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 325 bytes | 325.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/ep-sourcesense/git_exercise.git
   d30cfbf..a78c006  main -> main
emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout dev
Switched to branch 'dev'
emmanuelepiola@MBPdiEmmanuele git_exercise % ls
README.md
emmanuelepiola@MBPdiEmmanuele git_exercise % touch foo.yaml
emmanuelepiola@MBPdiEmmanuele git_exercise % ls
README.md       foo.yaml
emmanuelepiola@MBPdiEmmanuele git_exercise % git add .  
emmanuelepiola@MBPdiEmmanuele git_exercise % git commit -m "created foo.yaml in dev"
[dev 333ab72] created foo.yaml in dev
 Committer: Emmanuele Piola <emmanuelepiola@MBPdiEmmanuele.localdomain>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 4 insertions(+)
 create mode 100644 foo.yaml
emmanuelepiola@MBPdiEmmanuele git_exercise % git push origin dev
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 331 bytes | 331.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
remote: 
remote: Create a pull request for 'dev' on GitHub by visiting:
remote:      https://github.com/ep-sourcesense/git_exercise/pull/new/dev
remote: 
To https://github.com/ep-sourcesense/git_exercise.git
 * [new branch]      dev -> dev
emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.


# merging

emmanuelepiola@MBPdiEmmanuele git_exercise % git merge dev
Auto-merging foo.yaml
CONFLICT (add/add): Merge conflict in foo.yaml
Automatic merge failed; fix conflicts and then commit the result.

## accepting the main version of the conflicting file 

emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout --ours foo.yaml 
Updated 1 path from the index

emmanuelepiola@MBPdiEmmanuele git_exercise % git add foo.yaml
emmanuelepiola@MBPdiEmmanuele git_exercise % git commit -m "merge"
[main 1de8f68] merge
 Committer: Emmanuele Piola <emmanuelepiola@MBPdiEmmanuele.localdomain>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly. Run the
following command and follow the instructions in your editor to edit
your configuration file:

    git config --global --edit

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout dev
Switched to branch 'dev'

emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)
emmanuelepiola@MBPdiEmmanuele git_exercise % git push
Enumerating objects: 1, done.
Counting objects: 100% (1/1), done.
Writing objects: 100% (1/1), 222 bytes | 222.00 KiB/s, done.
Total 1 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/ep-sourcesense/git_exercise.git
   a78c006..1de8f68  main -> main
emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout dev 
Switched to branch 'dev'
emmanuelepiola@MBPdiEmmanuele git_exercise % git push        
fatal: The current branch dev has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin dev

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.

emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout dev
Already on 'dev'
emmanuelepiola@MBPdiEmmanuele git_exercise % git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.