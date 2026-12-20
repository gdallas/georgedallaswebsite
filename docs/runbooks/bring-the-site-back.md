# Bring the site back

The site was taken offline in December 2026 to stop its monthly cost. The databases, the CMS and the public pages were removed from AWS, in both dev and prod. This guide puts them back.

These were kept:

- this code, and the domain with its DNS zone
- a snapshot of each database, both test-restored on 20 December 2026
- the buckets with the images and the published pages
- the TLS certificates
- the GitHub environments, secrets and variables

Allow about two hours, most of it waiting for AWS. Work through the stages in order, and don't start the next one until the check at the end passes. Nothing is public until stage 4.

## Before you start

1. **Tools:** an AWS admin login, Node 22, pnpm, the GitHub CLI, and Docker Desktop running. The CMS is built as a container image.
2. **A new GitHub token.** Make a fine-grained token for this repository only, with Actions read and write. The old ones were deleted with the site. The publishing worker uses it to rebuild the site after you publish.
3. **Certificates.** They don't renew while nothing uses them, so they expire between 29 May and 22 June 2027. Check them:

   ```sh
   aws acm list-certificates --region us-east-1 --output table --query "CertificateSummaryList[?contains(DomainName,'georgedallas.com')].[DomainName,Status,NotAfter]"
   ```

   If they have expired, run this from `infra/` before stage 2. New ones validate themselves through the DNS zone.

   ```sh
   npx cdk destroy dev-cms-cert dev-site-cert prod-cms-cert prod-site-cert --exclusively
   npx cdk deploy dev-cms-cert dev-site-cert prod-cms-cert prod-site-cert --exclusively
   ```

## Stage 1: check the data in a scratch copy

This restores the prod snapshot to a throwaway database and counts its posts. It costs a few cents.

```sh
aws rds restore-db-cluster-from-snapshot --region ca-central-1 --db-cluster-identifier scratch-check --snapshot-identifier georgedallaswebsite-prod-winddown-20261220 --engine aurora-postgresql --serverless-v2-scaling-configuration MinCapacity=0,MaxCapacity=1
aws rds create-db-instance --region ca-central-1 --db-instance-identifier scratch-check-1 --db-cluster-identifier scratch-check --engine aurora-postgresql --db-instance-class db.serverless
```

Wait for it, which takes about 15 minutes. Then give the copy its own password, so the real one isn't needed, and switch on its query access:

```sh
aws rds wait db-instance-available --region ca-central-1 --db-instance-identifier scratch-check-1
aws rds modify-db-cluster --region ca-central-1 --db-cluster-identifier scratch-check --manage-master-user-password --apply-immediately
aws rds enable-http-endpoint --region ca-central-1 --resource-arn arn:aws:rds:ca-central-1:833090513890:cluster:scratch-check
```

Give the password change two minutes, then count the posts and images:

```sh
aws rds-data execute-statement --region ca-central-1 --resource-arn arn:aws:rds:ca-central-1:833090513890:cluster:scratch-check --secret-arn "$(aws rds describe-db-clusters --region ca-central-1 --db-cluster-identifier scratch-check --query 'DBClusters[0].MasterUserSecret.SecretArn' --output text)" --database georgedallas --sql "select (select count(*) from posts) as posts, (select count(*) from media) as images" --format-records-as JSON --query formattedRecords --output text
```

**Check:** 13 posts and 92 images. Then delete the copy:

```sh
aws rds delete-db-instance --region ca-central-1 --db-instance-identifier scratch-check-1 --skip-final-snapshot
aws rds delete-db-cluster --region ca-central-1 --db-cluster-identifier scratch-check --skip-final-snapshot
```

## Stage 2: dev

1. **Make a branch and apply the restore change.**

   ```sh
   git switch -c chore/bring-site-back origin/develop
   git apply docs/runbooks/restore-from-snapshot.patch
   pnpm install
   cd infra
   ```

   The change does two things. It builds each database from its snapshot instead of creating an empty one, and it lets dev take over the buckets that were kept. **It has to stay in the code for good.** If a later deploy runs without it, AWS replaces the database with an empty one.

2. **Create the dev foundation:** network, secrets and database. This takes about 20 minutes.

   ```sh
   npx cdk deploy dev-foundation --exclusively --import-existing-resources
   ```

   `--import-existing-resources` takes over the buckets that were kept. Without it, AWS stops because they already exist.

3. **Save the GitHub token.** Put `{"placeholder":"<the new token>"}` in a file called `token.json`, then:

   ```sh
   aws secretsmanager put-secret-value --region ca-central-1 --secret-id /georgedallaswebsite/dev/github-token --secret-string file://token.json
   ```

   Keep the file for stage 3, then delete it. The secret has to be set before the CMS is deployed, because the worker reads it at that moment.

4. **Deploy the CMS and the site.**

   ```sh
   npx cdk deploy dev-cms dev-site --exclusively --import-existing-resources
   ```

5. **Turn dev deploys on and merge.** Open a PR from the branch into `develop`. Merging it deploys dev and rebuilds the pages.

   ```sh
   gh workflow enable deploy-dev.yml
   gh workflow enable rebuild-site.yml
   ```

**Check:** sign in at https://cms-dev.georgedallas.com/admin with your old login. You should see 13 posts and 95 images, and https://dev.georgedallas.com should show the site with its images. The first load can take a minute.

## Stage 3: prod, privately

The public address stays off in this stage. Run this from `infra/` on an up-to-date `develop`.

```sh
npx cdk deploy prod-foundation --exclusively --import-existing-resources
aws secretsmanager put-secret-value --region ca-central-1 --secret-id /georgedallaswebsite/prod/github-token --secret-string file://token.json
npx cdk deploy prod-cms --exclusively --import-existing-resources
```

**Check:** sign in at https://cms.georgedallas.com/admin with your old login. You should see 13 posts and 92 images, and the images should load. Then delete `token.json`.

## Stage 4: public

1. **Put the site back on its address.** The pages return as they were, but images stay broken until step 2, because their address changed.

   ```sh
   npx cdk deploy prod-site --exclusively --import-existing-resources
   ```

2. **Turn prod deploys on.** Merge `develop` into `main` and approve the production run in GitHub. It rebuilds every page from the CMS.

   ```sh
   gh workflow enable deploy-prod.yml
   ```

**Check:**

- https://georgedallas.com and https://www.georgedallas.com load with their images.
- Publishing a small edit rebuilds the site within a few minutes, which proves the new token works.
- The alert emails from AWS are confirmed, one for dev and one for prod.
- Optional: `content-checks.yml`, `github-sync.yml` and `prod-smoke.yml`. GitHub had switched these off before the site went offline, because the repository was quiet. Turn them on the same way.

## If something goes wrong

- **"Already exists":** the command was missing `--import-existing-resources`.
- **"Needs a DeletionPolicy of 'Retain'":** the bucket part of the patch is missing.
- **AWS no longer offers database version 16.13:** change it to the next 16 release in `infra/src/database-foundation.mjs`. It can't be older than 16.13, because a snapshot can't be restored into an older version.
- **The CMS can't sign in to its database:** check that all three settings from the patch are in `infra/cdk.json`. Without `preventRenderingDeprecatedCredentials`, the CMS gets the wrong password.
- **A stack is stuck:** delete it and deploy it again. The snapshots are not touched by this.
