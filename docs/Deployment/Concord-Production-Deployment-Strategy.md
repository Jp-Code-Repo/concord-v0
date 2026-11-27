# Concord Production Deployment Strategy

**Document type:** Deployment strategy and decision record\
**Status:** Approved design, implementation pending\
**Target environment:** Ubuntu production server\
**Production Git branch:** `prod`\
**Deployment model:** Manual, script-driven deployment\
**Image build location:** Ubuntu production server

------------------------------------------------------------------------

## 1. Purpose

This document records the approved approach for deploying Concord to the
Ubuntu production server. It is intended as a reference for
implementation, deployment preparation, and tracking.

This document describes the approved design. It does **not** mean that
the deployment scripts, release directory structure, backup process, or
rollback mechanism have already been implemented.

## 2. Approved deployment workflow

``` text
Development and fixes
        |
        v
Push changes to the `dev` branch
        |
        v
Review and merge approved changes from `dev` into `prod`
        |
        v
Ubuntu production server:
./deploy.sh
        |
        v
Deployment script fetches the latest `prod` branch
        |
        v
Script prepares a separate release directory
        |
        v
Script builds and validates the release
        |
        v
Script activates the new release
        |
        v
Script verifies the deployed application
        |
        +--------------------------+
        |                          |
        v                          v
    Verification passes       Verification fails
        |                          |
        v                          v
 Keep new release active      Restore previous release
```

### 2.1 Workflow decisions

-   Development and routine fixes are pushed to `dev`.
-   Only approved changes are merged from `dev` into `prod`.
-   The Ubuntu server runs production only. It will not host the
    development environment.
-   The operator starts a deployment manually by running `./deploy.sh`.
-   The deployment script fetches the production branch. A separate
    manual `git pull` is not part of the normal deployment routine.
-   The script prepares a separate release rather than modifying the
    currently active release in place.
-   The script builds and validates the candidate release before
    activating it.
-   The script verifies the application after activation.
-   If deployment verification fails, the script should restore the
    previous successful application release.
-   Automated deployment triggers are not part of the initial
    implementation. They may be considered after the manual deployment
    process is proven reliable.

## 2.2 Confirmed initial production network

Concord's initial production deployment is intended for the school's
local network only. Public internet access and a publicly registered
domain are not requirements for this initial deployment.

Confirmed network details:

  Item                         Decision
  ---------------------------- ---------------------------------------
  Deployment scope             School LAN only
  Production host              Ubuntu 24.04.4 LTS server (`mis`)
  Server addressing            Static LAN IP
  Confirmed server IP          `192.168.30.43`
  Planned browser address      `https://192.168.30.43`
  Internal DNS                 Not currently available; not required
  Public domain                Not selected and not required
  Public certificate service   Not part of the initial design
  Concord HTTP/HTTPS           Ports 80 and 443
  Legacy Apache applications   Port 8080

The server's static IP is the initial access address.

### Internal HTTPS and certificate trust

The production browser endpoint uses HTTPS even though the service is
LAN-only. The certificate includes `192.168.30.43` as an IP Subject
Alternative Name (IP SAN).

The internal Certificate Authority and server certificate have been
generated:

-   The internal CA private key is kept on the administrator's
    workstation, outside the repository.
-   The server certificate was issued for `192.168.30.43` with the
    required IP SAN.
-   The certificate was verified against the internal CA.
-   The server certificate and private key were installed on Ubuntu
    under `/opt/concord/shared/certs/`.
-   The certificate directory and private-key permissions have been
    restricted.
-   The production Nginx configuration references the installed
    certificate and key.
-   `COOKIE_SECURE=true` remains the production setting.

Remaining HTTPS tasks:

-   Distribute only the CA public certificate to authorized school
    computers.
-   Install the CA certificate in the trusted certificate stores of
    those computers.
-   Verify HTTPS access and browser authentication from a trusted school
    client.

Until CA trust is distributed, browsers may display certificate warnings
even when TLS encryption is active.

### Existing web services and network coexistence

The Ubuntu server already hosts legacy school applications through
Apache.

To reserve ports 80 and 443 for Concord's Nginx edge while retaining the
existing applications:

