Rough release process for `ceylon.ast` 1.2.2:

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Start with the reproducible build script from the last release (of ceylon.ast or ceylon.formatter). Update version, modules, timestamp. Add an `exit` before the last loop (which downloads from a repository). Run in the persistent ceylon-1.2.2 LXC. (`pacaur` and `unzip` clash with existing stuff, but it doesn’t matter.)

Also compile-js and doc the modules in that LXC. (`-Djava.awt.headless=true` for doc because ceylon/ceylon#5934.) Make a Herd upload. Use the `ceylon copy` command from there to upload everything (with `--all`).

Update the build script to include the upload repo URL. Remove the `exit`. Run it in a new LXC:
```bash
let i=0 # preparation
let i++ && sudo lxc-create -n ceylon-1.2.2-$i -t archlinux && sudo sed -i 's/empty/none/' /var/lib/lxc/ceylon-1.2.2-$i/config && sudo lxc-start -n ceylon-1.2.2-$i -d && sudo lxc-attach -n ceylon-1.2.2-$i bash < build && sudo lxc-stop -n ceylon-1.2.2-$i
```
Verify that at the very end the SHAsums match.

Run the tests back in the persistent ceylon-1.2.2 LXC.
```bash
../ceylon-1.2.2/bin/ceylon compile-js,test-js --rep https://modules.ceylon-lang.org/uploads/29494/public/repo/ test.ceylon.ast.{core,create,samples}
../ceylon-1.2.2/bin/ceylon compile-js,test-js --rep https://modules.ceylon-lang.org/uploads/29494/public/repo/ test.ceylon.ast.{core,create}
```
(Note: even though `ceylon.ast.samples` is backend-independent, its test module is JVM only.)

Publish the upload. Change the repo URL in the build script back to Herd. Run the test again (huge command with `let i++` above).

Write and push the tag. Go to the GitHub release page and edit the message to be proper Markdown (mostly: undo line breaking).

Download everything that’s on Herd:
```bash
cd /tmp
mkdir ast
cd ast
for mod in core create redhat samples; do wget https://modules.ceylon-lang.org/repo/1/ceylon/ast/$mod/1.2.2/ceylon.ast.$mod-1.2.2{.car,.js,-model.js,.src}{,.sha1}; done
```
Verify that you have 28 files:
```bash
find -type f | wc -l
```
Add them all to the GitHub release, in groups of about 4-6 files. (If you upload them all at once, you get an error, and you’ll have to delete them all again one by one. Very annoying.)

Publish the GitHub release, tweet about it, update this page.