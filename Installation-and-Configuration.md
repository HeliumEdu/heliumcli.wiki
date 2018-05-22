### Installation

Documentation coming soon.

### Configuration

The following environment variables can be set prior to installation to override their defaults:

* `HELIUMCLI_GIT_PROJECT` - parent URL of all Git repos
* `HELIUMCLI_PROJECTS` - repo name of each Git project (relative to `HELIUMCLI_GIT_PROJECT`)
* `HELIUMCLI_PROJECTS_RELATIVE_DIR` - where all projects will be cloned and stored relative to this tool
* `HELIUMCLI_SERVER_BIN_FILENAME` - the relative path of the server executable for each project (if one exists)
* `HELIUMCLI_ANSIBLE_RELATIVE_DIR` - where Ansible configurations, used for deployment, live relative to this tool
* `HELIUMCLI_ANSIBLE_COPYRIGHT_NAME_VAR` - the name of the Ansible variable that contains copyright information for updating headers
* `HELIUMCLI_HOST_PROVISION_COMMAND`
* `HELIUMCLI_VERSION_INFO_PROJECT` - the project that holds the master version file
* `HELIUMCLI_VERSION_INFO_PATH` - the location of the version file, relative to `VERSION_INFO_PROJECT`

Once installation is complete, these values live on `config.yml` and can be changed there.