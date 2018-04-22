## Caching GitHub Password in Git

```
git config --global credential.helper cache
git config --global credential.helper 'cache --timeout=36000000'
```