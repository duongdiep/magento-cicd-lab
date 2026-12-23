# Magento CI/CD Lab

A hands-on PHP engineering project by Duong Van Diep that demonstrates how a small Magento 2 module can be developed, reviewed, tested, deployed to a staging environment, and restored after a failed deployment.

This is a personal training project intended to demonstrate engineering practices, not a complete Magento installation or a production-ready commerce application.

## What this project demonstrates

- PHP development with Composer autoloading and PHPUnit unit tests.
- Automated syntax checks and PSR-12 code-quality checks across pull requests.
- An aggregate CI quality gate that fails if any required check fails.
- CI-triggered staging deployment of the exact commit that passed validation.
- Linux/SSH deployment, PHP runtime compatibility checks, and deployment health validation.
- Code backup and checksum-verified rollback after a controlled failure.

## Workflow

```mermaid
flowchart TD
    A[Feature branch and pull request] --> B[PHP lint]
    A --> C[PHP CodeSniffer]
    A --> D[PHPUnit]
    B --> E{CI Passed}
    C --> E
    D --> E
    E -->|Fail| F[Fix and review]
    E -->|Pass| G[Merge to main]
    G --> H[CI on main]
    H -->|Success| I[Verify tested commit and current main]
    I --> J[Staging preflight and baseline checks]
    J --> K[Back up and deploy module]
    K --> L[Post-deployment health checks]
    L -->|Pass| M[Deployment complete]
    L -->|Fail| N[Restore previous code and verify checksum]
```

Staging deployment runs only after a successful CI workflow triggered by a push to `main` in the same repository. Superseded commits are skipped.

## Repository structure

| Path | Purpose |
| --- | --- |
| [app/code/Training/Cicd/](app/code/Training/Cicd/) | Small Magento 2 training module |
| [DiscountCalculator.php](app/code/Training/Cicd/Model/DiscountCalculator.php) | Example PHP business logic with input validation |
| [tests/DiscountCalculatorTest.php](tests/DiscountCalculatorTest.php) | Unit tests for discount calculation and invalid discount input |
| [composer.json](composer.json) | Development dependencies and PSR-4 autoloading |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | PHP lint, PHPCS, PHPUnit and aggregate CI gate |
| [.github/workflows/deploy-staging.yml](.github/workflows/deploy-staging.yml) | CI-verified staging deployment and rollback |
| [guide.md](guide.md) | Local development, configuration and verification guide |

## Run the checks locally

Requirements: PHP 8.2 (matching CI), Composer 2 and Git. The unit tests do not require a full Magento installation.

```bash
git clone https://github.com/duongdiep/magento-cicd-lab.git
cd magento-cicd-lab
composer install

find app/code tests -type f -name '*.php' -exec php -l {} \;
vendor/bin/phpcs --standard=PSR12 app/code/Training/Cicd/Model
vendor/bin/phpunit --bootstrap vendor/autoload.php --testdox tests
```

## Engineering decisions

### PHP runtime compatibility

The staging workflow initially used the server's default PHP CLI. To avoid compatibility problems with the installed Magento version, the updated workflow selects an explicit PHP executable and checks Composer platform requirements and Magento CLI bootstrap before deploying.

See [the compatibility and preflight change](https://github.com/duongdiep/magento-cicd-lab/pull/11).

### Deploy only tested code

The workflow validates the upstream CI commit SHA, checks out that exact revision, verifies it against the current main branch, and rejects CI events from unrelated repositories or non-push events. Deployment jobs are serialized to reduce conflicting updates.

See [the CI verification change](https://github.com/duongdiep/magento-cicd-lab/pull/12).

### Verify health and rollback

The workflow captures a pre-deployment baseline using Magento CLI, maintenance status, database schema status, and an HTTPS storefront probe. It repeats health checks after deployment and restores the previous module code if a deployment error occurs. A deterministic SHA-256 checksum verifies restored files; an optional staging-only failure flag exercises the rollback path.

See [health checks](https://github.com/duongdiep/magento-cicd-lab/pull/13) and [rollback verification](https://github.com/duongdiep/magento-cicd-lab/pull/14).

## AI-assisted engineering

This personal lab was developed with AI assistance during code review and workflow refinement. It illustrates the importance of validating suggested changes against the actual runtime, reviewing the deployment assumptions, and using automated checks rather than relying on generated code alone.

## Scope and limitations

- The repository contains a training module, not the Magento platform or client code.
- The current tests cover a small example of business logic; they are not a full integration or end-to-end suite.
- Deployment requires a separately configured Magento staging environment and environment-specific path validation.
- Code rollback restores the module files only. It does **not** reverse database changes made by Magento setup scripts.
- Run controlled failure tests only on a disposable or backed-up staging environment.

For step-by-step instructions, see [the development and staging guide](guide.md).
