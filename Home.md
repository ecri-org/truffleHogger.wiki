Welcome to the truffleHogger wiki!


## What is the difference between this and the TruffleHog?

The main difference is that this app continues to scan with entropy. TruffleHog has since dropped support for entropy due to high false positive rates. We maintain this functionality and also allow tuning of entropy limits, something the original TruffleHog app did not do. Our changes may yield better results if you can tune the right values for the project your working with.

> Entropy scanning has a HIGH rate of false positives! This may not be an effective means of scanning! Nonetheless we attempt it.

It is recommended to use this tool in conjunction with others.

> This fork will not maintain upstream regex rules, so you may want to continue using Trufflehog too!


## Quick Usage:

If you have a git repo or directory you wish to scan, you can do the following.

Given the current directory layout below, where `my-git-repo` is the repo you wish to scan:
```text
├── repos
│   └── my-git-repo
│       ├── file1
│       └── file2
```

You can run the following command:

```shell
docker run -it --rm \
  -v "$(pwd):/pwd:ro" \
  ghcr.io/ecri-org/trufflehogger:latest --json --json-streaming file:///pwd/repos/my-git-repo
```

If you wish to not have json output you can run:
```shell
docker run -it --rm \
  -v "$(pwd):/pwd:ro" \
  ghcr.io/ecri-org/trufflehogger:latest file:///pwd/repos/my-git-repo
```

If you wish to print the git diff for when the secret was added, add the following flag `--print-diff`.

If you wish to see the secret value, use `--show-secrets`.

For more flags, see `--help`.
