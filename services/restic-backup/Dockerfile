# restic + kubectl + rclone, baked in rather than apk-installed at every
# CronJob run (see cluster/prod/platform/syncthing-backups-restic/
# backup-cron.yaml and backblaze-copy-cron.yaml for what actually uses this).
#
# kubectl execs into each app's own postgres/mariadb pod for a logical dump
# over its trusted local socket - this image never carries or sees any app's
# DB credentials itself.
#
# rclone backs restic's `rclone:` backend for the Backblaze copy job: restic's
# native s3 backend only reads one global AWS_ACCESS_KEY_ID/SECRET pair, so a
# single `restic copy` process can't hold separate credentials for the local
# Ceph RGW repo and the Backblaze repo at the same time (confirmed against
# restic's own docs - restic/restic#16, open, low priority). Routing the
# Backblaze side through rclone sidesteps this: rclone takes its own
# credentials via RCLONE_CONFIG_*_ACCOUNT/KEY env vars, so the two sides never
# share a credential namespace.
#
# sqlite is for file-backup-cron.yaml's Actual reader pod: Actual's own
# container doesn't ship the sqlite3 CLI and has no officially-sanctioned
# live backup mechanism (unlike Vaultwarden, which has a built-in
# `vaultwarden backup` command run directly against the live pod - no clone
# needed there), so a point-in-time clone of its PVC is mounted read-write
# into a pod running THIS image instead, where `sqlite3 <file> .dump` can run
# (write access lets sqlite perform its normal WAL checkpoint/recovery on
# open - the clone is disposable, so that's fine). A plain-text .dump also
# dedupes in restic far better than copying the raw db file, same reasoning
# as the pg_dump/mysqldump targets.
FROM restic/restic:0.20.0@sha256:93999df80d4ac6cb148e82d2ef1fe6a81996f17ff535e772723538211b31555a AS restic

FROM alpine:3.25@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e
RUN apk add --no-cache ca-certificates kubectl rclone sqlite
COPY --from=restic /usr/bin/restic /usr/bin/restic
ENTRYPOINT ["/bin/sh"]
