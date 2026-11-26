# SeaweedFS for TOS privacy policy

The S3 service stores object contents, names, metadata, and bucket settings that you send to it. It also stores credentials and permissions configured for the local service. A NAS administrator controls the app-data directory and backups. Docker Manager may retain request or runtime metadata such as operations, addresses and error messages in service logs.

The package disables upstream SeaweedFS usage telemetry and configures local storage. Docker Engine downloads the upstream image from GitHub Container Registry before starting an uncached image. GitHub receives standard image request and network metadata. If you configure another storage destination or S3 client, that system receives the data and credentials required for the actions you choose. The package maintainer does not receive stored objects, credentials, or request logs.

Use the generated key only for administration, and configure restricted keys for clients. The service runs as an unprivileged account. Restrict access to Docker Manager, app-data directories, and backups. Use secure transport for connections carrying objects and credentials.

The NAS administrator sets object retention, log retention, and backup retention. Use an authenticated S3 client to read, replace, or delete objects. Remove any retained data and backup copies when you intend to delete the full local copy. Contact the NAS administrator for data requests. Report packaging issues without attaching credentials or object contents.
