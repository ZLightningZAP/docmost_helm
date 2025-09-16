# docmost

![Version: 0.4.0](https://img.shields.io/badge/Version-0.4.0-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 0.23.1](https://img.shields.io/badge/AppVersion-0.23.1-informational?style=flat-square)

Docmost is an open-source collaborative wiki and documentation software. It is an open-source alternative to Confluence and Notion.

**Homepage:** <https://docmost.com/>

## Source Code

* <https://github.com/docmost/docmost>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| docmost.appUrl | string | `""` | docmost externally accessible URL |
| docmost.disableTelemetry | bool | `false` | Disable telemetry data collection |
| docmost.drawIO.url | string | `"https://embed.diagrams.net"` | Custom draw.io server url (default: https://embed.diagrams.net) |
| docmost.fileUpload.importSizeLimit | string | `"200mb"` | Maximum file import size limit (default: 200mb) |
| docmost.fileUpload.sizeLimit | string | `"50mb"` | Maximum file size per upload (default: 50mb) |
| docmost.jwtTokenExpiresIn | string | `"30d"` | JWT token expiration time (default: 30d) |
| docmost.port | int | `3000` | The port on which the application will run (default: 3000) |
| docmost.postmark.token | string | `""` | Postmark API token (only used when smtp.driver is postmark) |
| docmost.smtp.auth.existingSecret | string | `""` | An existing secret containing the SMTP server username and password |
| docmost.smtp.auth.password | string | `""` | The password for the SMTP server |
| docmost.smtp.auth.username | string | `""` | The username for the SMTP server |
| docmost.smtp.driver | string | `"smtp"` | Mail driver: smtp or postmark |
| docmost.smtp.enabled | bool | `false` | Should SMTP be enabled? |
| docmost.smtp.host | string | `""` | The SMTP server to use for sending emails |
| docmost.smtp.mailFrom.address | string | `""` | The email address from which emails will be sent |
| docmost.smtp.mailFrom.name | string | `"Docmost"` | The name associated with the email address from which emails will be sent |
| docmost.smtp.port | int | `587` | The port to use for the SMTP server |
| docmost.smtp.secure | bool | `false` | Use TLS when connecting to the server, typically for port 465. See nodemailer 'secure' for details |
| docmost.storage.driver | string | `"local"` | Storage driver: local or s3 (default: local) |
| docmost.storage.s3.accessKeyId | string | `""` | AWS S3 access key ID |
| docmost.storage.s3.bucket | string | `""` | AWS S3 bucket name |
| docmost.storage.s3.endpoint | string | `""` | AWS S3 endpoint URL (optional, for non-AWS S3 services) |
| docmost.storage.s3.forcePathStyle | bool | `false` | Force path-style addressing (default: false for AWS, true for others) |
| docmost.storage.s3.region | string | `""` | AWS S3 region |
| docmost.storage.s3.secretAccessKey | string | `""` | AWS S3 secret access key |
| fullnameOverride | string | `""` |  |
| image.pullPolicy | string | `"IfNotPresent"` |  |
| image.repository | string | `"docmost/docmost"` |  |
| image.tag | string | `""` |  |
| imagePullSecrets | list | `[]` |  |
| ingress | object | `{"annotations":{},"className":"","enabled":false,"hosts":[{"host":"chart-example.local","paths":[{"path":"/","pathType":"ImplementationSpecific"}]}],"tls":[]}` | This block is for setting up the ingress for more information can be found here: https://kubernetes.io/docs/concepts/services-networking/ingress/ |
| livenessProbe | object | `{"httpGet":{"path":"/","port":"http"}}` | This is to setup the liveness and readiness probes more information can be found here: https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/ |
| nameOverride | string | `""` |  |
| nodeSelector | object | `{}` |  |
| persistence | object | `{"accessModes":["ReadWriteOnce"],"enabled":false,"existingClaim":"","resources":{"requests":{"storage":"5Gi"}},"storageClassName":""}` | Persistence configuration |
| podAnnotations | object | `{}` | This is for setting Kubernetes Annotations to a Pod. For more information checkout: https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/ |
| podLabels | object | `{}` | This is for setting Kubernetes Labels to a Pod. For more information checkout: https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/ |
| podSecurityContext | object | `{}` |  |
| postgres.appSecretName | string | `"postgres-cluster-app"` | PostgreSQL cluster details secret name |
| readinessProbe.httpGet.path | string | `"/"` |  |
| readinessProbe.httpGet.port | string | `"http"` |  |
| redis.url | string | `""` | Redis cluster URL |
| replicaCount | int | `1` | This will set the replicaset count more information can be found here: https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/ |
| resources | object | `{}` |  |
| securityContext | object | `{}` |  |
| service.port | int | `3000` | This sets the ports more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#field-spec-ports |
| service.type | string | `"ClusterIP"` | This sets the service type more information can be found here: https://kubernetes.io/docs/concepts/services-networking/service/#publishing-services-service-types |
| serviceAccount.annotations | object | `{}` | Annotations to add to the service account |
| serviceAccount.automount | bool | `true` | Automatically mount a ServiceAccount's API credentials? |
| serviceAccount.create | bool | `true` | Specifies whether a service account should be created |
| serviceAccount.name | string | `""` | The name of the service account to use. If not set and create is true, a name is generated using the fullname template |
| tolerations | list | `[]` |  |
| volumeMounts | list | `[]` | Additional volumeMounts on the output Deployment definition. |
| volumes | list | `[]` | Additional volumes on the output Deployment definition. |

## New Features in v0.23.1

This version includes several enhancements:

### File Upload Configuration
- `FILE_UPLOAD_SIZE_LIMIT`: Control maximum file upload size (default: 50mb)
- `FILE_IMPORT_SIZE_LIMIT`: Control maximum file import size (default: 200mb)

### Enhanced Storage Support
- Full S3-compatible storage configuration
- Support for custom S3 endpoints (MinIO, etc.)
- Path-style addressing configuration

### Email Improvements
- Added Postmark email driver support
- Improved SMTP configuration options

### Additional Features
- JWT token expiration configuration
- Telemetry disable option
- Enhanced Draw.IO integration

### Security Enhancements
- Enhanced file upload validation
- Improved authentication token handling

## Migration Notes

When upgrading from v0.20.3 to v0.23.1:

1. **File Upload Limits**: The new version includes default file upload limits. Adjust `docmost.fileUpload.sizeLimit` and `docmost.fileUpload.importSizeLimit` as needed.

2. **S3 Storage**: If using S3 storage, update your configuration to use the new `docmost.storage.s3.*` values instead of environment variables.

3. **Draw.IO URL**: The Draw.IO configuration has been simplified. Update `docmost.drawIO.url` if you use a custom Draw.IO server.

4. **Email Configuration**: If using email, you can now choose between SMTP and Postmark drivers using `docmost.smtp.driver`.

## Example Values

### Basic Configuration
```yaml
docmost:
  appUrl: "https://docs.example.com"
  disableTelemetry: true

redis:
  url: "redis://redis:6379"

postgres:
  appSecretName: "postgres-cluster-app"
```

### With S3 Storage
```yaml
docmost:
  appUrl: "https://docs.example.com"
  storage:
    driver: "s3"
    s3:
      accessKeyId: "your-access-key"
      secretAccessKey: "your-secret-key"
      region: "us-east-1"
      bucket: "my-docmost-bucket"
```

### With Postmark Email
```yaml
docmost:
  appUrl: "https://docs.example.com"
  smtp:
    enabled: true
    driver: "postmark"
    mailFrom:
      address: "noreply@example.com"
      name: "Docmost"
  postmark:
    token: "your-postmark-token"
```