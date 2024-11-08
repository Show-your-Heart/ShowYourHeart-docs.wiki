**To do**: decide where is the right place for this kid of documentation and move it. At the time of writing this it's not clear yet.

# Development set-up

The instructions for setting up a development environment are described in the app's [README](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/README.md#local-environment-setup-for-development).

# Necessary steps when pulling an updated version in your development environment

When you pull new changes, they'll often come with changes in the database structure, the environment settings, the Docker image and/or the python dependencies.

These are the steps to make sure you can run the app correctly again:

## Update the .env

It's not common that updating the .env is needed, and it will help everyone for whoever publishes a change affecting the .env to remind the rest of the team.
Nonetheless, check if there's any change in the `.env.example` file and update accordingly.

## Delete the Postgres container so the database will be recreated

Prior to deploying the app in production we'll keep resetting the migration files by deleting them and running `makemigrations`.
That will let us reach 1.0.0 with every app having only the `0001_initial` migration plus any manually written data migration.
This reset is often done at the end of a development iteration, but it can happen in the middle of it, i.e. when 2 developers change the databases and then need to merge their changes.

For that reason, just running `migrate` might not work.

In `/docker` folder, first remove the docker containers:

`docker compose down`

Then re-start them, which normally is...

`docker compose up`

...but you'd rather re-build the docker image first, as explained in the next point.

## Re-build the Docker image

If any change was made to the `Dockerfile` file or in the project's dependencies (which are in `pyproject.toml`), you need to either first build the image again with `docker build`, or directly from the docker compose command, with:

`docker compose up --build`

The build process will also run `npm install`. Please read the [Dockerfile](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/docker/Dockerfile) for more information.

## Run migrations and other start-up commands

Now you can connect to the container's shell and run

`python manage.py migrate`

Within the migrations that will run, some are data migrations, and one of them (`0002_data_superuser.py`) will create an initial superuser using the `SUPERUSER_EMAIL` and `SUPERUSER_PASSWORD` settings, as explained [here](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/README.md#commands).

After that you might want to populate your database with some sample data and users.

The command for it is:

`python manage.py loaddevdata`

Check the [Commands](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/README.md#commands) documentation to learn more about it.

# Development manual

This project is based on the [Codi Cooperatiu's Django's boilerplate](https://github.com/codicoop/boilerplate_django), which includes some libraries, classes, commands, etc. to speed up the project set-up and development.

At the beginning of the development, this [demo app](https://github.com/codicoop/boilerplate_django/tree/develop/src/apps/demo) can be helpful to find examples to follow. Once the Show Your Heart app development advances, look for examples in the app itself.

## Working with models

Most of the models have to extend `project.models.BaseModel`.

The fields are declared as usual, but when rendering them in forms it's using [this library](https://github.com/codicoop/codi-cooperatiu-internal-tools) that replaces the renderization with a custom one in which we use Tailwind and the FlowBite components library to make them beautiful and extend functionality. More information about these technologies in the app's README.

The way codi-cooperatiu-internal-tools replaces the form's renderization is by monkey patching, please check its documentation and code.

**To do**: document the process of extending codi-cooperatiu-internal-tools field declarations to modify their CSS classes or behavior.


## Registering models in the admin panel

For those models using `BaseModel`, extend `project.admin.ModelAdmin`. Check `project.admin.ModelAdminMixin` to see the features that come with it.

## User roles and permissions approach

Superuser accounts are reserved for developers. That way we can include sections in the admin panel that could be dangerous for users to change and protect data that we are setting programmatically. i.e. the user Groups.

We (developers) want to make sure that we can design the user roles by creating specific user groups (which triggered in the post migration signal in `apps.users.signals.py`).
Therefore, **any change in the permission Groups needs to be included in this script**. Check the file for more information about how to do it.

Meaning that **permission groups should never be edited in the admin panel in production**, and outside production it only make sense doing it temporarily for testing purposes.

For that reason it's not a good practice to use the superuser account when developing. Instead, you must use each of the different user roles to make sure that your changes will work fine for each or them. That's the main reason the `loaddevdata` command creates an Administrator user.

**Whenever a new user role is needed, you must edit the `loaddevdata` command to include it.**



