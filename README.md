# Scoop bucket for auto-org

[Scoop](https://scoop.sh) manifests for [auto-org](https://github.com/danielgerlag/auto-org): the `aorg` command-line tool and the `aorg-server` runtime host. Prebuilt Windows x64 binaries are installed from the GitHub releases.

## Install

Add the bucket once:

```powershell
scoop bucket add autonomous-organization https://github.com/autonomous-organization/scoop-bucket
```

Then install the packages you need:

```powershell
scoop install aorg
scoop install aorg-server
```

## Verify

```powershell
aorg --version
aorg-server --version
```

## Upgrade

```powershell
scoop update
scoop update aorg aorg-server
```

## Uninstall

```powershell
scoop uninstall aorg aorg-server
```

## Documentation

- [auto-org documentation](https://danielgerlag.github.io/auto-org/)
- [Installing auto-org](https://danielgerlag.github.io/auto-org/installing)
