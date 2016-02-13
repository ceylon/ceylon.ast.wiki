The `ceylon.ast` 1.2.1 release process went something like this:

Choose a timestamp: `date +%s`, round it a bit, check with `date -d @<rounded timestamp>` that it’s still plausible.

Start out with the reproducible build script, as given in the [release notes](https://github.com/ceylon/ceylon.ast/releases/1.2.1). Comment out parts that don’t apply yet (`git checkout`, `curl modules.ceylon-lang.org`). Run that in a fresh LXC.

Copy the resulting `.car`s out of the LXC, and upload them to Herd. Also upload `.src` archives. Also upload JS artifacts; due to [ceylon/ceylon-herd#254](https://github.com/ceylon/ceylon-herd/issues/254), this needs to be done with `ceylon copy`.

Run the build script in a new LXC. This time, we can compare with Herd SHA1sums, the path just needs to be adjusted (to the public upload repo).

In yet another LXC, run the tests with a modified version of the reproducible build script that replaces “build ceylon.ast” and subsequent sections with this:
```bash
# run tests
git clone https://github.com/ceylon/ceylon.ast
cd ceylon.ast
git checkout 1.2.1
ceylon compile,test --rep 'https://modules.ceylon-lang.org/repo/1' test.ceylon.ast.{core,redhat,create,samples}
ceylon compile-js,test-js --rep 'https://modules.ceylon-lang.org/repo/1' test.ceylon.ast.{core,create}
cd ..
```
but change the repo to the public upload repo, and comment out the `git checkout`.

If all of that worked, publish the Herd upload.

Run both the reproducible build script and the test script again (now with the proper Herd URLs; only remaining change: still no `git checkout`). Yup, that’s even more LXCs. They’re cheap.

Write and push the tag.