-   Apache was moved to port `8080`.
-   The Apache service was restarted and its configuration validated.
-   The existing legacy application URLs were tested successfully using
    port `8080`.
-   Concord's Nginx edge is configured to publish ports `80` and `443`.

The existing firewall rules for ports 80, 10000, and 3306 were
identified as network-administrator-managed rules and handed off for
review. They are not considered finalized Concord firewall rules.

MySQL and Redis must remain unpublished to the LAN and accessible only
through the internal Docker network.

IP-based access remains the initial design. A hostname may be introduced
later if internal DNS becomes available.

## 3. Approved production server directory structure

``` text
/opt/concord/
├── repository/           # Git repository used to fetch production source
├── releases/
│   ├── abc123/           # Previous release, identified by commit
│   └── def456/           # New release, identified by commit
├── current -> releases/def456
├── shared/
│   ├── production.env    # Production secrets, stored outside Git
│   ├── certs/            # TLS certificate and private key
│   └── backups/          # Database and other required backups
└── deploy.sh             # Main deployment entry point
```

### 3.1 Directory responsibilities

  ------------------------------------------------------------------------
  Path                                   Responsibility
  -------------------------------------- ---------------------------------
  `/opt/concord/repository/`             Git repository used to fetch the
                                         approved `prod` branch.

  `/opt/concord/releases/`               Separate, identifiable
                                         application releases.

  `/opt/concord/releases/<commit>/`      Source and release-specific files
                                         for one Git commit.

  `/opt/concord/current`                 Symbolic link identifying the
                                         currently active release.

  `/opt/concord/shared/production.env`   Production environment variables
                                         and secrets outside Git.

  `/opt/concord/shared/backups/`         Backups needed for recovery.

  `/opt/concord/deploy.sh`               Main deployment entry point.
  ------------------------------------------------------------------------

The `current` symbolic link is the pointer to the active release. A
deployment should prepare a new release without modifying the release
currently referenced by `current`. Activation changes the pointer only
after the candidate has passed its pre-activation checks.

The production TLS files are stored under `/opt/concord/shared/certs/`
and are mounted read-only into the Nginx container. They are shared
infrastructure assets, not release-specific files.

Each release must contain its own `docker-compose.yml`, Nginx
configuration, application source, and built frontend assets. The
production environment file, TLS files, and persistent Docker volumes
remain outside individual release directories.

Docker Compose must use the same project name (`concord`) for every
release so that named persistent volumes are not accidentally created
under a different project name. Deployment and rollback commands must
use the candidate or rollback release's Compose file explicitly, while
keeping the shared production environment file and certificate paths
constant.

Because the Compose file mounts the frontend `dist` directory from the
release, activating or restoring a release must also recreate or update
the Nginx container so its bind mount points to that release's assets.
Changing the `current` symlink alone does not change an already-created
container's existing bind mount.

## 4. Deployment components

  ---------------------------------------------------------------------
  Component                          Responsibility
  ---------------------------------- ----------------------------------
  `deploy.sh`                        Main deployment orchestrator.
                                     Fetches production source,
                                     prepares a release, builds and
                                     validates it, activates it, runs
                                     verification, and initiates
                                     recovery when required.

  `rollback.sh`                      Restores a previously successful
                                     application release.

  `healthcheck.sh`                   Verifies service health and
                                     application endpoints after
                                     deployment.

  Release metadata                   Records Git commit SHA, image
                                     tags, deployment timestamp, and
                                     deployment result for each
                                     release.

  Production environment file        Stores production secrets and
                                     environment-specific configuration
                                     outside Git.

  Backup scripts                     Protect both the `concord_iam` and
                                     `concord` databases, along with
                                     other required persistent
                                     production data.
  ---------------------------------------------------------------------

Supporting scripts may be added where they provide a clear
responsibility. The initial system should remain understandable and
maintainable.

## 5. Deployment script responsibilities

The main `deploy.sh` script is expected to perform this sequence:

1.  **Check prerequisites**
    -   Confirm required tools are available.
    -   Confirm Docker and Docker Compose are usable.
    -   Confirm the production environment file exists and is readable.
    -   Confirm required configuration is present without printing
        secret values.
2.  **Fetch production source**
    -   Fetch the latest approved `prod` branch from Git.
    -   Identify the exact commit to deploy.
    -   Do not change the active release during this step.
