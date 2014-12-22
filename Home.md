# Welcome to the bnsf wiki!

## Quick start
The quickest way to start developing using bnsf is to clone [bnsf-project-stub](https://github.com/apsavin/bnsf-project-stub).

```bash
$ npm i -g bem-cli
$ git clone https://github.com/apsavin/bnsf-project-stub.git your-project-name
$ cd your-project-name
$ npm i
$ bem make
```

Then, you'll need to start two daemons.

1.
  bem server for static resources:
  ```bash
  $ bem server
  ```

2.
  node server for application itself:
  ```bash
  $ npm start
  ```

If all was done right, open `localhost:3000` in your browser and you'll see the index page of bem-project-stub

Feel free to remove all blocks from `desktop.blocks` directory and write your own.