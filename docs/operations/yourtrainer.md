# YourTrainer maintenance and releases

Develop YourTrainer on `yourtrainer-main`. The initial base is the published [T3 Code `v0.1.16` release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.16). Web and desktop are active. The native iOS and Android clients in `apps/mobile` and `apps/mobile-nitro` are parked outside the workspace while their source stays available for upstream merges.

In the fork's GitHub settings, set `yourtrainer-main` as the default branch, allow merge commits for pull requests, and keep Actions disabled.

## Integrate a stable T3 Code release

Set up the upstream remote once per checkout. Regular fetches from `origin` continue to track the fork.

```bash
git config --local remote.upstream.url git@github.com:pingdotgg/t3code.git
git config --local remote.upstream.tagOpt --no-tags
git config --local remote.upstream.skipFetchAll true
```

Pick the exact tag from the [published T3 Code releases](https://github.com/pingdotgg/t3code/releases). Run the release check first and continue after `true`.

```bash
tag=vX.Y.Z
curl -fsS "https://api.github.com/repos/pingdotgg/t3code/releases/tags/$tag" |
  jq -e --arg tag "$tag" '.tag_name == $tag and (.draft or .prerelease | not) and ($tag | test("^v[0-9]+\\.[0-9]+\\.[0-9]+$"))'
```

```bash
git fetch --no-tags upstream "refs/tags/$tag:refs/tags/$tag"
git fetch --no-tags origin yourtrainer-main
git switch --no-track -c "update/t3code-$tag" origin/yourtrainer-main
git merge --no-ff "refs/tags/$tag"
```

Resolve conflicts on the update branch and review any changes to workspace membership before pushing it. Run the relevant checks locally and open the PR against `yourtrainer-main` **in the YourTrainer fork**.

```bash
git push --no-follow-tags -u origin "update/t3code-$tag"
```

On GitHub, choose **Create a merge commit**. After merging, verify that the exact T3 Code tag is in the fork's ancestry.

```bash
git fetch --no-tags origin yourtrainer-main
git merge-base --is-ancestor "refs/tags/$tag" origin/yourtrainer-main
```

Update the parent project's submodule pointer after the merge if the workspace should use the new version.

## Publish a YourTrainer release

Tag the reviewed commit on `yourtrainer-main` using the fork's own `yourtrainer-vX.Y.Z` version. Publish the release manually in the fork's GitHub Releases page using the existing tag.

```bash
git fetch --no-tags origin yourtrainer-main
git tag -a yourtrainer-v0.1.0 origin/yourtrainer-main -m "YourTrainer 0.1.0"
git push --no-follow-tags origin refs/tags/yourtrainer-v0.1.0
```

This process publishes a source release. Packaged installers and app-store distribution are deferred.
