Release process for `ceylon.ast` 1.3.1 (based on [`ceylon.formatter` (1.3.1)](https://github.com/ceylon/ceylon.formatter/wiki/Release-process/4de23c68b90337ff145f845b4d90fa02aca62969) and [`ceylon.ast` (1.3.0)](https://github.com/ceylon/ceylon.ast/wiki/Release-process/9869cd8731a07c973393bff4f09d9ce87866c53f).

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Start with the reproducible build script from `ceylon.formatter` 1.3.1, and copy over the “declaration section” (variables at the top) from `ceylon.ast` 1.3.0. Update version and timestamp. Add `nodejs` to the installed packages.

Take the `Debian-Jessie-ceylondeps-1.3.1` container from the `ceylon.formatter` release, make sure it’s up to date and install Node in it.

```sh
sudo machinectl read-only Debian-Jessie-ceylondeps-1.3.1 false
time sudo systemd-nspawn -M Debian-Jessie-ceylondeps-1.3.1 /bin/sh -c 'apt update && apt upgrade --yes && apt install --yes nodejs'
sudo machinectl read-only Debian-Jessie-ceylondeps-1.3.1 true
```

Clone the container into a persistent container for the release.

```sh
sudo machinectl clone Debian-Jessie-{ceylondeps,ast}-1.3.1
```

Edit the build script to add an exit just before the “compare checksums” step, and to add a `version-` qualifier to the `git checkout` line, since the real tag hasn’t been created yet. (Don’t forget to push the `version-` branch if you haven’t done it yet.) Run it in the container.

```sh
time sudo systemd-nspawn -M Debian-Jessie-ast-1.3.1 /bin/bash < build
```

Enter the container.

```sh
sudo systemd-nspawn -M Debian-Jessie-ast-1.3.1
```

Build the documentation.

```sh
cd /opt/ceylon.ast
ceylon doc ceylon.ast.{core,create,redhat,samples}
```

Create a Herd upload. Upload everything with `ceylon copy`.

```sh
ceylon copy --out https://modules.ceylon-lang.org/uploads/84246/repo/ --user lucaswerkmeister --pass 'XXX' --all ceylon.ast.{core,create,redhat,samples}/1.3.1
```

Remove the `package.json` files (but watch out for [ceylon/ceylon-herd#271](https://github.com/ceylon/ceylon-herd/issues/271)!).

Verify that the upload contains everything and has no warnings. (For `ceylon.ast`, there are no plugins to worry about.)

Edit the build script to change the repo URL to the upload’s public URL, and remove the exit. Run it in an ephemeral version of the container.

```sh
time sudo systemd-nspawn --ephemeral -M Debian-Jessie-ceylondeps-1.3.1 /bin/bash < build
```
Rejoice that it prints four pairs of two identical checksums at the end.

Enter the persistent container again.

```sh
sudo systemd-nspawn -M Debian-Jessie-ast-1.3.1
```

Run the tests, using the uploaded module.

```sh
cd /opt/ceylon.ast
rm -rf modules
ceylon compile --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ test.ceylon.ast.{core,create,redhat,samples}
ceylon test --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ --rep modules test.ceylon.ast.{core,create,redhat,samples}
ceylon compile-js --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ test.ceylon.ast.{core,create}
ceylon test-js --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ --rep modules test.ceylon.ast.{core,create}
ls modules # check that the only folder inside is test, i. e., the ceylon.ast modules really came from the Herd upload
```

At this point, the release stopped for a while because the tests uncovered ceylon/ceylon#6767. For a while, I didn’t know how to proceed, but John pointed out that as the bug had been present for a few releases, there was no point in delaying the release for it. So I decided to put a note in the CHANGES and proceed.

Repeating: Enter the persistent container again:

```sh
sudo systemd-nspawn -M Debian-Jessie-ast-1.3.1
```

Repeating: Run the tests, using the uploaded module.

```sh
cd /opt/ceylon.ast
rm -rf modules
ceylon compile --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ test.ceylon.ast.{core,create,redhat,samples}
ceylon test --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ --rep modules test.ceylon.ast.{core,create,redhat,samples}
# ceylon compile-js --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ test.ceylon.ast.{core,create}
ceylon compile-js ceylon.ast.{core,create,samples} test.ceylon.ast.{core,create}
rm -rf modules/ceylon
ceylon test-js --rep https://modules.ceylon-lang.org/uploads/84246/public/repo/ --rep modules test.ceylon.ast.{core,create}
ls modules # check that the only folder inside is test, i. e., the ceylon.ast modules really came from the Herd upload
```

Publish the upload.

Run the tests again, this time from Herd.

```sh
rm -rf ~/.ceylon/cache
ceylon test test.ceylon.ast.{core,create,redhat,samples}
ceylon test-js test.ceylon.ast.{core,create}
```

Edit the build script to change the repo URL back to Herd. Run it again:

```sh
time sudo systemd-nspawn --ephemeral -M Debian-Jessie-ceylondeps-1.3.1 /bin/bash < build
```

Rejoice that the checksums are still identical.

Remove the `version-` qualifier from the `git checkout` line in the build script. Write and create the tag.

```sh
git tag -s -F CHANGES 1.3.1
```

Verify one last time that the reproducible build works on a completely fresh Debian system. Since the tag hasn’t been pushed yet, we re-add the `version-` qualifier in `sed`.

```sh
git show --pretty=format:%m 1.3.1 | sed -n '/#!/,/exit 0/{s/^    //;s/checkout /checkout version-/;p}' | sudo systemd-nspawn --ephemeral -M Debian-Jessie-Base /bin/bash
```

Push the tag. Test the ultra-condensed “tweet” version of the reproducible build script:

```sh
mkdir deb
sudo debootstrap jessie deb
git show 1.3.1 | sed -n '/#!/,/exit 0/p' | sudo systemd-nspawn -D deb /bin/bash
```

---

Release process for `ceylon.ast` 1.3.0 (based on [`ceylon.formatter` (1.3.0)](https://github.com/ceylon/ceylon.formatter/wiki/Release-process/662681e6369c908ce422f4a65f2225d5bcf9ea03) and [`ceylon.ast` (1.2.2)](https://github.com/ceylon/ceylon.ast/wiki/Release-process/537c69e219514bf9cd85f28cab06a51ec07f9c2d).

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Start with the reproducible build script from `ceylon.formatter` 1.3.0, and copy over the “declaration section” (variables at the top) from `ceylon.ast` 1.2.2. Update version and timestamp. Add `nodejs` to the installed packages. The result may be found here: [gist](https://gist.github.com/lucaswerkmeister/1e7c38f1231e853c2ce7125a60673312)

Take the `Debian-Stretch-ceylondeps` container from the `ceylon.formatter` release and install Node in it.

```sh
time sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-ceylondeps /usr/bin/apt install nodejs
```

Clone the container into a persistent container for the release.

```sh
sudo machinectl clone Debian-Stretch-ceylondeps Debian-Stretch-ast-1.3.0
```

Edit the build script to add an exit just before the “compare checksums” step, and run it in the container.

```sh
time sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-ast-1.3.0 /bin/bash < build
```

Enter the container.

```sh
sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-ast-1.3.0
```

Build the documentation.

```sh
cd /opt/ceylon.ast
ceylon doc ceylon.ast.{core,create,redhat,samples}
```

Create a Herd upload. Upload everything with `ceylon copy`.

```sh
ceylon copy --out https://modules.ceylon-lang.org/uploads/XXX/repo/ --user lucaswerkmeister --pass 'XXX' --all ceylon.ast.{core,create,redhat,samples}/1.3.0
```

Verify that the upload contains everything and has no warnings. (For `ceylon.ast`, there are no plugins to worry about.)

Edit the build script to change the repo URL to the upload’s public URL, and remove the exit. Run it in an ephemeral version of the container.

```sh
time sudo systemd-nspawn --ephemeral -D /var/lib/machines/Debian-Stretch-ceylondeps /bin/bash < build
```
Rejoice that it prints four pairs of two identical checksums at the end.

Enter the persistent container again.

```sh
sudo systemd-nspawn -D /var/lib/machines/Debian-Stretch-ast-1.3.0
```sh

Run the tests, using the uploaded module.

```sh
cd /opt/ceylon.ast
rm -rf modules
ceylon compile --rep https://modules.ceylon-lang.org/uploads/XXX/public/repo/ test.ceylon.ast.{core,create,redhat,samples}
ceylon test --rep https://modules.ceylon-lang.org/uploads/XXX/public/repo/ --rep modules test.ceylon.ast.{core,create,redhat,samples}
ceylon compile-js --rep https://modules.ceylon-lang.org/uploads/XXX/public/repo/ test.ceylon.ast.{core,create}
ceylon test-js --rep https://modules.ceylon-lang.org/uploads/XXX/public/repo/ --rep modules test.ceylon.ast.{core,create}
ls modules # check that the only folder inside is test, i. e., the ceylon.ast modules really came from the Herd upload
```

Publish the upload.

Run the tests again, this time from Herd.

```sh
rm -rf ~/.ceylon/cache
ceylon test test.ceylon.ast.{core,create,redhat,samples}
ceylon test-js test.ceylon.ast.{core,create}
```

Edit the build script to change the repo URL back to Herd. Run it again:

```sh
time sudo systemd-nspawn --ephemeral -D /var/lib/machines/Debian-Stretch-ceylondeps /bin/bash < build
```

Rejoice that the checksums are still identical.

Write and create the tag.

```sh
git tag -s -F CHANGES 1.3.0
```

Verify one last time that the reproducible build works on a completely fresh Debian system.

```sh
time git show --pretty=format:%m 1.3.0 | sed -n '/#!/,/exit 0/{s/^    //;p}' | sudo systemd-nspawn --ephemeral -D /var/lib/machines/Debian-Stretch-Base /bin/bash
```

(Note: I first had to run `apt update` in the container (non-ephemeral), since the mirrors didn’t have the old package files my outdated package info pointed to.)

Push the tag. Go to the GitHub release page and edit the tag to turn the message into proper Markdown (mostly: undo line breaking).

Download the release files from Herd:

```sh
cd /tmp
mkdir ast
cd ast
for mod in core create redhat samples; do wget https://modules.ceylon-lang.org/repo/1/ceylon/ast/$mod/1.3.0/ceylon.ast.$mod-1.3.0{.car,.js,-model.js,.src}{,.sha1}; done
```

Verify that you have 28 files:

```sh
find -type f | wc -l
```

Add them all to the GitHub release, in groups of 2 files. (If you upload too many at once, you get an error, and you’ll have to delete them all again one by one. Very annoying.)

Publish the GitHub release. Tweet about it once @ceylonlang has tweeted about the general release.