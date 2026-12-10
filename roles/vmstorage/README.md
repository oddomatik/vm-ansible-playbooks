# vmstorage

Role to install and configure vmstorage. Installs by using binary from Github releases.

## Parameters

The following table lists the configurable parameters of the roles and their default values.

| Parameter                             | Description                                                                                                                | Default                                                                                                     |
|---------------------------------------|----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| vmstorage_version                     | vmstorage version                                                                                                          | `v1.158.0`                                                                                                  |
| vmstorage_enterprise                  | Whether to use enterprise version of binaries. Releases that no longer verify license keys run with `-eula`, see [Enterprise installation](../../enterprise.md). | `false`                                                                                                     |
| vmstorage_license_key                 | License key for enterprise. Ignored by releases that run with `-eula`, see [Enterprise installation](../../enterprise.md). | `""`                                                                                                        |
| vmstorage_license_key_file            | License key file for enterprise. Ignored by releases that run with `-eula`, see [Enterprise installation](../../enterprise.md). | `""`                                                                                                        |
| vmstorage_accept_eula                        | Accept the [Enterprise Software Agreement](https://victoriametrics.com/legal/esa/). Must be `true` for enterprise releases that run with `-eula`. Falls back to `vm_enterprise_accept_eula`. | `false` |
| vmstorage_service_name                | Name of the installed system service                                                                                       | `vmstorage`                                                                                                 |
| vmstorage_repo_url                    | Repository to use for download.                                                                                            | `https://github.com/VictoriaMetrics/VictoriaMetrics`                                                        |
| vmstorage_download_url                | URL to download archive                                                                                                    | `{{ vmstorage_repo_url }}/releases/download/{{ vmstorage_version }}/victoria-metrics{{ vmstorage_platform }}-{{ go_arch }}-{{ vmstorage_version }}-cluster.tar.gz` |
| vmstorage_system_user                 | User to run vmstorage                                                                                                      | `victoriametrics`                                                                                           |
| vmstorage_system_group                | Group for user of vmstorage                                                                                                | `{{ vmstorage_system_user }}`                                                                               |
| vmstorage_service_state               | Default state of systemd service                                                                                           | `started`                                                                                                   |
| vmstorage_service_enabled             | Whether to enable systemd service                                                                                          | `true`                                                                                                      |    
| vmstorage_retention_period            | Set retentionPeriod value                                         |                                                      `1`                                                                     |
| vmstorage_config_dir                  | Location for config files                                                                                                  | `/opt/victoriametrics-vmstorage`                                                                            |
| vmstorage_bin_dir                     | Location for binary file                                                                                                   | `/usr/local/bin`                                                                                            |
| vmstorage_config                      | Config parameters to be passed via environment variables                                                                   | See [defaults.yml](./defaults/main.yml)                                                                     |
| vmstorage_data_dir                    | Data directory to use for vmstorage                                                                                        | `"/var/lib/vmstorage"`                                                                                      |
| vmstorage_exec_start_post             | Post start hook (systemd `ExecStartPost`, OpenRC `start_post`).                                                            | `""`                                                                                                        |
| vmstorage_exec_stop                   | Stop command (systemd `ExecStop`, OpenRC `stop_pre`).                                                                      | `""`                                                                                                        |
| vmstorage_install_download_to_control | Whether use control or remote host to download installation archive                                                        | `false`                                                                                                      |
| vmstorage_systemd_protect_home        | Configure Systemd home protection. Ignored with OpenRC. See See https://www.freedesktop.org/software/systemd/man/systemd.exec.html#ProtectHome= | `"yes"`                                                                                                     |
| vmstorage_ansible_no_log              | Hide output (including `--diff`) of tasks that handle the license key. Falls back to `vm_ansible_no_log`, which sets it for all roles at once | `true`  |
| vm_proxy_http                         | Sets environment for downloading archive                                                                                   | `""`                                                                                                        |
| vm_proxy_https                        | Sets environment for downloading archive                                                                                   | `""`                                                                                                        |

## Configuration via environment variables

This role configures vmstorage using environment variables with `-envflag.enable`. Each `.` in a flag name must be replaced with `_` when passed as an environment variable. See [VictoriaMetrics documentation](https://docs.victoriametrics.com/victoriametrics/single-server-victoriametrics/#environment-variables) for details.

For example, to set the `-storage.minFreeDiskSpaceBytes` flag, use `storage_minFreeDiskSpaceBytes` as the key in `vmstorage_config`:

```yaml
vmstorage_config:
  retentionPeriod: 1
  storageDataPath: "/var/lib/vmstorage"
  storage_minFreeDiskSpaceBytes: "1GB"  # corresponds to -storage.minFreeDiskSpaceBytes flag
```

## OpenRC

On hosts where Ansible detects OpenRC (`ansible_service_mgr` is `openrc`, for example Alpine Linux) the role installs:

- `/etc/init.d/{{ vmstorage_service_name }}` - init script which runs the binary with `supervise-daemon`, so that it is restarted after a crash, and sends its output to syslog.
- `/etc/conf.d/{{ vmstorage_service_name }}` - settings rendered from the role variables: the user and group, and `vmstorage_config` exported as environment variables. Mode `0600`.

`{{ vmstorage_config_dir }}/vmstorage.conf` is not written on OpenRC hosts; `vmstorage_config` goes to the conf.d file instead, with each value quoted for the shell. A `.` in a `vmstorage_config` key is replaced with `_`, since shell variable names cannot contain dots.

The service user is created with the `/sbin/nologin` shell. `vmstorage_exec_start_post` and `vmstorage_exec_stop` run as root, not as the service user.

The systemd specific hardening options (`ProtectSystem`, `ProtectHome` and similar) have no OpenRC equivalent; the service only gets `no_new_privs`.

Ansible needs Python and GNU tar on the target host: `apk add python3 tar`.
