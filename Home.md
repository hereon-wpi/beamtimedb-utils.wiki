Build docker:

```
docker build -t ingvord/beamtimedb-utils .
```

Push docker:

```
docker push ingvord/beamtimedb-utils:latest
```

Trim .txt to .json

```
head -n -2 /gpfs/p05/2019/data/11008939/beamtime-metadata-11008939.txt | tail -n +4 > beamtime-metadata-11008939.json
```

Run import

```
node /usr/src/app/js/import_beamtime.js --doorBeamtimeJson beamtime-metadata-11008939.json
```
