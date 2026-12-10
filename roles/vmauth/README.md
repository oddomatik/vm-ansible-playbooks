# vmauth

Role to install and configure vmauth. Installs by using binary from Github releases.

## Parameters

The following table lists the configurable parameters of the roles and their default values.

| Parameter                          | Description                                                                                                                | Default                                                                                            |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| vmauth_repo_url                    | Repository to use for download.                                                                                            | `https://github.com/VictoriaMetrics/VictoriaMetrics`                                               |
| vmauth_version                     | vmauth version                                                                                                             | `v1.158.0`                                                                                         |
| vmauth_enterprise                  | Whether to use enterprise version of binaries. Releases that no longer verify license keys run with `-eula`, see [Enterprise installation](../../enterprise.md). | `false`                                                                                            |
| vmauth_license_key                 | License key for enterprise. Ignored by releases that run with `-eula`, see [Enterprise installation](../../enterprise.md). | `""`                                                                                               |
| vmauth_license_key_file            | License key file for enterprise. Ignored by releases that run with `-eula`, see [Enterprise installation](../../enterprise.md). | `""`                                                                                               |
| vmauth_accept_eula                        | Accept the [Enterprise Software Agreement](https://victoriametrics.com/legal/esa/). Must be `true` for enterprise releases that run with `-eula`. Falls back to `vm_enterprise_accept_eula`. | `false` |
| vmauth_download_url                | URL to download archive                                                                                                    | `{{ vmauth_repo_url }}/releases/download/{{ vmauth_version }}/vmutils{{ vmauth_platform }}-{{ go_arch }}-{{ vmauth_version }}.tar.gz` |
| vmauth_service_name                | Name of the installed system service                                                                                       | `vmauth`                                                                                           |
| vmauth_system_user                 | User to run vmauth                                                                                                         | `victoriametrics`                                                                                  |
| vmauth_system_group                | Group for user of vmauth                                                                                                   | `{{ vmauth_system_user }}`                                                                         |
| vmauth_service_state               | Default state of systemd service                                                                                           | `started`                                                                                          |
| vmauth_service_enabled             | Whether to enable systemd service                                                                                          | `true`                                                                                             |    
| vmauth_config_dir                  | Location for config files                                                                                                  | `/opt/victoriametrics-vmauth`                                                                      |
| vmauth_bin_dir                     | Location for binary file                                                                                                   | `/usr/local/bin`                                                                                   |
| vmauth_config                      | Config parameters to be passed via environment variables                                                                   | `{}`                                                                                               |
| vmauth_service_args                | Extra command-line flags for vmauth, passed as-is.                                                                         | `{}`                                                                                               |
| vmauth_exec_start_post             | Post start hook (systemd `ExecStartPost`, OpenRC `start_post`).                                                            | `""`                                                                                               |
| vmauth_exec_stop                   | Stop command (systemd `ExecStop`, OpenRC `stop_pre`).                                                                      | `""`                                                                                               |
| vmauth_auth_config                 | vmauth authentication config.                                                                                              | See [defaults.yml](./defaults/main.yml)                                                            |
| vmauth_install_download_to_control | Whether use control or remote host to download installation archive                                                        | `false`                                                                                             |
| vmauth_systemd_protect_home        | Configure Systemd home protection. Ignored with OpenRC. See See https://www.freedesktop.org/software/systemd/man/systemd.exec.html#ProtectHome= | `"yes"`                                                                                            |
| vmauth_ansible_no_log              | Hide output (including `--diff`) of tasks that render files which may contain secrets. Falls back to `vm_ansible_no_log`, which sets it for all roles at once | `true`                                                                                             |
| vm_proxy_http                      | Sets environment for downloading archive                                                                                   | `""`                                                                                               |
| vm_proxy_https                     | Sets environment for downloading archive                                                                                   | `""`                                                                                               |

## Configuration via environment variables

This role configures vmauth using environment variables via `vmauth_config` with `-envflag.enable`. Additional flags can also be passed directly on the command line via `vmauth_service_args`.

For `vmauth_config` keys: each `.` in a flag name must be replaced with `_` when passed as an environment variable. See [VictoriaMetrics documentation](https://docs.victoriametrics.com/victoriametrics/single-server-victoriametrics/#environment-variables) for details.

For `vmauth_service_args` keys: dots can be used as-is since these are passed directly as command-line flags. A list value renders the flag once per item, which is required for flags accepting multiple values.

```yaml
vmauth_config:
  # envflag-based config: use _ instead of .
  http_pathPrefix: "/vm"  # corresponds to -http.pathPrefix flag

vmauth_service_args:
  # CLI flags: dots work as-is
  http.pathPrefix: "/vm"  # passed directly as --http.pathPrefix
```

## Config reload

Changes to `auth.yaml` trigger a config reload (`systemctl reload vmauth`) via SIGHUP instead of a full service restart, as described in the [vmauth documentation](https://docs.victoriametrics.com/vmauth/#how-to-reload-the-config). Changes to the systemd unit file or environment file (`vmauth.conf`) still trigger a full service restart.

## OpenRC

On hosts where Ansible detects OpenRC (`ansible_service_mgr` is `openrc`, for example Alpine Linux) the role installs:

- `/etc/init.d/{{ vmauth_service_name }}` - init script which runs the binary with `supervise-daemon`, so that it is restarted after a crash, and sends its output to syslog. `rc-service vmauth reload` sends `SIGHUP`, like `systemctl reload`.
- `/etc/conf.d/{{ vmauth_service_name }}` - settings rendered from the role variables: the user and group, the command line from `vmauth_service_args` and `vmauth_config` exported as environment variables. Mode `0600`.

`{{ vmauth_config_dir }}/vmauth.conf` is not written on OpenRC hosts; `vmauth_config` goes to the conf.d file instead, with each value quoted for the shell. A `.` in a `vmauth_config` key is replaced with `_`, since shell variable names cannot contain dots.

The service user is created with the `/sbin/nologin` shell. `vmauth_exec_start_post` and `vmauth_exec_stop` run as root, not as the service user.

The systemd specific hardening options (`ProtectSystem`, `ProtectHome` and similar) have no OpenRC equivalent; the service only gets `no_new_privs`.

Ansible needs Python and GNU tar on the target host: `apk add python3 tar`.
