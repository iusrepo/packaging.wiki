# Creating an IUS package

This is an example walkthrough of creating an IUS package.

## Initial setup

Clone the Fedora package source to a directory named with the intended IUS package name.

```sh
git clone https://src.fedoraproject.org/rpms/foo.git foo3
cd foo3
```

Delete the Fedora remote.

```sh
git remote remove origin
```

## Rearrange files

Remove unnecessary files.

```sh
git rm .gitignore sources
```

Create the traditional rpmbuild directories.

```sh
mkdir SPECS SOURCES
```

Move the `SourceX` and `PatchX` files listed in the spec file to the `SOURCES` directory.

```sh
git mv *.service *.patch SOURCES/
```

Rename the spec file and move it to the `SPECS` directory.

```sh
git mv foo.spec SPECS/foo3.spec
```

Commit these changes.

```sh
git commit -m 'Initial import from Fedora'
```

## Convert to replacement package

Change the package name.

```diff
-Name:           foo
+Name:           foo3
```

Add `.ius` string to release.

```diff
-Release:           1%{?dist}
+Release:           1.ius%{?dist}
```

Provide and conflict with the stock package name.

```diff
+Provides:       foo = %{version}-%{release}
+Provides:       foo%{?_isa} = %{version}-%{release}
+Conflicts:      foo < %{version}-%{release}
```

Check for any instances of `Obsoletes`.  A Fedora package might obsolete a previous Fedora package name that is still used in RHEL.  **An IUS package should never obsolete a stock RHEL package**.

```diff
-Obsoletes:      foo-common
```

Modify the `%setup` arguments to account for the tarball top level directory not matching `%{name}-%{version}` (the default).

_Note: Check for other instances of the `%{name}` macro, and changes those back to the original name as well._

```diff
-%setup -q
+%setup -q -n foo-%{version}
```

Commit these changes.

```sh
git add SPECS/foo3.spec
git commit -m 'Port from Fedora to IUS'
```

# Build

At this point you should try to build the package.  RPM building basics are outside the scope of this tutorial.  Read the [RPM Packaging Guide](https://rpm-packaging-guide.github.io) instead.  Attempting to build the package for RHEL (such as in an epel-7 mock root) might work right away, or it might take additional work to sort out build requirements or macro differences between Fedora and RHEL.  During this process it may be useful to compare your working spec file with the equivalent spec file from RHEL, which can be found on https://git.centos.org.  

# Push

Once the packaging details are all set, this local repo can be pushed to GitHub by adding a new remote.  Instructions for this are listed on GitHub when you create a new empty repository.