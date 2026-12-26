## NEXT

## v0.0.10

- Add `nomad_scheduler_memory_oversubscription_enabled` (default
  false): renders `server { default_scheduler_config {
  memory_oversubscription_enabled = true } }` in server.hcl when
  true. The block only primes a FRESH cluster bootstrap; on a
  bootstrapped cluster the raft-persisted scheduler config
  (operator API) is authoritative — the stanza is reprovision
  parity so a rebuild does not silently lose the setting. Render
  test tests/server-hcl-render.yml covers true/false/absent.

## v0.0.9

- Harden the Consul binding-rule find: match all identity fields
  (AuthMethod, BindType, BindName, Selector) against the desired
  facts instead of hand-written literals. The old find matched
  AuthMethod+BindType only (service rule) or plus a literal
  Selector (task rule), so a same-class rule with a different
  BindName was silently adopted or a legitimate rule was missed
  and duplicated — and the literal Selector compare was
  YAML-escaping sensitive. Description drift stays out of the
  match: the update tasks reconcile it in place.
- Add a loud create guard: when a rule exists for the same auth
  method and bind type but does not match the role's identity, the
  run fails with a reconcile-by-hand message instead of creating a
  duplicate binding rule (Consul applies the first matching rule
  at login, so duplicates make bindings unpredictable).
- Add tests/binding-rules-find-guard.yml: local-mode unit test of
  the find and guard expressions with three scenarios (empty list,
  the live production rule shapes, a foreign same-class rule) plus
  a lock-check tying the test to the role's expressions.

## 1.9.7

- Add NVIDIA GPU device plugin support: `nomad_nvidia_enable` installs
  the `nomad-device-nvidia` binary into `nomad_plugin_dir` and renders
  the plugin stanza in `client.hcl` (a `nomad-device-nvidia` key in
  `nomad_plugins` overrides the generated block);
  `nomad_nvidia_toolkit_enable` installs the NVIDIA Container Toolkit
  from the NVIDIA repositories and registers the `nvidia` docker
  runtime. GPU drivers stay unmanaged - README documents Rocky Linux 10
  proprietary (`cuda-drivers`) and open (`nvidia-open`) driver install.
- Add Consul Workload Identity support for Nomad >= 1.8 (required from Nomad
  1.10, which removed the token-based authentication workflow):
  `nomad_consul_workload_identity` renders `consul.service_identity` /
  `consul.task_identity` (servers) and `consul.service_auth_method` /
  `consul.task_auth_method` (clients); `nomad_consul_manage_workload_identity`
  provisions the matching Consul auth method, binding rules, policy and role
  (same objects as `nomad setup consul`), idempotently via the Consul HTTP API.
- Add Consul workload identity template fallback
  `nomad_consul_template_use_client_token`: renders
  `client.template.use_client_consul_token` inside the client template
  stanza (merged with `nomad_template_config` into a single stanza); the
  flag defaults to false and renders byte-identical; declare
  `nomad_template_config` and `nomad_plugins` in argument_specs
  (pre-existing gap).
- Render `client.cni_path` from `nomad_cni_path` when CNI is enabled
  (default `nomad_cni_dir`): the Nomad default search path
  /opt/cni/bin:/usr/libexec/cni triggers a fingerprint warning on Rocky
  because /usr/libexec/cni never exists when CNI installs into
  `nomad_cni_dir`; adopt the FYUL consul_identity retry patch
  (register/until/retries on the Consul auth-method update task so the
  update survives the JWKS fetch right after the handler flush).
- Add docker live-restore support `nomad_docker_live_restore`: merge
  "live-restore": true into /etc/docker/daemon.json (preserving existing
  content such as the nvidia runtime from nvidia-ctk) and SIGHUP the
  daemon via a Reload docker handler - no container downtime, no Nomad
  agent restart.
- Add host_volume for nomad client (thanks @ducminhle)
- Update CONTRIBUTORS
- Update documentation

## 1.9.5

- Nomad v0.10.3
- Fix Nomad Debian initscript issue (thanks @raposalorx)
- Add Amazon Linux support to check (thanks @blade2005)
- Update Contributors
- Update documentation