3.  **Record the current release**
    -   Identify the currently active release.
    -   Record its Git commit and image references.
    -   Preserve it as the rollback target.
4.  **Prepare a separate release**
    -   Create a release directory identified by the target commit.
    -   Check out or export the exact target commit into that directory.
    -   Keep the production environment file and persistent data outside
        the release directory.
5.  **Build production images and assets**
    -   Build the shared PHP base image using the approved PHP runtime
        image-tagging approach.
    -   Build the IAM production image with a commit-specific immutable
        tag.
    -   Build the frontend production assets inside the candidate
        release directory. The build must not write into the active
        release.
    -   Use a pinned Node.js build environment. The current server
        preparation record does not establish that Node.js is installed
        on the Ubuntu host, so the implementation must not assume a
        host-level Node.js installation.
    -   Confirm that the generated `services/concord-frontend/dist`
        directory belongs to the candidate release.
    -   Record the exact image IDs/tags and frontend source commit in
        release metadata.
6.  **Validate the candidate**
    -   Validate the rendered production Compose configuration.
    -   Confirm required images and frontend assets exist.
    -   Run appropriate build-time and application checks.
    -   Stop before activation if a required check fails.
7.  **Handle database migrations safely**
    -   Determine whether the release includes database migrations.
    -   Ensure required backup and migration safeguards are in place.
    -   Run approved migrations in a controlled manner.
    -   Do not assume that a database migration can always be reversed
        automatically.
8.  **Activate the release**
    -   Change the `current` pointer to the candidate release only when
        it is ready for activation.
    -   Run Docker Compose using the candidate release's Compose file,
        the shared `/opt/concord/shared/production.env` file, and the
        fixed Compose project name `concord`.
    -   Recreate or update services whose image or bind-mount source
        changed, including Nginx so it mounts the candidate release's
        frontend assets.
    -   Keep the MySQL and Redis named volumes attached to the same
        Compose project. Do not create release-specific database or
        Redis volumes.
9.  **Verify the deployment**
    -   Run `healthcheck.sh`.
    -   Verify service health and relevant application endpoints.
    -   Record the deployment result.
10. **Recover if deployment fails**
    -   Do not treat the failed deployment as successful.
    -   Restore the previous application release and its matching
        images, assets, and configuration.
    -   Record the failure and recovery result.
    -   Report the failing step and relevant logs.

## 6. Release identification and metadata

Each release must be traceable to the exact source and artifacts used to
deploy it.

At minimum, release metadata should record:

-   Git commit SHA.
-   Image tags or image identifiers.
-   Deployment timestamp.
-   Deployment result, such as successful or failed.
-   Previous release used as the rollback target, where applicable.

The IAM application image must use an immutable, commit-specific tag,
for example:

``` text
concord/iam:<commit-sha>
```

The current production Compose configuration uses `concord/php:8.3` for
the shared PHP base image, while the IAM image tag is configurable
through `IAM_IMAGE_TAG`. Therefore, the current configuration does not
yet implement commit-specific PHP base-image tagging.

Before deployment-script implementation, retain one of these explicit
approaches:

-   Keep the PHP base image as a separately versioned shared runtime
    image, record its exact image ID/digest in each release's metadata,
    and use a stable, controlled build process; or
-   Change the Compose and IAM Dockerfile build configuration so the PHP
    base image also receives an immutable release-specific tag.

Do not claim that both images are commit-tagged until the selected
approach is implemented and verified. A mutable convenience tag such as
`prod` must never be the only way to identify the IAM application image.
The deployment record must identify the exact image used by the release.

## 7. Rollback strategy

### 7.1 Application rollback

The system should retain the previous successful release so a failed
deployment can restore the application to its prior state.

Application rollback includes the matching:

-   Application source release.
-   Docker image references.
-   Frontend assets.
-   Release-specific configuration.

The `current` symbolic link identifies the active release. The rollback
process should restore it to the previous successful release and run
Docker Compose using that release's Compose file, image references,
frontend assets, the same project name (`concord`), and the shared
production environment file. It must recreate or update Nginx when
necessary so its frontend bind mount points to the restored release.
Changing the symlink alone is not a complete application rollback.

