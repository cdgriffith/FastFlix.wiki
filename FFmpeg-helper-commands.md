This will be an ever growing list of FFmpeg commands I find myself using most often and figure others might benefit from. 


## Quiet Down

Remove version info and configuration details
```
ffmpeg -hide_banner
```

Only print errors
```
ffmpeg  -loglevel error
```

## Encoder Details

All Encoders
```
ffmpeg -encoders
``` 

Specific encoder settings  (replace `libx265` with desired encoder)
```
ffmpeg -h encoder=libx265
```

