This documentation should give better insight into the `helium-cli`, how it works, and how it can be customized and used in your own projects. To get started, have a look at the [Installation and Configuration](Installation-and-Configuration) page, then move on to other pages to better understand the commands that come with this tool.

For further example usage, see Helium's [deploy](https://github.com/HeliumEdu/deploy) project, which utilizes this tool.

### Default Project Structure

By default, this tool assumes a directory structures as follows:

* root repo
  * `.gitignore` (should contain at least `/projects`)
  * `ansible`
    * `group_vars`
      `all.yml`
    * `hosts`
      * `env1`
      * `env2`
    * `<env1>.yml`
    * `<env2>.yml`
  * `projects` (do not commit, as `helium-cli` manages this directory)
    * `proj1`
    * `proj2`

The assumption is that the root repository contains a valid [Ansible project](http://docs.ansible.com/). When `helium-cli` is first run, a configuration file for the current project (directory) will be created (you'll probably want to commit this file) using default values. These defaults, including the expected project structure defined above, can be override by modifying environment variables, as defined [here](Installation-and-Configuration#configuration), prior to initializing a `helium-cli` project.

When the command `helium-cli update-projects` is first run, `projects` will be populated by cloning all repos of `HELIUMCLI_GIT_PROJECT` matching a project name in the `HELIUMCLI_PROJECTS` list. So, for example, `HELIUMCLI_GIT_PROJECT` defaults to `https://github.com/HeliumEdu` and `HELIUMCLI_PROJECTS` defaults to `["platform", "frontend"]`.