## Steps to follow when making a new release.

1. Update version in file, `package.json`
1. Update version in file, `src/data-types/data-types.ts`
1. README.md

Open a terminal and type the following commands.

```sh
cd <project-root>
npm -g un tscli
npm unlink
npm run build
```

When the build finishes, make sure to test it.

```sh
cli -V
cli -h
cd /tmp
cli new demo
cd demo
```

Test demo app (prod build):

```sh
npm start
```

Test demo app (dev build):

```sh
npm run dev
```

Test Unit test:

```sh
npm test
```

Test Web:

```sh
npm run web
```

1. A default browser should open and display a simple HTML test page.
1. Open an editor and change the content of file, `src/index.html`.
1. Save changes made to `index.html`.
1. You should see the browser update with your changes.

Once all the tests are passing, the new NPM module can be pushed up to the Github repository.

* Update the _Changelog_ in the file, `changelog.md`. Add all the details.
* Make update to the README in the file, `README.md`.
* Make sure to tag the commit with the version number.

```sh
git add -u
git commit -m "message"
git tag <version>
git push origin --tags
```

* Create a PR and make sure it's merged to _Master_ branch.
* Now we need to publish to the NPM registry.
* From inside the project root folder, type:

```sh
npm login
```

* Process to login.
* Once logged into NPM registry, publish the module with:

```sh
npm publish
```

You should see confirmation with the name of the module.

Finally we need to test the module from the NPM registry. Type the following commands:

```sh
npm unlink
upm -g un tscli
npm -g i tslic
cli -V
```

Perform all the test done before the publish.

If everything works, make an announcement of the new release!
