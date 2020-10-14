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

Create a `main` branch and remove the Fedora default `master` branch (this may be named `rawhide` in the future, see [this discussion](https://pagure.io/fesco/issue/2410)).

```sh
git checkout -b main
git branch -d master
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

Add a Cirrus configuration file as detailed [here](https://github.com/iusrepo/infrastructure/wiki/Build-Process#ci-build).

```sh
vim .cirrus.yml
git add .cirrus.yml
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

Check for other instances of the `%{name}` macro, and changes those back to the original name if necessary.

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

Once the packaging details are complete, create a new empty repository on GitHub, and add it as a remote for your local repository.

```
git remote add origin git@github.com:iusrepo/foo3.git
```

Push your `main` branch to the new remote with a tracking reference.

```
git push -u origin main
```

Set the repository description to match the summary from the spec file.

_About gear_ :arrow_right: _Description_

Set up a branch protection rule in the GitHub settings.

_Settings_ :arrow_right: _Branches_ :arrow_right: _Add rule_

Branch name pattern: `main`

- [x] Require pull request reviews before merging
    - [x] Dismiss stale pull request approvals when new commits are pushed

### Tag

If everything builds as expected in the CI, add a tag and push it to GitHub.  Note that this will not trigger another CI build with the configuration we added earlier.

```sh
tag=$(rpmspec --srpm --query --queryformat '%{version}-%{release}\n' --undefine dist foo3.spec 2> /dev/null)
git tag $tag
git push origin $tag
```