An idealized version of the `ceylon.ast` 1.2.0 release process can be summarized like this:

1. Create a new upload on Herd

2. Upload:

        ant publish-herd -Dherd.repo='…' -Dherd.user='lucaswerkmeister' -Dherd.pass='…'

3. Create a new Debian LXC, install the Ceylon release deb package in it

4. In that LXC (`sudo lxc-start -n ceylon-ast-test bash`, inside: might need to `reset` the terminal):

        ant clone https://github.com/ceylon/ceylon.ast
        cd ceylon.ast
        mkdir modules
        cd modules
        version=1.2.0 # …
        for mod in core redhat create samples; do
            wget \
                --quiet \
                --force-directories \
                --no-host-directories \
                --cut-dirs=3 \
                --user=lucaswerkmeister \
                --password='…' \
                https://modules.ceylon-lang.org/uploads/…/repo/ceylon/ast/$mod/$version/ceylon.ast.$mod-$version{.{car,js}{,.sha1},-model.js{,.sha1}}; done
        done
        cd ..
        ceylon compile,test test.ceylon.ast.{core,redhat,create,samples}
        ceylon compile-js,test-js test.ceylon.ast.{core,create}