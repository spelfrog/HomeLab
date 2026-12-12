# Temporary remote worker for Immich

Lets a second machine help core1 with a large backlog (thumbnails, video, machine learning).
Used on 2026-12-12 with reihner (`192.168.2.20`, rootless podman).

All commands run on the helper machine. It needs `podman`, `sshfs`, `tmux` and ssh access to
`core@192.168.2.13`.

## Start

1. Tunnel to Postgres and Valkey (check the container addresses first with
   `sudo podman inspect immich-postgres immich-redis` on core1):

   ```sh
   tmux new -d -s immich-worker-tunnel \
     ssh -N -L 127.0.0.1:15432:10.89.2.3:5432 -L 127.0.0.1:16379:10.89.2.2:6379 core@192.168.2.13
   ```

2. Mount the library:

   ```sh
   mkdir -p ~/immich-worker/library
   sshfs -o sftp_server="sudo /usr/libexec/openssh/sftp-server" \
     -o reconnect,ServerAliveInterval=15,ServerAliveCountMax=4,BatchMode=yes,cache=no \
     core@192.168.2.13:/var/data/immich/library ~/immich-worker/library
   ```

3. Machine learning (CPU):

   ```sh
   podman run -d --name immich-ml -p 3003:3003 -v immich-ml-cache:/cache \
     -e MACHINE_LEARNING_MODEL_REVISION=v2 ghcr.io/immich-app/immich-machine-learning:v3
   ```

4. Worker. The image must be the same version as `immich-server` on core1. `read -rs` keeps the
   database password out of the shell history:

   ```sh
   read -rs DB_PASSWORD && export DB_PASSWORD
   podman run -d --name immich-worker --network host \
     --add-host immich-machine-learning:127.0.0.1 \
     -v ~/immich-worker/library:/data \
     -e IMMICH_WORKERS_INCLUDE=microservices -e TZ=Europe/Berlin \
     -e DB_HOSTNAME=127.0.0.1 -e DB_PORT=15432 -e DB_USERNAME=postgres \
     -e DB_DATABASE_NAME=immich -e DB_PASSWORD \
     -e REDIS_HOSTNAME=127.0.0.1 -e REDIS_PORT=16379 \
     ghcr.io/immich-app/immich-server:v3
   ```

5. Keep the machine awake while the worker runs, e.g.
   `systemd-inhibit --what=sleep sleep infinity` in another tmux session.

Optional: add `http://<helper-ip>:3003` in front of the machine-learning URLs in Immich
(Administration → Settings → Machine Learning), so core1's own jobs use the helper too.

## Rules while it runs

- Stop the worker first, before touching the machine-learning container, the mount or the
  tunnel. A worker that loses one of them drops its jobs without marking them failed.
- Stop the worker before Immich on core1 is updated (`podman-auto-update.timer`, 01:00).
  Old worker code against a migrated database can damage data.
- Never `rm -rf ~/immich-worker` while the mount is active: it deletes the library on core1.

## Stop

```sh
podman stop -t 120 immich-worker && podman rm immich-worker
# remove the helper's URL from the machine-learning settings in Immich, wait a minute
podman rm -f immich-ml && podman volume rm immich-ml-cache
fusermount3 -u ~/immich-worker/library && rmdir ~/immich-worker/library ~/immich-worker
tmux kill-session -t immich-worker-tunnel
```

Afterwards run the "Missing" jobs in Immich (Administration → Job Queues) for thumbnails,
smart search, face detection, OCR and video, to redo jobs the worker dropped.