A Git pull or fetch does not need to be undone to restore the running
application. The active release is restored independently of the
repository's fetched state.

### 7.2 Database recovery is separate

Application rollback does not automatically roll back database changes.

Concord uses two application databases:

-   `concord_iam`
-   `concord`

Both databases must be included in the backup and recovery design. Their
contents may be related, so recovery planning must account for restoring
a consistent backup set.

Approved safeguards:

-   Take appropriate backups before production migrations.
-   Prefer backward-compatible, additive migrations.
-   Do not automatically run destructive reverse migrations as a generic
    deployment rollback action.
-   Treat database restoration as a deliberate recovery operation with
    its own checks.
-   Protect other required persistent production data as part of the
    backup plan.

A failed application deployment may be recoverable by restoring the
previous application release without restoring the databases, provided
database changes remain compatible with that previous release. If they
are not compatible, a separately planned database recovery may be
necessary.

## 8. Production environment and secrets

The production environment file will live outside the Git repository:

``` text
/opt/concord/shared/production.env
```

Requirements:

-   Never commit the actual production environment file to Git.
-   Keep production secrets separate from development credentials.
-   Restrict file permissions so only authorized server users and
    processes can read it.
-   Do not print secret values in deployment logs or diagnostic output.
-   Validate that required variables are present before deployment.
-   Keep the production environment file available across application
    releases.

The committed example environment template documents required variables.
It is not the actual production secrets file and must not be used with
blank credentials to start production services.

## 9. Backup responsibilities

Backup scripts are part of the approved production design.

The backup and recovery plan must protect:

1.  The `concord_iam` database.
2.  The `concord` database.
3.  Other persistent production data required to restore the platform.
4.  Information needed to identify and restore a consistent backup set.

The backup implementation must define:

-   Backup schedule and retention.
-   Backup destination, including a copy outside the production server's
    local storage.
-   Encryption and access protection for backup files.
-   Database consistency during backup, including both databases in one
    coordinated backup set.
-   Treatment of Redis data, because Redis is configured for both cache
    and queue use. Cache entries may be rebuildable, but queued jobs may
    represent pending work and must not be silently treated as
    disposable cache.
-   Protection of the production environment file, TLS private key, and
    any application-managed uploaded files that are required for
    recovery.
-   Restore procedure.
-   Restore verification.

The exact schedule, retention period, off-host destination, and Redis
queue recovery policy remain decisions to be finalized during Phase 5.

The backup scripts and recovery procedure are not implemented by this
document.

## 10. Deployment operating model

The initial production deployment process is intentionally manual:

1.  Complete and test development work on `dev`.

2.  Push changes to the remote `dev` branch.

3.  Review and merge approved changes into `prod`.

4.  Connect to the Ubuntu production server.

5.  Run:

    ``` bash
    ./deploy.sh
    ```

6.  Review the deployment result.

7.  Investigate any failure using the script output and recorded logs.

The deployment script fetches `prod` itself. Operators should not need
to manually pull the production repository before running the normal
deployment command.

Automatic deployment on every Git push or merge is not included in the
initial design.

## 11. Scope and implementation boundaries

The following decisions are approved:

-   Ubuntu hosts production only.
-   The existing `prod` Git branch is the production source.
-   Production images are built on Ubuntu from the fetched `prod`
    source.
-   Deployment is initiated manually through `./deploy.sh`.
-   The script fetches the production branch itself.
-   Each deployment is prepared in a separate release directory.
-   The `current` symbolic link identifies the active release.
-   A previous successful release is retained for application rollback.
-   Deployment verification determines whether the new release is
    accepted.
-   Application rollback and database recovery are separate operations.
-   Production secrets and backups live outside the Git repository.
-   Release metadata records the source commit, image tags, timestamp,
    and result.

Implementation must preserve the existing Concord application
architecture and production-specific configuration decisions.
Development environment behavior must remain untouched.

## 12. Complete production roadmap

