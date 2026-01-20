# setup-wpm

Download, install, and set up [wpm](https://wpm.so?src=setup-wpm) in GitHub Actions.

## Usage

```yaml
- uses: trywpm/setup-wpm@v1
```

By default, if no version is specified, the action installs the latest version of wpm.

You can also explicitly specify a version:

```yaml
- uses: trywpm/setup-wpm@v1
  with:
    wpm-version: v0.1.6
```

## Setup wpm with caching
While wpm installs are fast, you should consider caching the directory to speed up builds, reduce load on the registry, and avoid re-downloading unchanged packages.

You can achieve this by using the `actions/cache` action:

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.wpm/cache
    key: ${{ runner.os }}-wpm-${{ hashFiles('**/wpm.lock') }}
    restore-keys: |
      ${{ runner.os }}-wpm-

- uses: trywpm/setup-wpm@v1
```
