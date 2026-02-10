<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Yggstack

This is an [Ansible](https://www.ansible.com/) role which installs [Yggstack](https://yggstack.chat/) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Yggstack is a modern IRCd (IRC server software) written in Go.

See the project's [documentation](https://yggstack.chat/about) to learn what Yggstack does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Yggstack with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# yggstack                                                             #
#                                                                      #
########################################################################

yggstack_enabled: true

########################################################################
#                                                                      #
# /yggstack                                                            #
#                                                                      #
########################################################################
```

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `yggstack_environment_variables_additional_variables` variable. See [this section](https://github.com/yggstackchat/yggstack/blob/master/docs/MANUAL.md#environment-variables) on the manual for details.

The role is configured to mount [`ircd.yaml`](../templates/ircd.yaml.j2) onto the container. If you wish to mount and use yours instead, add the following configuration to your `vars.yml` file to avoid using the default configuration file:

```yaml
yggstack_config_custom_enabled: true
```

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Yggstack becomes available at the specified hostname like `ircs://example.com:6697`.

To get started, log in to the server with an IRC client. Since the instance is not secured with a password, you might want to consider to set the shared password with `yggstack_config_server_password` to authenticate who can log in to the instance.

The account registration is disabled by default. To let users register their own accounts, you need to enable it by setting `yggstack_config_accounts_registration_enabled` to `true`.

Refer to [`MANUAL.md`](https://github.com/yggstackchat/yggstack/blob/stable/docs/MANUAL.md) for the instruction about configuring the server. You might also want to have a look at [`USERGUIDE.md`](https://github.com/yggstackchat/yggstack/blob/stable/docs/USERGUIDE.md#introduction) for general information (what IRC is, how you can use the server with an IRC client, etc.)

## Troubleshooting

FAQs are available at <https://github.com/yggstackchat/yggstack/blob/master/docs/MANUAL.md#frequently-asked-questions>.

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu yggstack` (or how you/your playbook named the service, e.g. `mash-yggstack`).

#### Increase logging verbosity

If you want to increase the verbosity, add the following configuration to your `vars.yml` file:

```yaml
yggstack_config_logging_level: debug
```
