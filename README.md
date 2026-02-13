# Install MongoDB

MongoDB 8.2 is the latest minor release. Starting with MongoDB 8.2, minor releases are available for on-premises deployments (MongoDB Community and Enterprise) for specific use cases. For more information, see [MongoDB Versioning](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/reference/versioning/#std-label-release-version-numbers).

To install the latest MongoDB version supported for on-premises use, see the [installation instructions](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/installation/#std-label-tutorial-installation).

MongoDB is available in two server editions: *Community* and *Enterprise*.

This section of the manual contains information on installing MongoDB.

- For instructions on upgrading your current deployment to MongoDB 8.2, see [8.2 Upgrade Procedures](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/release-notes/8.2/#std-label-8.2-upgrade).

- For instructions on upgrading to the latest patch release for your current version, see [Upgrade to the Latest Self-Managed Patch Release of MongoDB](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/upgrade-revision/#std-label-upgrade-to-latest-revision).

## MongoDB Installation Tutorials

If you installed MongoDB using a package manager such as APT, DNF, or Zypper, use your operating system's package management tool to upgrade within [Patch Releases](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/reference/versioning/#std-label-versions-patch-release). For [Major](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/reference/versioning/#std-label-major-releases) and [Minor](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/reference/versioning/#std-label-minor-releases) follow the installation instructions for your OS.

MongoDB installation tutorials are available for the following platforms, for both the Community Edition and the Enterprise Edition:

### Community Edition

To install MongoDB Community Edition, see [Install MongoDB Community Edition](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/administration/install-community/#std-label-install-mdb-community-edition). You can select the platform on which you want to install MongoDB Community Edition and follow the instructions for your operating system.

### Enterprise Edition

To install MongoDB Enterprise Edition, select the tutorial for the platform on which you want to install MongoDB Enterprise Edition and follow the instructions for your operating system.

<table>
<tr>
<th id="Platform">
Platform

</th>
<th id="Tutorial">
Tutorial

</th>
</tr>
<tr>
<td headers="Platform">
Linux

</td>
<td headers="Tutorial">
[Install MongoDB Enterprise Edition on Red Hat or CentOS](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-on-red-hat/)[Install MongoDB Enterprise Edition on Ubuntu](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-on-ubuntu/)[Install MongoDB Enterprise Edition on Debian](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-on-debian/)[Install MongoDB Enterprise Edition on SUSE](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-on-suse/)[Install MongoDB Enterprise Edition on Amazon Linux](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-on-amazon/)

</td>
</tr>
<tr>
<td headers="Platform">
macOS

</td>
<td headers="Tutorial">
[Install MongoDB Enterprise on macOS](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-on-os-x/)

</td>
</tr>
<tr>
<td headers="Platform">
Windows

</td>
<td headers="Tutorial">
[Install MongoDB Enterprise Edition on Windows](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-on-windows/)

</td>
</tr>
<tr>
<td headers="Platform">
Docker

</td>
<td headers="Tutorial">
[Install MongoDB Enterprise with Docker](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/install-mongodb-enterprise-with-docker/#std-label-docker-mongodb-enterprise-install)

</td>
</tr>
</table>✓

## Upgrade Community Edition to Enterprise Edition Tutorials

Do not use these instructions to upgrade to another release version. To upgrade release versions, refer to the appropriate release upgrade instructions, such as [Upgrade to MongoDB 8.2](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/release-notes/8.2/#std-label-8.2-upgrade).

- [Upgrade to MongoDB Enterprise (Standalone)](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/upgrade-to-enterprise-standalone/)

- [Upgrade to MongoDB Enterprise (Replica Set)](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/upgrade-to-enterprise-replica-set/)

- [Upgrade to MongoDB Enterprise (Sharded Cluster)](https://mongodbcom-cdn.staging.corp.mongodb.com/docs/tutorial/upgrade-to-enterprise-sharded-cluster/)

## Supported Platforms

MongoDB does not support 32-bit x86 platforms.

v6.0 reached end of life on July 31, 2025 and is no longer supported by MongoDB.

<table>
<tr>
<th id="Platform">
Platform

</th>
<th id="Architecture">
Architecture

</th>
<th id="Edition">
Edition

</th>
<th id="8.0">
8.0

</th>
<th id="7.0">
7.0

</th>
</tr>
<tr>
<td headers="Platform">
Amazon Linux 2023

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Amazon Linux 2023

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Amazon Linux V2

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Amazon Linux V2

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Debian 12

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Debian 12

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Debian 11

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Debian 11

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma/Oracle Linux 9.0+

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma/Oracle Linux 9.0+

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma/Oracle Linux 8.0+

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma/Oracle Linux 8.0+

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Oracle Linux 7.0+

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Oracle Linux 7.0+

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
SLES 15

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
SLES 15

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
SLES 12

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
SLES 12

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 24.04

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 24.04

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 22.04

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 22.04

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 20.04

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 20.04

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Windows 11

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Windows 11

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Windows Server 2022

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Windows Server 2022

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Windows Server 2019

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Windows Server 2019

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 14

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
macOS 14

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
macOS 13

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 13

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 12

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 12

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 11

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 11

</td>
<td headers="Architecture">
x86_64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 14

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
macOS 14

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
macOS 13

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 13

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 12

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 12

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 11

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
macOS 11

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Amazon Linux 2023

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Amazon Linux 2023

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Amazon Linux 2

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Amazon Linux 2

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 9

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 9

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 8

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 8

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 24.04

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 24.04

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 22.04

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 22.04

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 20.04

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
Ubuntu 20.04

</td>
<td headers="Architecture">
arm64

</td>
<td headers="Edition">
Community

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 9

</td>
<td headers="Architecture">
ppc64le

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
8.0.7+

</td>
<td headers="7.0">

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 8

</td>
<td headers="Architecture">
ppc64le

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 9

</td>
<td headers="Architecture">
s390x

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
8.0.7+

</td>
<td headers="7.0">
7.0.20+

</td>
</tr>
<tr>
<td headers="Platform">
RHEL/Rocky/Alma 8

</td>
<td headers="Architecture">
s390x

</td>
<td headers="Edition">
Enterprise

</td>
<td headers="8.0">
✓

</td>
<td headers="7.0">
✓

</td>
</tr>
</table>On Oracle Linux, MongoDB only supports the Red Hat Compatible Kernel.

MongoDB only supports Oracle Linux running the  Red Hat Compatible Kernel (RHCK). MongoDB does **not** support the Unbreakable Enterprise Kernel (UEK).

MongoDB on-premises products released for RHEL version 8.0+ are compatible with and supported on Rocky Linux version 8.0+ and AlmaLinux version 8.0+, contingent upon those distributions meeting their obligation to deliver full RHEL compatibility.

MongoDB versions 5.0 and greater are tested against SLES 12 service pack 5. Earlier versions of MongoDB are tested against SLES 12 with no service pack.

MongoDB versions 7.0 and later are tested against SLES 15 service pack 4. Earlier versions of MongoDB are tested against SLES 15 with no service pack.

MongoDB version 7.0 is built and tested against RHEL 7.9. Earlier versions of MongoDB are tested against RHEL 7 and assume forward compatibility.

