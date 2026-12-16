# Release Notes

Below you will find the release notes for the SCM-Manager Dogu. 

Technical details on a release can be found in the corresponding [Changelog](https://scm-manager.org/download/archive).

## Release 3.12.4-1
### Security
- Closed vulnerabilities regarding Git and Mercurial repository imports
- Closed vulnerabilities accessing Mercurial repositories
- Closed vulnerability for the CLI

## Release 3.12.4-1
### Security
- Closed vulnerability regarding Mercurial repository imports

## Release 3.12.2-3
### Security
- Fix vulnerability [CVE-2026-114938](https://nvd.nist.gov/vuln/detail/CVE-2026-114938) (Java4Shell)

## Release 3.12.2-2
### Added
- The support for personal access tokens (PATs) was enabled.

## Release 3.12.2-1

* The Dogu now offers the SCM-Manager version 3.12.2.

## Release 3.12.1-2

* The Dogu now installs the SCM-Manager MCP Plugin, if the lopai dogu is also installed

## Release 3.12.1-1

* The Dogu now offers the SCM-Manager version 3.12.1.

## Release 3.12.0-1

* The Dogu now offers the SCM-Manager version 3.12.0.

## Release 3.11.10-1

* The Dogu now offers the SCM-Manager version 3.11.10.

## Release 3.11.9-1

* The Dogu now offers the SCM-Manager version 3.11.9.
* Fixes a critical CVE

## Release 3.11.7-1

* The Dogu now offers the SCM-Manager version 3.11.7.

## Release 3.11.5-3

* Fixes an error that occurs during the initial proxy configuration.

## Release 3.11.5-2

* Use the proxy excludes from global config.

## Release 3.11.5-1

* The Dogu now offers the SCM-Manager version 3.11.5.

## Release 3.11.4-3

* We have only made technical changes. You can find more details in the changelogs.

## Release 3.11.4-2

* Update base image to fix CVE-2025-61732 and CVE-2025-68121.

## Release 3.11.4-1

* The Dogu now offers the SCM-Manager version 3.11.4.

## Release 3.11.3-1

* The Dogu now offers the SCM-Manager version 3.11.3.

## Release 3.11.2-2

* The Dogu is now based on Alpine 3.23.3 to fix CVE-2025-15467.

## Release 3.11.2-1

* The Dogu now offers the SCM-Manager version 3.11.2.

## Release 3.11.1-2

* Fixed missing configuration of admin group if 'plugin_center_authentication_url' has been configured.
* Fixed configuration of gotenberg plugin if dogu is installed.
* Fixed applying configured log-level for script plugin.
* Removed configuration for 'plugin_center_authentication_url'.

## Release 3.11.1-1

* The Dogu now offers the SCM-Manager version 3.11.1.

## Release 3.11.0-1

* The Dogu now offers the SCM-Manager version 3.11.0.

## Release 3.10.2-1

* The Dogu now offers the SCM-Manager version 3.10.2.

## Release 3.10.1-1

* The Dogu now offers the SCM-Manager version 3.10.1.

## Release 3.10.0-1

* The Dogu now offers the SCM-Manager version 3.10.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2025-08-20-scm-manager-3-10-0/).

## Release 3.9.0-1

* The Dogu now offers the SCM-Manager version 3.9.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2025-08-05-scm-manager-3-9-0/).

## Release 3.8.0-2

* Usage of memory and CPU was optimized for the Kubernetes Mutlinode environment.

## Release 3.8.0-1

* The Dogu now offers the SCM-Manager version 3.8.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2025-04-17-scm-manager-3-8-0/).

## Release 3.7.8-1

* The Dogu now offers the SCM-Manager version 3.7.8.

## Release 3.7.7-2

* The Dogu is now based on Alpine 3.23.3 to fix CVE-2025-15467.

## Release 3.7.7-1

* The Dogu now offers the SCM-Manager version 3.7.7.

## Release 3.7.6-1

* The Dogu now offers the SCM-Manager version 3.7.6.

## Release 3.7.4-3

* We have only made technical changes. You can find more details in the changelogs.

## Release 3.7.4-2
* Healthcheck has been adjusted so that the Dogu is only available when the SCM Manager is fully loaded.
* This fixes a bug in the creation of service accounts for the baseline dogu.

## Release 3.7.4-1

* The Dogu now offers the SCM-Manager version 3.7.4.

## Release 3.7.3-1

* The Dogu now offers the SCM-Manager version 3.7.3.

## Release 3.7.1-2

* We have only made technical changes. You can find more details in the changelogs.

## Release 3.7.1-1

* The Dogu now offers the SCM-Manager version 3.7.1.

## Release 3.7.0-1

* The Dogu now offers the SCM-Manager version 3.7.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2025-01-24-scm-manager-3-7-0/).

## Release 3.6.1-1

* The Dogu now offers the SCM-Manager version 3.6.1.

## Release 3.6.0-1

* The Dogu now offers the SCM-Manager version 3.6.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2024-12-06-scm-manager-3-6-0/).
 
## Release 3.5.0-2

* The Dogu reads configurations from the correct registry areas.

## Release 3.5.0-1

* The Dogu now offers the SCM-Manager version 3.5.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2024-10-10-scm-manager-3-5-0/).
 
## Release 3.4.0-2

- Relicense own code to AGPL-3.0-only

## Release 3.4.0-1

* The Dogu now offers the SCM-Manager version 3.4.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2024-08-21-scm-manager-3-4-0/).

## Release 3.3.0-3

* Upgrade base image to version 17.0.12-1

## Release 3.3.0-2

* This version fixes a bug in Dogu. You can find the release notes [here](https://github.com/cloudogu/scm/releases/tag/3.3.0-2).

## Release 3.3.0-1

* The Dogu now offers the SCM-Manager version 3.3.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2024-07-08-scm-manager-3-3-0/).

## Release 3.2.2-1

* The Dogu now offers the SCM-Manager version 3.2.2. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/download/3.2.2/#changelog).

## Release 3.2.1-1

* The Dogu now offers the SCM-Manager version 3.2.1. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/download/3.2.1/#changelog).

## Release 3.2.0.1

* The Dogu now offers the SCM-Manager version 3.2.0. The release notes of the SCM-Manager can be found [here](https://scm-manager.org/blog/posts/2024-05-23-scm-manager-3-2-0/).