This roadmap records the overall production preparation and deployment
work. Statuses reflect the current project progress at the time this
document was updated.

  -----------------------------------------------------------------------
  Phase                   Scope                   Status
  ----------------------- ----------------------- -----------------------
  1                       Establish DEV           Complete
                          environment

  2                       Document DEV            Complete
                          environment

  3                       Assess production       Complete
                          readiness

  4                       Implement               In progress
                          production-specific
                          changes on `prod`

  5                       Implement backup and    Not started
                          recovery

  6                       Establish deployment    Design approved;
                          and rollback            implementation pending

  7                       Deploy and verify PROD  Not started
                          on Ubuntu
  -----------------------------------------------------------------------

### Phase 4 detailed checklist

#### 4.1 Repository and production baseline

-   [x] 4.1 Inspect Git branches and history.
-   [x] 4.2 Compare DEV and PROD histories.
-   [x] 4.3 Switch to the existing `prod` branch.
-   [x] 4.4 Review the production Compose baseline.
-   [x] 4.5 Review the IAM production Dockerfile.
-   [x] 4.6 Review the shared PHP image and runtime configuration.
-   [x] 4.7 Review Docker build exclusions and Composer dependencies.
-   [x] 4.8 Review Nginx and FastCGI configuration.
-   [x] 4.9 Establish authentication-session and cookie requirements.

#### 4.2 Production configuration

-   [ ] 4.10 Complete and approve production Compose configuration.
    -   [x] Align MySQL initialization with the two approved databases.
    -   [x] Remove the HR database and user initialization.
    -   [x] Define production database and Redis environment variables.
    -   [x] Keep MySQL and Redis unpublished to the host.
    -   [x] Configure Nginx to publish ports 80 and 443.
    -   [x] Validate Compose syntax locally using
        `.env.production.example`.
    -   [ ] Validate the rendered configuration on Ubuntu.
    -   [ ] Verify all production service dependencies and runtime
        behavior.
-   [x] 4.11 Select Ubuntu as the production image-build location.
-   [x] 4.11.1 Confirm LAN-only production access.
-   [x] 4.11.2 Confirm static production server IP: `192.168.30.43`.
-   [x] 4.11.3 Confirm that internal DNS and a public domain are not
    prerequisites.
-   [ ] 4.11.4 Finalize production environment and image handling.
    -   [x] Create the production environment template.
    -   [x] Establish `/opt/concord/shared/production.env` as the
        production secrets location.
    -   [x] Define the initial production image configuration.
    -   [ ] Implement required-variable and secret validation.
    -   [ ] Implement commit-specific image tagging in the deployment
        process.
-   [x] 4.12 Prepare production PHP and Nginx configuration.
    -   [x] Prepare the production PHP base image configuration.
    -   [x] Configure production OPcache behavior.
    -   [x] Prepare the IAM production Dockerfile.
    -   [x] Prepare the Nginx HTTPS configuration.
    -   [ ] Validate Nginx configuration in the production container.
    -   [ ] Verify Nginx-to-IAM integration on Ubuntu.

#### 4.3 Production server preparation

-   [x] 4.13.1 Install Docker Engine on Ubuntu.
-   [x] 4.13.2 Install Docker Compose.
-   [x] 4.13.3 Verify Docker container execution using `hello-world`.
-   [x] 4.13.4 Move Apache to port 8080 to reserve ports 80 and 443 for
    Concord.
-   [x] 4.13.5 Validate Apache configuration and restart the service.
-   [x] 4.13.6 Verify legacy applications through port 8080.
-   [x] 4.13.7 Prepare `/opt/concord/shared/certs/`.
-   [x] 4.13.8 Install the server certificate and private key on Ubuntu.
-   [ ] 4.13.9 Distribute the internal CA public certificate to
    authorized school computers.
-   [ ] 4.13.10 Verify trusted HTTPS access from a school client.

#### 4.4 Production build and runtime validation

-   [x] 4.14 Perform initial production build validation on Windows.
    -   [x] Build PHP base image.
    -   [x] Build IAM production image.
    -   [x] Verify image tags and metadata.
    -   [x] Verify production OPcache configuration.
    -   [x] Verify Laravel application bootstrap.
    -   [x] Verify PHP-FPM configuration.
    -   [x] Verify required PHP extensions.
    -   [x] Verify Laravel writable-directory permissions as `www-data`.
    -   [x] Verify IAM route registration (40 routes).
    -   [x] Run the frontend production build (`tsc -b && vite build`).
    -   [x] Run `npm audit --omit=dev`; zero production dependency
        vulnerabilities reported.
    -   [ ] Review non-blocking Vite configuration and bundle-size
        warnings after deployment.
