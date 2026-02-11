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

This is an [Ansible](https://www.ansible.com/) role which installs [Yggstack](https://github.com/yggdrasil-network/yggstack) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Yggstack is a SOCKS5 proxy server and TCP port forwarder for [Yggdrasil](https://yggdrasil-network.github.io), an early-stage implementation of a fully end-to-end encrypted IPv6 network.

See the project's [documentation](https://github.com/yggdrasil-network/yggstack/blob/develop/README.md) to learn what Yggstack does and why it might be useful to you.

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

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Yggstack becomes available at the IPv6 address which the service generates for you. The IPv6 address, its subnet, and your public key have been been logged to the console logs on the startup. The configuration file (`yggdrasil.conf`) can be found in `yggstack_data_path`.

Consult [this page](https://yggdrasil-network.github.io/configuration.html) on the official documentation for details about the configurations.

Since there does not exist a "bootstrap" peer for the Yggdrasil Network (see [this section](https://yggdrasil-network.github.io/faq.html#ive-just-installed-yggdrasil-and-i-cant-ping-anyone-what-have-i-missed)), you need to configure the Yggdrasil node to have it connect to a peer. If you do not have one, you can try [public peers](https://github.com/yggdrasil-network/public-peers).

See [this section](https://github.com/yggdrasil-network/yggstack/blob/develop/README.md#run-yggstack) on the documentation about how to use Yggstack (exposing services, etc.)

For example, you can expose network services (like a web server) listening on local port 8080 to Yggdrasil network address at port 80 by adding the following configuration to your `vars.yml` file:

```yaml
yggstack_process_extra_arguments_custom:
  - -remote-tcp 80:127.0.0.1:8080
```

Please note that you also need to [install Yggdrasil on your local machine](https://yggdrasil-network.github.io/installation.html) and establish connection between the remote node and the local one (directly or via a public peer), in order to connect to the remote node.

After configuring Yggdrasil on your computer, you can open the URL like `http://[2001:0db8:85a3:0000:0000:8a2e:0370:7334]/` with a web browser, and the browser connects to the web server via the Yggdrasil network. Since Yggdrasil Network is end-to-end encrypted by default, you can ignore the message about insecure connection.

## Troubleshooting

FAQs are available at <https://yggdrasil-network.github.io/faq.html>.

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu yggstack` (or how you/your playbook named the service, e.g. `mash-yggstack`).

## References

- <https://yggdrasil-network.github.io/about.html> — Basic concepts about Yggdrasil Network
- <https://yggdrasil-network.github.io/services.html>
- <https://www.complete.org/yggdrasil/>
