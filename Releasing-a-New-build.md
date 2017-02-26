# Cutting a new Build

Steps to follow when making a new release.

1. Update version in file, `package.json`
1. Update version in file, `src/main.ts`

Open a terminal and typing the following commands from inside the project root folder:

```sh
npm -g un tscli
npm unlink
npm run build
```

When the build finished make sure to test it.

```sh
cli -V
cli -h
cd /tmp
cli new demo
cd demo
```

Test demo app:

```sh
npm start
```

Test Unit test:

```sh
npm test
```

Test Web:

```sh
npm run web
```

1. A default browser should open display a simple web test page.
1. Open an editor and change the content of `src/index.html`.
1. Save changes made to `index.html`.
1. You should see the browser update with your changes.

Once all the tests are passing, the new NPM module can be pushed up.

From inside the project root folder, type:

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
upm -g uninstall tscli
npm -g install tslic
cli -V
```

Perform all the test done before the publish.

If everything works, make an announcement of the new release!
