Because it is sometimes useful to remove all local tags that are not on remote, here is the needed command lines (for DOS or shell script):

```bash
git tag -l | xargs git tag -d
git fetch --tags
```

In Powershell, you'll have to do:
```powershell
git tag -l | %{git tag -d $_}
git fetch --tags
```

Source and explanation: https://stackoverflow.com/a/5373319