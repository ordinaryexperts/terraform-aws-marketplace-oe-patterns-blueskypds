# Unreleased

2.3.1
-----
* Upgrading to OE Bluesky PDS Pattern 2.3.1: the instance reports success to CloudFormation only once the PDS health endpoint answers, so a PDS that does not start fails the create or update. See the pattern CHANGELOG: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-blueskypds/blob/main/CHANGELOG.md
* Update `template_url` to the Marketplace-hosted 2.3.1 template
* The template renames its AMI parameter to `AsgAmiIdv231`, which the module leaves at its default
* No module variable or output changes

2.3.0
-----
* Upgrading to OE Bluesky PDS Pattern 2.3.0 (Bluesky PDS `0.4.7001`, Debian 13 base image). See the pattern CHANGELOG: https://github.com/ordinaryexperts/aws-marketplace-oe-patterns-blueskypds/blob/main/CHANGELOG.md
* Update `template_url` to the Marketplace-hosted 2.3.0 template
* The default SSH user is now `admin` (was `ubuntu`)
* `request_crawl_from_bluesky` now sets `PDS_CRAWLERS`: `true` (default) announces the PDS to `https://bsky.network`; `false` leaves it empty, so the PDS is not announced to any relay (before, `false` only skipped a boot-time request). The boot script no longer makes any connection outside AWS
* Updating an existing stack replaces the instance; the PDS data volume carries over unchanged
* The template renames its AMI parameter to `AsgAmiIdv230`, which the module leaves at its default
* No other module variable or output changes

2.2.0
-----
* Bump `template_url` to the AWS Marketplace-hosted template for pattern release `2.2.0`

2.1.0
-----
* Bump `template_url` to the AWS Marketplace-hosted template for pattern release `2.1.0` (Bluesky PDS `0.4.5009`)

2.0.0
-----
* Bump `template_url` to the AWS Marketplace-hosted template for pattern release `2.0.0` (Bluesky PDS `0.4.219`, FOSSonCloud rebrand)

1.0.0
-----
* Initial Terraform module release
