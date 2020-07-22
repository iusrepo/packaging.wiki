[Mock](https://github.com/rpm-software-management/mock) is a tool for building packages in a chroot environment.  It is the standard tool use for building RPM packages, both locally and in build infrastructures like [koji](https://pagure.io/koji) and [copr](https://pagure.io/copr/copr).  It still uses rpmbuild under the hood, but gives you the benefit of pristine build environments (nothing about the current state of your system affects the build) and the ability to build for different distributions than your machine.

### Recommended reading

* https://github.com/rpm-software-management/mock/wiki
* https://rpm-packaging-guide.github.io/#mock

### IUS mock configs

* `/etc/mock/ius-6-x86_64.cfg` or `~/.config/mock/ius-6-x86_64.cfg`

```
include('/etc/mock/epel-6-x86_64.cfg')

config_opts['root'] = 'ius-6-x86_64'
config_opts['dist'] = 'el6.ius'

config_opts['yum.conf'] += """
[ius]
name = IUS for Enterprise Linux 6 - $basearch
baseurl = https://repo.ius.io/6/$basearch/
enabled = 1
repo_gpgcheck = 0
gpgcheck = 1
gpgkey = https://repo.ius.io/RPM-GPG-KEY-IUS-6

[ius-testing]
name = IUS for Enterprise Linux 6 - Testing - $basearch
baseurl = https://repo.ius.io/testing/6/$basearch/
enabled = 0
repo_gpgcheck = 0
gpgcheck = 1
gpgkey = https://repo.ius.io/RPM-GPG-KEY-IUS-6
"""
```

* `/etc/mock/ius-7-x86_64.cfg` or `~/.config/mock/ius-7-x86_64.cfg`

```
include('/etc/mock/epel-7-x86_64.cfg')

config_opts['root'] = 'ius-7-x86_64'
config_opts['dist'] = 'el7.ius'

config_opts['yum.conf'] += """
[ius]
name = IUS for Enterprise Linux 7 - $basearch
baseurl = https://repo.ius.io/7/$basearch/
enabled = 1
repo_gpgcheck = 0
gpgcheck = 1
gpgkey = https://repo.ius.io/RPM-GPG-KEY-IUS-7

[ius-testing]
name = IUS for Enterprise Linux 7 - Testing - $basearch
baseurl = https://repo.ius.io/testing/7/$basearch/
enabled = 0
repo_gpgcheck = 0
gpgcheck = 1
gpgkey = https://repo.ius.io/RPM-GPG-KEY-IUS-7
"""
```