## 1.9.4

- Correct dmsetup issue (thanks @cimermanGregor)
- Update CONTRIBUTORS

## v1.9.3

- Nomad v0.10.2
- Remove root user from docker group (thanks @jadams)
- Use JSON for custom configuration/fix template (thanks @heri16)

## v1.9.2

- Nomad v0.10.1
- Production hardening of systemd unit (thanks @bdossantos)
- Update documentation

## v1.9.1

- Nomad v0.10.0
- add nomad_consul_tags option (thanks @camskkz)
- Update documentation

## v1.9.0

- Nomad v0.9.6
- Fedora support (thanks @rbjorklin)
- Update documentation

## v1.8.9

- Nomad v0.9.5
- Update documentation

## v1.8.8

- Nomad v0.9.4
- Update documentation

## v1.8.7

- Nomad v0.9.2
- Use SELinux module in tasks/selinux
- Remove invalid nomad_log_dir configuration (#39)
- Update documentation

## v1.8.6

- Correct args for install task

## v1.8.5

- Fix: install: set explicit bash shell to use pipefail
- Update documentation

## v1.8.4

- Nomad v0.9.1
- Add Arch Linux support (thanks @bilke)
- chroot_env config for exec and Java drivers (thanks @pxsloot)
- Update shell task with pipefail

## v1.8.3

- Clean up task items for best practices
- Update documentation

## v1.8.2

- Nomad v0.9.0
- Add consul token support (thanks @bewiwi)
- Update documentation

## v1.8.1

- Nomad v0.8.7
- Improve tasks and templates (thanks @blaet)
- Correct init script (thanks @shoreflyer)
- nomad_verify_server_hostname/nomad_verify_https_client (thanks @jsecchiero)
- Update CONTRIBUTORS

## v1.8.0

- Nomad v0.8.6
- Consistent boolean usage
- Improve Consul bootstrapping (thanks @RodolpheFouquet)
- Systemd daemon reload (thanks @mrvovanness)
- Advertise ports (thanks @Tsuki)
- Update CONTRIBUTORS

## v1.7.9

- Nomad v0.8.4
- Explicit owner and mode for config files (thanks @groggemans)
- Update Jinja2 tests (thanks @ccf)
- Update documentation

## v1.7.8

- Nomad v0.8.3
- Add Vault and ACL support (thanks @groggemans)
- Handle installing different arch at the same time (thanks @lanefu)
- Update documentation

## v1.7.7

- Nomad version 0.7.0
- Explicit owner and mode for config files (thanks @groggemans)
- Add initial TLS (thanks @jsecchiero)
- Restart service when modified (thanks @jsecchiero)
- Enable debian > 6.3 (thanks @jsecchiero)
- Update documentation (thanks @jsecchiero)

## v1.7.6

- Nomad 0.6.3
- Finish cluster_nodes -> nomad_instances renaming
- Update CONTRIBUTORS
- Typo fixes (thanks @kjagiello)

## v1.7.5

- Nomad v0.6.2
- Re-instate nomad_use_consul functionality (thanks @awheeler)

## v1.7.4

- Proper client/server template rendering (thanks @awheeler)

## v1.7.3

- Nomad version 0.6.0

## v1.7.2

- Conditionally include options and meta to avoid error when empty
- Rename `nomad_cluster_nodes` label to `nomad_instances`

## v1.7.1

- Clean up docker tasks
- Fix debian init and client only config (thanks @groggemans)

## v1.7.0

- Update README (thanks @groggemans)
- Add meta parameters to client template (thanks @groggemans)
- Add options parameters to client template (thanks @groggemans)
- Update and fix CONTRIBUTORS file (thanks @groggemans)
- Small syntax fixes and init script updates (thanks @groggemans)
- Update and extend config templates (thanks @groggemans)
- Main tasks cleanup (thanks @groggemans)
- Initial reordering of role defaults (thanks @groggemans)
- Move asserts and checks to there own file (thanks @groggemans)
- CHANGELOG++

## v1.6.5

- Add custom configuration option (thanks @awheeler)
- Fixed systemd service file when nomad_custom_config used (thanks @awheeler)
- Update documentation
- Update task meta
- Update role meta
- Update CONTRIBUTORS

## v1.6.4

- Fix log portion of start line in init script - fixes #13
- Fix bad nomad_docker_enable variable refs
- Update CONTRIBUTING

## v1.6.3

- Remove bootstrap task

## v1.6.2

- Move bootstrap into server config
- Remove bootstrap node role
- Use node role in startup scripts
- Update startup scripts
- Update install playbook

## v1.6.1

- Fix install task issue

## v1.6.0

- Use all directory variables in all templates
  - Addresses #8
  - Addresses #9
- New variables:
  - `nomad_lockfile`
  - `nomad_run_dir`
- Updated init script templates
- Updated systemd unit template
- Convert to local action plays

## v1.5.7

- Nomad version 0.5.6
- Update documentation

## v1.5.6

- Add iface env var

## v1.5.5

- Fix cluster_nodes references

## v1.5.4

- Make nomad user account dynamic and also a system account

## v1.5.3

- Nomad version 0.5.5
- Updated documentation

## v1.5.2

- Initial ARM support (thanks @lanefu)

## v1.5.1

- Enable the service when starting
- Prefer compact YAML in tasks
- Task cleanup

## v1.5.0

- Version fix

## v1.4.6

- Better conditionals for init scripts fixes #5
- Change to compact YAML
- Misc task updates

## v1.4.5

- Switch init scripts to send SIGTERM to address #2
- Add leave_on_terminate and set to True by default

## v1.4.4

- Nomad 0.5.4
- Fixed typo in install tasks fixes #6 (thanks @asemt)
- Added nomad_group_name and use nomad_iface (thanks @dggreenbaum)
- Updated documentation

## v1.4.3

- Nomad 0.5.4

## v1.4.2

- Checks for existing packages and summary files
- Nomad 0.5.2

## v1.4.1

- Nomad 0.5.1
- Add NOMAD_VERSION environment variable
- Fix typo in default variables

## v1.4.0

- Nomad 0.5.0
- Automatic SHA determination
- Streamline and split out install, Docker, and SELinux tasks
- Remove deprecated task files
- Establish OS vars
- Update documentation

## v1.3.3

- Correct var
- More SELinux config

## v1.3.2

- Disable SELinux when Docker is used

## v1.3.1

- Update/validate CentOS 7 box
- Update documentation
- Update failure cases for CentOS

## v1.3.0

- Remove Docker majority of bits except for supporting packages, etc.
- Docker will only be installed for Vagrant based clusters via the
  Vagrant provisioner when environment variable `NOMAD_DOCKER_ENABLE="true"`
  is set
- Update start scripts to be smarter about node role
- Add cgroups packages on Debian/Ubuntu
- Run Nomad as root for now

## v1.2.1

- Renamed vars to be more in line with Nomad terminology
- Switched to merged config style with base, bootstrap, server, client

## v1.2.0

- Dropping native Docker subsystem support in favor of external role
- Attempting to run nomad as nomad user

## v1.1.9

- Remove deprecated tasks
- Add conditionals to tasks

## v1.1.8

- Update doc meta

## v1.1.7

- Update default variables
- Update supported versions
- Update documentation — now w/ more header meta (h/t @dochang)

## v1.1.6

- Update OS packages
- Update signing key tasks

## v1.1.5

- Keyserver quoting

## v1.1.4

- Update supported versions
- Fix up unarchive task quoting

## v1.1.3

- Fix package name vars

## v1.1.2

- Tests run best when they exist!

## v1.1.1

- Switch to galaxy_tags
- Enable CI

## v1.1.0

- Prepare role for Galaxy
- Add optional Docker installation support
- Update initial configuration
- Update documentation
- Update start scripts

## v1.0.2

- Enable and start nomad service
- Fixup initial configuration paths
- Update documentation

## v1.0.1

- Remove unused variables
- Update documentation

## v1.0.0

- Installs Nomad on each node
- Installs example configuration for server and client
- Installs example init, systemd, and upstart scripts
- Correct versions
- Update Galaxy meta
