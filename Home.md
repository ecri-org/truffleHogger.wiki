Welcome to the truffleHogger wiki!

Quick Usage:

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
