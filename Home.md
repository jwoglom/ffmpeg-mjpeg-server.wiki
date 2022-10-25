Welcome to the ffmpeg-mjpeg-server wiki!


## supervisord configuration

```
#!/bin/bash

CAMERA=$1
if [[ "$CAMERA" == "" ]]; then echo No CAMERA; exit 1; fi
PORT=$2
if [[ "$PORT" == "" ]]; then echo No PORT; exit 1; fi

docker stop $(docker ps|grep ffmpeg-mjpeg-server-$CAMERA|awk '{print $1}') || true
# 172.17.0.1 = docker host IP
docker run \
  --init -t \
  -e STREAM_URL="rtmp://172.17.0.1:1935/$CAMERA" \
  -e FFMPEG_INPUT_OPTIONS="" \
  -e FFMPEG_OUTPUT_OPTIONS="-preset ultrafast -c:v mjpeg -q:v 1 -f mpjpeg -an -r 5" \
  -p $PORT:80/tcp \
  --rm \
  --name ffmpeg-mjpeg-server-$CAMERA \
  jwoglom/ffmpeg-mjpeg-server:v1.0.4
```

```
[program:ffmpeg-mjpeg-server-entrance]
command=/srv/ffmpeg-mjpeg-server/generic.sh entrance 8091
directory=/srv/ffmpeg-mjpeg-server
stderr_logfile=/var/log/ffmpeg-mjpeg-server-entrance/stderr.log
stdout_logfile=/var/log/ffmpeg-mjpeg-server-entrance/stdout.log
user=root
numprocs=1
autostart=true
autorestart=true
```