-   [ ] 4.15 Validate production build and runtime on Ubuntu.
    -   [ ] Fetch the approved `prod` commit.
    -   [ ] Build production images on Ubuntu.
    -   [ ] Build production frontend assets.
    -   [ ] Verify IAM runtime with MySQL and Redis.
    -   [ ] Verify Nginx-to-IAM integration over the internal Docker
        network.
    -   [ ] Verify HTTPS and browser authentication from a trusted
        school client.

#### 4.5 Production documentation and approval

-   [ ] 4.16 Review and finalize production configuration documentation.
-   [ ] 4.17 Resolve the remaining implementation decisions recorded in
    Sections 14.2 through 14.5 and review all production-specific changes.
-   [ ] 4.18 Commit and push approved production changes.

### Phase 5: Backup and recovery

-   [ ] Define backup scope for `concord_iam`, `concord`, and other
    required persistent data.
-   [ ] Define a coordinated backup method for both databases and verify
    database consistency.
-   [ ] Decide how Redis queue data is protected or safely drained
    during backup and maintenance.
-   [ ] Define backup schedule, retention, encryption, and an off-host
    destination.
-   [ ] Define protection and recovery of `production.env`, TLS private
    key, and any required uploaded files.
-   [ ] Implement backup scripts and backup-set metadata.
-   [ ] Implement and document restore procedures.
-   [ ] Perform a restore test and verify application/database
    usability.

### Phase 6: Deployment and rollback

-   [x] Approve the manual, script-driven deployment workflow.
-   [x] Approve separate release directories and the `current` symbolic
    link.
-   [x] Approve commit-specific IAM image identification and release
    metadata; PHP base-image versioning remains to be finalized.
-   [x] Approve separate application rollback and database recovery
    procedures.
-   [ ] Implement the `/opt/concord/` directory structure.
-   [ ] Implement release preparation from the fetched `prod` commit.
-   [ ] Implement commit-specific Docker image tags.
-   [ ] Implement `deploy.sh`.
-   [ ] Implement `healthcheck.sh`.
-   [ ] Implement `rollback.sh`.
-   [ ] Implement release metadata and deployment logs.
-   [ ] Test a successful deployment.
-   [ ] Simulate a failed deployment and verify application rollback.

### Phase 7: Production deployment

-   [x] Prepare the Ubuntu production host and required Docker tooling.
-   [x] Install and verify Docker Engine and Docker Compose.
-   [x] Generate and install the internal CA-issued server certificate.
-   [ ] Distribute the CA public certificate to authorized school
    computers.
-   [ ] Configure production secrets outside Git.
-   [ ] Complete production firewall verification with the network
    administrator.
-   [ ] Prepare the production repository and release structure.
-   [ ] Build and deploy the first production release.
-   [ ] Verify application, database, cache, HTTPS, and authentication
    behavior.
-   [ ] Verify backup execution and recovery readiness.
-   [ ] Record production deployment acceptance.

## 13. Production Implementation Status and Remaining Work

This section summarizes the remaining implementation work and records
the current production preparation status. The detailed phase checklist
above remains the primary progress tracker.

### 13.1 Production repository changes

The following production-specific configuration changes have been
prepared. Their final review and approval are still in progress:

-   [x] Production Docker Compose configuration updated.
-   [x] MySQL initialization aligned with the two approved databases:
    `concord` and `concord_iam`.
-   [x] HR database and user initialization removed.
-   [x] Production environment template created.
-   [x] Production PHP configuration prepared.
-   [x] Production PHP base image Dockerfile updated.
-   [x] IAM production Dockerfile updated.
-   [x] Nginx HTTPS configuration prepared.
-   [x] Production Compose syntax validated locally using the example
    environment file.

The following work remains:

-   [ ] Complete the review of all production-specific changes.
-   [ ] Validate the production configuration on Ubuntu.
-   [ ] Build production images on Ubuntu from the fetched `prod`
    commit.
-   [ ] Build and verify production frontend assets.
-   [ ] Verify IAM runtime with MySQL and Redis.
-   [ ] Verify Nginx-to-IAM integration.
-   [ ] Verify trusted HTTPS and browser authentication.
-   [ ] Commit and push the approved production changes.

