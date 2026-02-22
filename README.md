<!--
SPDX-FileCopyrightText: 2023 Slavi Pantaleev
SPDX-FileCopyrightText: 2025, 2026 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Yggstack Ansible role

This is an [Ansible](https://www.ansible.com/) role which installs [Yggstack](https://github.com/yggdrasil-network/yggstack) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

This role *implicitly* depends on:

- [`com.devture.ansible.role.playbook_help`](https://github.com/devture/com.devture.ansible.role.playbook_help)
- [`com.devture.ansible.role.systemd_docker_base`](https://github.com/devture/com.devture.ansible.role.systemd_docker_base)

Check [`defaults/main.yml`](defaults/main.yml) for the full list of supported options. Refer to [this page](docs/configuring-yggstack.md) for details about setting up the service with this role.

💡 For an Ansible playbook which integrates this role and makes it easier to use, see the [Mother-of-All-Self-Hosting Ansible playbook](https://app.radicle.xyz/nodes/seed.radicle.garden/rad%3Az2SXkaceJw3YmS89T1xGysnFSjWsw).

## Development

You can optionally install [pre-commit](https://pre-commit.com/) so that simple mistakes are checked and noticed before changes are pushed to a remote branch. See [`.pre-commit-config.yaml`](./.pre-commit-config.yaml) for which hooks are to be executed.

See [this section](https://pre-commit.com/#usage) on the official documentation for usage.

Yggstack
The playbook can install and configure Yggstack for you.

Yggstack is a SOCKS5 proxy server and TCP port forwarder for Yggdrasil, an early-stage implementation of a fully end-to-end encrypted IPv6 network.

See the project's documentation to learn what Yggstack does and why it might be useful to you.

For details about configuring the Ansible role for Yggstack, you can check them via:

🌐 the role's documentation online
📁 roles/galaxy/yggstack/docs/configuring-yggstack.md locally, if you have fetched the Ansible roles
Adjusting the playbook configuration
To enable this service, add the following configuration to your vars.yml file and re-run the installation process:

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
Usage
After running the command for installation, Yggstack becomes available at the IPv6 address which the service generates for you. The IPv6 address, its subnet, and your public key have been been logged to the console logs on the startup. The configuration file (yggdrasil.conf) can be found in yggstack_data_path.

Refer to this section for details about how to set up Yggstack.

Connecting with Traefik
By placing Yggstack before Traefik, it will be possible to serve multiple services via Yggstack. Please follow the example below:

# Expose Traefik to Yggdrasil at port 80 and 443
yggstack_process_extra_arguments_custom:
  - -remote-tcp 80:TRAEFIK_INTERNAL_IP_HERE:8080
  - -remote-tcp 443:TRAEFIK_INTERNAL_IP_HERE:8443

# Connect Yggstack with Traefik
traefik_container_additional_networks_custom:
  - "{{ yggstack_container_network }}"

# Unset the port 80 which Traefik opens to the internet
traefik_container_web_host_bind_port: null

# Unset the port 443 which Traefik opens to the internet
traefik_container_web_secure_host_bind_port: null

# Disable the web entrypoint from being redirected to web-secure
traefik_config_entrypoint_web_to_web_secure_redirection_enabled: false
To expose a service via Traefik, add the configuration like below to your vars.yml file:

Note

This setup requires the connection to the internet to resolve the hostname, if you do not prepare another solution by yourself.

YOUR-SERVICE_enabled: true

YOUR-SERVICE_hostname: SET_HOSTNAME_HERE

# Set the scheme to HTTP. Since Yggdrasil Network is end-to-end encrypted by default, you can ignore the message about insecure connection.
YOUR-SERVICE_scheme: http

# Override the default entrypoint (web-secure)
YOUR-SERVICE_container_labels_traefik_entrypoints: web
If the service requires a TLS certificate for some reason, you can have Traefik obtain one for the hostname by setting it to traefik_additional_domains_to_obtain_certificates_for_custom. Note because by default it requires connection to the internet as it utilizes Let's Encrypt as the ACME certificate resolver, you might have to restart Traefik before enabling Yggstack.

Troubleshooting
See this section on the role's documentation for details.

References
https://yggdrasil-network.github.io/about.html — Basic concepts about Yggdrasil Network
https://yggdrasil-network.github.io/services.html
