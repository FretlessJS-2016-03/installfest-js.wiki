# Notely Seed

To get started clone the [Notely-Seed](https://github.com/FretlessJS-2016-03/notely-seed) project, which contains little more than the Bower package manager, Angular, and a simple web server.

Clone this repository in the `/vagrant` directory of your VM, where it will automatically become available in your host OS.

```shell
% cd /vagrant
% git clone https://github.com/FretlessJS-2016-03/notely-seed
```

Change into the `notely-seed` directory, and start the included web server with `npm start`.

```shell
% cd notely-seed
% npm start
```

This will run `npm install` and `bower install`, and it will start the web server on port 8080. If all is well, the output should end with the following:

```shell
Starting up http-server, serving app on port: 8080
Hit CTRL-C to stop the server
```