### 13.2 Production server preparation

The following infrastructure preparation has been completed:

-   [x] Ubuntu production host prepared.
-   [x] Docker Engine and Docker Compose installed and verified.
-   [x] Apache moved to port 8080.
-   [x] Existing legacy applications verified through port 8080.
-   [x] Internal CA and IP-SAN server certificate generated.
-   [x] Server certificate verified against the internal CA.
-   [x] Server certificate and private key installed under
    `/opt/concord/shared/certs/`.

Remaining tasks:

-   [ ] Distribute the CA public certificate to authorized school
    computers.
-   [ ] Verify trusted HTTPS access from a school client.
-   [ ] Complete production repository and release directory
    preparation.
-   [ ] Create the production secrets file at
    `/opt/concord/shared/production.env`.
-   [ ] Verify production firewall access with the network
    administrator.

### 13.3 Deployment and rollback

-   [ ] Implement the `/opt/concord/` directory structure.
-   [ ] Implement release preparation from the fetched `prod` commit.
-   [ ] Implement commit-specific Docker image tags.
-   [ ] Implement `deploy.sh`.
-   [ ] Implement `healthcheck.sh`.
-   [ ] Implement `rollback.sh`.
-   [ ] Implement release metadata and deployment logs.
-   [ ] Test a successful deployment.
-   [ ] Simulate a failed deployment and verify application rollback.

### 13.4 Backup and recovery

-   [ ] Implement backups for both Concord databases.
-   [ ] Include other required persistent production data.
-   [ ] Define backup schedule and retention.
-   [ ] Define backup protection and destination.
-   [ ] Document database and platform restoration.
-   [ ] Perform a restore test.

### 13.5 Current implementation status

The production deployment architecture has been approved.
Production-specific configuration and initial Ubuntu infrastructure
preparation are underway or completed as recorded in the detailed
checklist.

The Ubuntu host has Docker installed, legacy Apache applications have
been moved to port 8080, and the internal HTTPS server certificate has
been installed. The frontend production build succeeds on the Windows
development workstation, and `npm audit --omit=dev` reports zero
production dependency vulnerabilities.

The reviewed local production changes remain uncommitted and unpushed.
Concord has not yet been deployed to Ubuntu. The production release
structure, deployment scripts, backup and recovery procedures, and
rollback testing remain pending.

The next immediate objective is to resolve the remaining implementation
decisions, finalize the production-specific repository changes, and
obtain approval before committing and pushing them. Ubuntu-side Compose
validation and image/runtime validation remain outstanding.

## 14. Production configuration review findings

**Review date:** 27 November 2026\
**Review basis:** Current production configuration changes and recorded
Ubuntu preparation. Items below distinguish inspected configuration from
work that still requires implementation or runtime verification.

### 14.1 Findings confirmed by configuration review

The following items were reviewed in the current production changes:

-   Docker Compose sets Laravel to production mode and disables
    application debug mode.
-   The edge service publishes ports 80 and 443 and mounts the TLS
    certificate directory read-only.
-   MySQL and Redis are not published to host ports in the production
    Compose configuration.
-   MySQL initialization creates only the approved `concord` and
    `concord_iam` databases and their application users. The init script
    runs only when the MySQL data directory is initialized; it does not
    reconcile an already-initialized data volume.
-   The HR database and user initialization were removed from the
    initial production setup.
-   The IAM image installs Composer dependencies without development
    packages, copies application code into the image, generates an
    optimized autoloader, runs Laravel package discovery, and prepares
    writable Laravel directories for `www-data`.
-   The PHP base image includes the required PHP extensions and loads
    the production OPcache override.
-   The production environment template contains the variables
    referenced by the reviewed Compose and database initialization
    configuration. It contains placeholders only and is not a usable
    production secrets file.
-   The frontend production build succeeds on Windows, and the
    production dependency audit reports zero vulnerabilities.

These are configuration-review findings. They do not replace validation
of the rendered Compose configuration, container builds, service
integration, or browser behavior on Ubuntu.

### 14.2 Release and image implementation decisions still required

The current Compose and Dockerfile configuration must be reconciled with
the release metadata design:

