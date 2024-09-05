## Running the app

### Installing dependencies

The app currently depends on Ruby version 2.6.x. The actual version is specified
in the `.ruby-version` file, which can be used with
[rbenv](https://github.com/rbenv/rbenv) to install the appropriate version
locally. The `.ruby-version` file will also determine the version of Ruby that
will be installed in the Docker image as part of the automated build and deploy
process.

To install on the dev machine:

```sh
git clone git@github.com:epimorphics/ukhpi.git
cd ukhpi
bundle install
yarn install
```

### Running it locally

Assuming the `Data API` is running on `http://localhost:8888` (the default), to
start the app locally:

```sh
API_SERVICE_URL=http://localhost:8888 RAILS_ENV=<environment> make server
```

And then visit <http://localhost:3002>

or, to start within a sub-directory, use the following command:

```sh
API_SERVICE_URL=http://localhost:8888 RAILS_ENV=<environment> RAILS_RELATIVE_URL_ROOT=/app/ukhpi make server
```

And then visit <http://localhost:3002/app/ukhpi>.

N.B. The default for `RAILS_ENV` is `production` if omitted.

### As a Docker image

It can be useful to check the compiled Docker image, that will be run by the
production installation, locally yourself. Assuming you have the `Data API`
running in docker, then you can build and run the Docker image for the app
itself as follows:

```sh
make image run
```

or, if the image is already built, simply:

```sh
make run
```

You will be able to follow the progress of the invocation in the terminal:

```sh
make run
Starting ukhpi ...
Using docker network dnet
{"ts":"2022-03-21T11:12:27.340Z","level":"INFO","message":"API_SERVICE_URL=http://data-api:8080"}
{"ts":"2022-03-21T11:12:34.970Z","level":"INFO","message":"exec ./bin/rails server -e production -b 0.0.0.0"}
```

Assuming the Docker container starts up OK, you can again access the application
at <http://localhost:3002/app/ukhpi/>

N.B. In `production` mode, `SECRET_KEY_BASE` is also required. It is insufficient to
just set this as the value must be exported _**before**_ running the commands
above. i.e.

```sh
export SECRET_KEY_BASE=$(./bin/rails secret)
```

### Development and Production mode differences

Applications running in `development` mode default to not use a sub-directory to
aid stand-alone development.

Applications running in `production` mode default to use a sub-directory, i.e
`/app/ukhpi`.

In each case, this is achieved by assigning the `config.relative_url_root`
property to the appropriate "root" set within the respective environment file:
`config/environments/(development|production).rb`.

If need be, `config.relative_url_root` may by overridden by means of the
`RAILS_RELATIVE_URL_ROOT` environment variable, althought this could also
require rebuilding the assets or docker image when running inside docker.

### Running the complete HMLR suite locally

Then entire HLMR suite of applications can be run locally as individual rails
servers in `development` mode as noted
[above](#running-the-app-locally); however, when deployed, the HMLR
applications will be docker images and run behind a reverse proxy to route to
the appropriate application based on the request path.

In order to simplifiy the proxy configuration we retain the original path where
possible.

For running a proxy to mimic production and join multple services together see
the information found in the
[simple-web-proxy](https://github.com/epimorphics/simple-web-proxy/edit/main/README.md)
repository.
