# vminsert

Role to install and configure vminsert. Installs by using binary from Github releases.

## Parameters

The following table lists the configurable parameters of the roles and their default values.

| Parameter                            | Description                                                                                                                | Default                                                                                                  |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| vminsert_repo_url                    | Repository to use for download.                                                                                            | `https://github.com/VictoriaMetrics/VictoriaMetrics`                                                     |
| vminsert_version                     | vminsert version                                                                                                           | `v1.158.0`                                                                                               |
| vminsert_enterprise                  | Whether to use enterprise version of binaries. Releases that no longer verify license keys run with `-eula`, see [Enterprise installation](../../enterprise.md). | `false`                                                                                                  |
| vminsert_license_key                 | License key for enterprise. Ignored by releases that run with `-eula`, see [Enterprise installation](../../enterprise.md). | `""`                                                                                                     |
| vminsert_license_key_file            | License key file for enterprise. Ignored by releases that run with `-eula`, see [Enterprise installation](../../enterprise.md). | `""`                                                                                                     |
| vminsert_accept_eula                        | Accept the [Enterprise Software Agreement](https://victoriametrics.com/legal/esa/). Must be `true` for enterprise releases that run with `-eula`. Falls back to `vm_enterprise_accept_eula`. | `false` |
| vminsert_service_name                | Name of the installed system service                                                                                       | `vminsert`                                                                                               |
| vminsert_download_url                | URL to download archive                                                                                                    | `{{ vminsert_repo_url }}/releases/download/{{ vminsert_version }}/victoria-metrics{{ vminsert_platform }}-{{ go_arch }}-{{ vminsert_version }}-cluster.tar.gz` |
| vminsert_system_user                 | User to run vminsert                                                                                                       | `victoriametrics`                                                                                        |
| vminsert_system_group                | Group for user of vminsert                                                                                                 | `{{ vminsert_system_user }}`                                                                             |
| vminsert_service_state               | Default state of systemd service                                                                                           | `started`                                                                                                |
| vminsert_service_enabled             | Whether to enable systemd service                                                                                          | `true`                                                                                                   |    
| vminsert_config_dir                  | Location for config files                                                                                                  | `/opt/victoriametrics-vminsert`                                                                          |
| vminsert_bin_dir                     | Location for binary file                                                                                                   | `/usr/local/bin`                                                                                         |
| vminsert_config                      | Config parameters to be passed via environment variables                                                                   | See [defaults.yml](./defaults/main.yml)                                                                  |
| vminsert_relabel_config              | Relabeling configuration for vminsert                                                                                      | `""`                                                                                                     |
| vminsert_exec_start_post             | Post start hook (systemd `ExecStartPost`, OpenRC `start_post`).                                                            | `""`                                                                                                     |
| vminsert_exec_stop                   | Stop command (systemd `ExecStop`, OpenRC `stop_pre`).                                                                      | `""`                                                                                                     |
| vminsert_install_download_to_control | Whether use control or remote host to download installation archive                                                        | `false`                                                                                                   |
| vminsert_systemd_protect_home        | Configure Systemd home protection. Ignored with OpenRC. See See https://www.freedesktop.org/software/systemd/man/systemd.exec.html#ProtectHome= | `"yes"`                                                                                                  |
| vminsert_ansible_no_log              | Hide output (including `--diff`) of tasks that handle the license key. Falls back to `vm_ansible_no_log`, which sets it for all roles at once | `true`  |
| vm_proxy_http                        | Sets environment for downloading archive                                                                                   | `""`                                                                                                     |
| vm_proxy_https                       | Sets environment for downloading archive                                                                                   | `""`                                                                                                     |

## Configuration via environment variables

This role configures vminsert using environment variables with `-envflag.enable`. Each `.` in a flag name must be replaced with `_` when passed as an environment variable. See [VictoriaMetrics documentation](https://docs.victoriametrics.com/victoriametrics/single-server-victoriametrics/#environment-variables) for details.

For example, to set the `-insert.maxQueueDuration` flag, use `insert_maxQueueDuration` as the key in `vminsert_config`:

```yaml
vminsert_config:
  replicationFactor: 1
  storageNode: "vmstorage1,vmstorage2,vmstorage3"
  insert_maxQueueDuration: "1m"  # corresponds to -insert.maxQueueDuration flag
```

## OpenRC

On hosts where Ansible detects OpenRC (`ansible_service_mgr` is `openrc`, for example Alpine Linux) the role installs:

- `/etc/init.d/{{ vminsert_service_name }}` - init script which runs the binary with `supervise-daemon`, so that it is restarted after a crash, and sends its output to syslog.
- `/etc/conf.d/{{ vminsert_service_name }}` - settings rendered from the role variables: the user and group, and `vminsert_config` exported as environment variables. Mode `0600`.

`{{ vminsert_config_dir }}/vminsert.conf` is not written on OpenRC hosts; `vminsert_config` goes to the conf.d file instead, with each value quoted for the shell. A `.` in a `vminsert_config` key is replaced with `_`, since shell variable names cannot contain dots.

The service user is created with the `/sbin/nologin` shell. `vminsert_exec_start_post` and `vminsert_exec_stop` run as root, not as the service user.

The systemd specific hardening options (`ProtectSystem`, `ProtectHome` and similar) have no OpenRC equivalent; the service only gets `no_new_privs`.

Ansible needs Python and GNU tar on the target host: `apk add python3 tar`.