-   `concord/iam` has a configurable image tag through `IAM_IMAGE_TAG`.
-   The shared PHP base image is currently named `concord/php:8.3`.
-   The IAM Dockerfile currently uses `FROM concord/php:8.3`.
-   Therefore, commit-specific tagging is currently represented for the
    IAM image only. The PHP base image needs an explicit versioning
    policy and must be recorded by exact image ID or digest in release
    metadata.
-   The deployment implementation must build the PHP base image before
    building the IAM image.
-   The deployment implementation must build frontend assets into the
    candidate release, not into the active release or a shared mutable
    directory.
-   The frontend build should use a pinned Node.js environment. Do not
    assume Node.js is installed on the Ubuntu host unless that is
    separately verified and approved.

### 14.3 Compose activation and rollback requirements

The production Compose configuration uses release-relative frontend
assets and a fixed Compose project name.

The deployment and rollback scripts must therefore:

-   Use the Compose file from the exact candidate or rollback release.
-   Use `/opt/concord/shared/production.env` for every release.
-   Use the same Compose project name, `concord`, across releases so
    persistent named volumes remain stable.
-   Keep MySQL and Redis data volumes shared across application
    releases.
-   Recreate or update Nginx when switching releases so its frontend
    bind mount points to the selected release's `dist` directory.
-   Start the IAM service using the exact image recorded for the
    selected release.
-   Record the Compose file path, commit SHA, image identities, frontend
    build result, and deployment outcome.

A symlink change by itself is not sufficient to update existing Docker
containers or their bind mounts.

### 14.4 Database, Redis, and backup considerations

The two application databases, `concord_iam` and `concord`, must be
backed up as one coordinated recovery set because application identity
and platform data may be related.

The backup implementation must also account for the current Redis
configuration: Redis is used for both cache and queues. Cache data may
be rebuildable, but pending queue jobs may represent work that should
not be lost. Phase 5 must decide whether queue processing is
paused/drained during backup and deployment, whether Redis persistence
is configured, or whether queue loss is an explicitly accepted
operational risk.

The backup design must identify an off-host destination. A backup stored
only on the same Ubuntu server does not protect against server or disk
loss. The exact destination, schedule, retention, encryption, and access
policy have not yet been approved.

The recovery inventory must also decide how to protect the production
environment file, TLS private key, and any application-managed uploaded
files required to restore service. The internal CA private key remains
on the administrator's workstation and must not be copied into the
production repository or server.

### 14.5 Validation still outstanding

The following are not yet established by the completed local review:

-   Rendered production Compose configuration on Ubuntu using the actual
    production environment file.
-   Successful production PHP base and IAM image builds on Ubuntu.
-   Successful frontend asset build on Ubuntu using the selected pinned
    Node.js build environment.
-   Nginx configuration test inside the production image/container.
-   IAM connectivity to MySQL and Redis.
-   Nginx-to-IAM routing and authentication subrequest behavior.
-   HTTPS browser trust after the CA public certificate is distributed
    to authorized school computers.
-   Application health checks and authentication flow on the production
    LAN.
-   Backup and restore behavior.
-   Successful deployment and simulated failed-deployment rollback.

### 14.6 Post-deployment improvements, not initial deployment blockers

The following frontend items were observed during the successful Windows
production build. They are non-blocking for the initial deployment and
are intentionally deferred:

-   Vite reports that `__dirname` in `vite.config.ts` is incompatible
    with its planned future native config-loader default.
-   Vite reports a JavaScript chunk larger than 500 KB after
    minification.
-   The dashboard illustration, profile avatar, and Concord emblem are
    relatively large PNG assets. WebP candidates were generated for
    evaluation but were not visually approved or integrated.
-   Tailwind CSS build processing accounts for most of the measured
    local build callback time.

These items should be revisited after deployment, without delaying the
initial release unless later testing identifies a functional or
operational impact.

### 14.7 Current review boundary

The production configuration has been reviewed by inspection, but final
approval is still pending. No production changes have been committed or
pushed as part of this review. No Concord containers have been deployed
on Ubuntu.

The next work should resolve the image-versioning and frontend-build
decisions, then complete the remaining configuration review and
approval. Backup and recovery implementation must precede the first
production deployment.
