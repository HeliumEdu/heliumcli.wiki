This documentation should give better insight into the `helium-cli`, how it works, and how it can be customized and used in your own projects. To get started, have a look at the [Installation and Configuration](Installation-and-Configuration) page, then move on to other pages to better understand the commands that come with this tool.

For further example usage, see Helium's [deploy](https://github.com/HeliumEdu/deploy) project, which utilizes this tool.

### Default Project Structure

By default, this tool assumes a directory structures as follows:

* root repo
  * .gitignore (should contain at least `/projects`)
  * bin (the `helium-cli` symlink should live in here
  * ansible (ansible files, `bin/helium-cli`, etc.)
  * projects (do not commit, as this tool will populate this directory)
    * proj1
    * proj2

When the command `bin/helium-cli update-projects` is first run, `projects` will be populated by cloning all repos of `HELIUMCLI_GIT_PROJECT` matching a project name in the `HELIUMCLI_PROJECTS` list. So, for example, `HELIUMCLI_GIT_PROJECT` defaults to `https://github.com/HeliumEdu` and `HELIUMCLI_PROJECTS` defaults to `["platform", "frontend"]`.

This default project structure can be override by modifying the path-related environment variables, as defined [here](Installation-and-Configuration#Configuration), prior to installing `helium-cli` in your project.