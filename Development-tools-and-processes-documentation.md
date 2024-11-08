**To do**: decide where is the right place for this kid of documentation and move it. At the time of writing this it's not clear yet.

# Development set-up

The instructions for setting up a development environment are described in the app's [README](https://github.com/Show-your-Heart/ShowYourHeart/blob/main/README.md#local-environment-setup-for-development).



# Development manual

This project is based on the [Codi Cooperatiu's Django's boilerplate](https://github.com/codicoop/boilerplate_django), which includes some libraries, classes, commands, etc. to speed up the project set-up and development.

At the beginning of the development, this [demo app](https://github.com/codicoop/boilerplate_django/tree/develop/src/apps/demo) can be helpful to find examples to follow. Once the Show Your Heart app development advances, look for examples in the app itself.

## Working with models

Most of the models have to extend `project.models.BaseModel`.

The fields are declared as usual, but when rendering them in forms it's using [this library](https://github.com/codicoop/codi-cooperatiu-internal-tools) that replaces the renderization with a custom one in which we use Tailwind and the FlowBite components library to make them beautiful and extend functionality. More information about these technologies in the app's README.

The way codi-cooperatiu-internal-tools replaces the form's renderization is by monkey patching, please check its documentation and code.

**To do**: document the process of extending codi-cooperatiu-internal-tools field declarations to modify their CSS classes or behavior.


## Registering models in the admin panel

For those models using that `BaseModel`, extend `project.admin.ModelAdmin`. Check `project.admin.ModelAdminMixin` to see the features that come with it.




