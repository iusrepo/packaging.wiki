This is an example walkthrough of creating an IUS package.

### Initial setup

Clone the Fedora package source to a directory named with the intended IUS package name.

```sh
git clone https://src.fedoraproject.org/rpms/foo.git foo3
cd foo3
```

Delete the Fedora remote.

```sh
git remote remove origin
```

### Rearrange files

Remove unnecessary files.

```sh
git rm .gitignore sources
```

Rename the spec file.

```sh
git mv foo.spec foo3.spec
```

### Convert to replacement package

Change the package name.

```diff
-Name:           foo
+Name:           foo3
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

```diff
 %prep
-%setup -q
+%setup -q -n foo-%{version}
```

Check for other instances of the `%{name}` macro, and changes those back to the original name as well.

```diff
 %files
-%{_bindir}/%{name}
+%{_bindir}/foo
```

Commit these changes.

```sh
git add foo3.spec
git commit -m 'Port from Fedora to IUS'
```

### Build

At this point you should try to build the package.  RPM building basics are outside the scope of this tutorial.  Read the [RPM Packaging Guide](https://rpm-packaging-guide.github.io) instead.  Attempting to build the package for RHEL (such as in an epel-7 mock root) might work right away, or it might take additional work to sort out build requirements or macro differences between Fedora and RHEL.  During this process it may be useful to compare your working spec file with the equivalent spec file from RHEL, which can be found on https://git.centos.org.  

### Push

Once the packaging details are all set, this local repo can be pushed to GitHub by adding a new remote.  Instructions for this are listed on GitHub when you create a new empty repository.