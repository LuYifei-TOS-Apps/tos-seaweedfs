# SeaweedFS for TOS 7

SeaweedFS Mini provides S3-compatible object storage on a single NAS using upstream SeaweedFS 4.55.

1. Install the x86_64 or aarch64 package in App Center. Connect an S3 client to `http://<NAS-IP>:19212`, use path-style addressing, and select the `us-east-1` region.
2. Use `tos-seaweedfs` as the access key ID. A NAS administrator can read the generated secret key from `/data/credentials/s3-secret` in a Docker Manager terminal for the `seaweedfs` service.
3. The initial bucket is `tnas`. Upload an object and download it to verify your client configuration. Use separate restricted credentials for client integrations if they need limited bucket access.

Use an HTTPS reverse proxy or trusted private network for clients. The package publishes the S3 API port. Its storage and internal management services run within the same Compose network.

Object data and filer metadata both live in the TOS app's `/data` directory. The initial service credential lives in its `credentials/` subdirectory. Use S3-aware backups or stop the service before making a consistent filesystem copy. Retain secure copies of needed data before uninstalling and remove any preserved data and backups when you intend to delete them.

[Privacy policy](PRIVACY.md) · [SeaweedFS upstream source and Apache-2.0 license](https://github.com/seaweedfs/seaweedfs/tree/4.55)
