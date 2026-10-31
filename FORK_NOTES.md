# Working with this pandas fork

This repository is Ata Turhan's fork of [pandas-dev/pandas](https://github.com/pandas-dev/pandas). The upstream README, project credits, license, and contribution guidance describe pandas itself.

## Choose the right starting point

- To use pandas in an application, follow the [upstream installation guide](https://pandas.pydata.org/docs/getting_started/install.html).
- To inspect or modify this fork, start with [the contribution guide](.github/CONTRIBUTING.md), [build configuration](pyproject.toml), and [development environment](environment.yml).
- The checked-in environment specifies Python 3.8 and historical tool versions. Review those requirements before creating an environment; this fork does not establish compatibility with a current toolchain.

## Compare with upstream

From a fresh clone:

```bash
git clone https://github.com/ataturhan21/pandas.git
cd pandas
git remote add upstream https://github.com/pandas-dev/pandas.git
git fetch upstream
git remote set-head upstream -a
git log --oneline --left-right HEAD...upstream/HEAD
```

These commands fetch and compare history without merging it. Review the differences and create a working branch before changing code. Follow the upstream contribution process for a proposed pandas change; local fork documentation is not evidence of an upstream contribution.

## License

The existing [BSD 3-Clause license](LICENSE) and [third-party license notices](LICENSES/) apply.
