Because it is sometimes useful to remove all local tags that are not on remote, here is the needed command lines:

```bash
git tag -l | xargs git tag -d
git fetch --tags
```

Source and explanation: https://stackoverflow.com/a/5373319