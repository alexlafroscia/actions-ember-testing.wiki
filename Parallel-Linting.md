# Parallel Linting

One of the nice features of working with GitHub Actions is the ability to break your workflow into multiple steps and easily define which of those are safe to run in parallel. A common pattern within an Ember application, for example, might be to run the linting of your JavaScript and Handlebars files in parallel, after your dependencies have been installed, and then proceed to running your tests only if both linting steps are complete.

![Example Workflow](https://github.com/alexlafroscia/actions-ember-testing/blob/master/docs/workflow-parallel-linting.png)

You can define a workflow like this with the following `.github/main.workflow` file. Note that the linting steps have nothing to do with the Action provided by this project at all; we're using the `nuxt/actions-yarn` Action to execute `npm` scripts directly.

```hcl
workflow "Build and Test" {
  on = "push"
  resolves = [
    "Lint Handlebars",
    "Lint JavaScript",
    "Run Tests",
  ]
}

action "Install Dependencies" {
  uses = "nuxt/actions-yarn@node-10"
  args = "install"
}

action "Lint Handlebars" {
  uses = "nuxt/actions-yarn@node-10"
  needs = ["Install Dependencies"]
  args = "lint:hbs"
}

action "Lint JavaScript" {
  uses = "nuxt/actions-yarn@node-10"
  needs = ["Install Dependencies"]
  args = "lint:js"
}

action "Run Tests" {
  uses = "alexlafroscia/actions-ember-testing@master"
  needs = ["Lint Handlebars", "Lint JavaScript"]
  args = "test"
}
```

The above workflow

1. Installs your dependencies using `yarn`
2. Runs linting in parallel
   1. Runs `yarn lint:js`
   1. Runs `yarn lint:hbs`
3. Runs `ember test` if linting passed

Each step is only completed if the previous tasks succeed. The results of each Action are reported and displayed independently, making is really easy to track the process of the workflow and determine at what point something went wrong.