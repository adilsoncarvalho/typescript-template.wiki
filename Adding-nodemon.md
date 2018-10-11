![nodemon logo](https://user-images.githubusercontent.com/13700/35731649-652807e8-080e-11e8-88fd-1b2f6d553b2d.png)

[nodemon][0] is a monitor for any changes in your node.js application and automatically restart the server - perfect for development.

These steps were compiled form this [document][1].

## How to install it?

To make it work on this repo follow these instructions:

- Add the dependencies

```sh
yarn add --dev nodemon
```

- Create a configuration file named `nodemon.json` in the project's root with this content:

```json
{
  "ignore": [
    "**/*.test.ts",
    "**/*.spec.ts",
    ".git",
    "node_modules"
  ],
  "watch": [
    "src"
  ],
  "exec": "yarn start:babel",
  "ext": "ts"
}
```

- Modify you `packages.json` to add the following lines under the `scripts` section (it will replace your previously defined `start` command):

```json
{
  "scripts": {
    "start": "nodemon",
    "start:babel": "babel-node --extensions \".ts,.tsx\" src/index.ts",
  }
}
```

That's it.

## Documentation

* https://github.com/remy/nodemon
* https://medium.com/aherforth/how-to-get-auto-restart-and-breakpoint-support-with-typescript-and-node-5af589dd8687

[0]: https://github.com/remy/nodemon
[1]: https://medium.com/aherforth/how-to-get-auto-restart-and-breakpoint-support-with-typescript-and-node-5af589dd8687
