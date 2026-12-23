# Development and CI/CD Guide

This guide explains how to work with the Magento CI/CD Lab, run its checks locally, and understand the staging deployment workflow. The project contains a small training module and isolated PHP unit tests, not a full Magento installation.

## 1. Local setup

Use Git, PHP 8.2 and Composer 2. PHP extensions required by Composer and PHPUnit must be available.

```bash
git clone https://github.com/duongdiep/magento-cicd-lab.git
cd magento-cicd-lab
php -v
composer --version
composer install
git status
```

If Git needs an identity, configure it for this repository:

```bash
git config user.name "Your Name"
git config user.email "YOUR_GITHUB_EMAIL"
```

Never put access tokens, SSH private keys, credentials or local environment files into commits. Use GitHub's supported authentication methods.

## 2. Development workflow

Start from the current main branch, then create a feature branch.

```bash
git switch main
git pull --ff-only origin main
git switch -c feature/example-change
```

Review your local changes before committing.

```bash
git status
git diff
```

### PHP syntax check

```bash
find app/code tests -type f -name '*.php' -exec php -l {} \;
```

Inspect the output for any syntax errors. The CI workflow additionally fails on file discovery errors, empty discovery results and any failed lint command.

### Code style check

```bash
vendor/bin/phpcs --standard=PSR12 app/code/Training/Cicd/Model
```

### Run the unit tests

```bash
vendor/bin/phpunit --bootstrap vendor/autoload.php --testdox tests
```

The existing tests verify that a 10% discount on 100 returns 90 and that a percentage above 100 throws an exception.

### Create a pull request

Stage only the files you intend to change, review the staged diff, and push the feature branch.

```bash
git add <changed-files>
git diff --cached
git commit -m "Describe the change"
git push -u origin feature/example-change
```

Replace `<changed-files>` with the actual paths before running the command. Open a pull request targeting `main`.

## 3. Continuous integration

[Magento CI](.github/workflows/ci.yml) runs for pushes and pull requests targeting `main`.

| Check | Scope |
| --- | --- |
| PHP Lint | All PHP files under app/code and tests |
| PHPCS | PSR-12 checks for the example Model directory; Checkstyle report and PR annotations via reviewdog |
| PHPUnit | Unit tests bootstrapped with Composer; JUnit report |
| CI Passed | Requires the three preceding jobs to succeed |

The aggregate `CI Passed` check can be used as a required check in branch protection. The workflow itself does not configure branch protection.

To learn how failures are reported, make a temporary test branch and intentionally introduce a syntax error, a code-style violation, or a failing PHPUnit assertion. Verify that the corresponding job and aggregate check fail. Fix the error before merging anything.

## 4. Staging deployment configuration

The [deployment workflow](.github/workflows/deploy-staging.yml) is designed for an existing Magento installation on a Linux staging server. It is environment-specific; do not run it against production.

In the GitHub `staging` environment, configure the required secrets and variables below. Keep all real values private.

### Secrets

| Name | Purpose |
| --- | --- |
| STAGING_SSH_KEY | Dedicated deployment SSH private key |
| STAGING_HOST_KEY | Verified SSH host key for known_hosts |
| STAGING_HOST | Staging SSH hostname |
| STAGING_USER | Restricted staging deployment user |
| STAGING_PORT | SSH port |
| STAGING_PATH | Absolute Magento application root |

### Variables

| Name | Purpose |
| --- | --- |
| STAGING_PHP_BIN | Absolute executable path to the compatible PHP CLI |
| STAGING_HEALTH_URL | HTTPS Magento storefront URL used for health probes |
| STAGING_TEST_FORCE_HEALTH_FAILURE | Optional staging-only flag; normally false or unset |

Before enabling deployment for another installation, review and adapt the existing environment-specific application-path allowlist in the workflow. Confirm access permissions, compatible Magento/PHP versions, Composer, curl, required server utilities, and database backups. Enable appropriate environment protections and restrict deployment credentials.

## 5. Deployment lifecycle

After successful CI for a push to `main`, the deployment workflow:

1. Ensures the CI event is from the same repository, a push, and a completed successful run.
2. Validates the full Git commit SHA, checks out that revision and skips it if main has advanced.
3. Configures SSH using the pinned host key and validates the PHP executable, installed Composer platform requirements and Magento CLI.
4. Packages only the Training modules and uploads the package to staging.
5. Captures baseline health: Magento CLI, maintenance mode, HTTPS storefront markup and database schema status.
6. Calculates the original module checksum when present, backs up the original code and replaces it with the uploaded version.
7. Runs Magento setup upgrade, static content deployment and cache clean.
8. Repeats the health checks and restores prior code if an error occurs.

The HTTP check expects HTTP 200 and recognizable Magento HTML; known cached responses are rejected and transient failures may be retried. Existing database schema mismatch is reported as degraded; regression from a clean baseline to a mismatch fails deployment.

## 6. Verify rollback in a controlled staging environment

Only perform this exercise on a disposable or properly backed-up staging installation. Magento setup may modify the database; file rollback is not a database rollback.

1. Confirm there is a healthy baseline and a recoverable database backup.
2. Review the deployment logs and verify the existing module is eligible for backup.
3. Set `STAGING_TEST_FORCE_HEALTH_FAILURE` to `true` in the staging environment.
4. Trigger the normal CI-then-deployment workflow using a reviewed change on main.
5. Inspect the deployment job logs for the controlled failure and rollback verification. If previous code existed, verify that the restored module checksum matches the original. If none existed, verify the module directory was removed.
6. Reset the flag to `false` or remove it immediately after the exercise.
7. Recheck the storefront and database schema state. Investigate any database changes independently.

Do not claim a successful rollback from the fact that a rollback command ran: inspect the verification result and the staging environment.

## 7. Troubleshooting

| Symptom | First check |
| --- | --- |
| PHP lint fails | Review the exact PHP file and syntax error in CI output |
| PHPCS fails | Inspect PSR-12 violations and PR annotations |
| PHPUnit fails | Reproduce using the local PHPUnit command |
| Deployment skipped | Check the upstream CI result, source event and whether main moved ahead |
| PHP compatibility fails | Verify STAGING_PHP_BIN, Composer platform requirements and Magento CLI |
| SSH authentication fails | Verify the staging environment secrets and pinned host key without printing them |
| Storefront probe fails | Check URL, maintenance mode, origin/cache behavior and Magento availability |
| Rollback mismatch | Stop further deployments and investigate the restored code and backups |

Return to the [project overview](README.md).
