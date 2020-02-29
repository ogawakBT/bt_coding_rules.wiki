### patch

- making patch

apply change to files. (Don't commit)

```
git diff > patch
```

- apply patch 

```
patch -p1 --forward < ./ext/patch 
```

```--forward``` option igores patch if it is already applied
