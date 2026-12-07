# cs-image-system-ansible-mod-plugin
Modification plugin for [cs-image-system](https://github.com/infrastructurebuilder/cs-image-system-3) using [Ansible](https://github.com/ansible/ansible)

In `cs-image-system` terms, a "modification" is a change performed to a "system image" (not a "base image").  "mod-builders" are plugins that understand how to make such changes, depending on the underlying connection types, and apply those changes.

Anslble is uncommon among these tools in that it internally contains the ability to handle multiple types of connections, from running against "localhost" with local code and local config, to shelling in to remote systems and injecting configuration across the wire.  Among the currently implemented tools for modification, it is generally the most extensively-capable.

The ansible mod-builder is meant to be invoked in a way that makes the most sense for the calling builder, but it is possible that a given builder type would be best served using ansible via some particular ansible-specific invocation.  Unfortunately, determining the _best_ way is not entirely in scope for this codebase. For that reason, we divide this plugin into three types of invocations: "local", "remote", and "inline", and among two types of targets: "instances" and "images".


## Local

These are where ansible is installed on the target system and invoked against some playbook prior to the target being handed off to the next step of its lifecycle. When a local invocation of the ansible mod-builder is passed to an image generator, then: 

- UV needs to be installed on the target system
  - this is technically not a requirement, but is how cs-image-system works. 
  - we  invoke ansible as a uv-run tool, so we can run it without contaminating the target
  - this is  how most cs-image-system  python executions are handled.
- ansible needs to be installed
  - this needs to be done at the proper version for the target OS (this generally matters most when dealing with older OS instances with specific package-management tools, like earlier versions of RHEL and it's underlying dnf libraries).
  - this should be something we can fire once and forget, or possibly return to for reinvocation later.
  - uv allows us to install ansible at a specific version with a specific python interpreter, which is frequently necessary.
- the playbooks and any ancillary configurations need to be copied to the target invocation location
- ansible needs to be started with the correct local configurations to manage the playbook execution

## Inline

Inline invocations are merely a semantic note to a type of local invocation (above).  These are when a given ansible invocation is locally invoked within another process that just accepts the ansible invocation as the plugin passes it.  This is how a cloudinit template would invoke ansible, as well as the way that mkosi does.  It is for systems that don't have internaly tooling to manage how ansible gets invoked, so the lowest common denominator (run locally on the local machine using a local playbook) is used.

## Remote

This is an invocation of ansible local to the lifecycle executor or some subagent, and almost universally uses some form of SSH connection to reach the target system.  The playbooks are read, the Ansible output is generated, and it is sent to the remote side.  This is probably the most common and "normal" execution of Ansible.  This is what usually happens, for instance, when the Packer ansible plugin runs ansible remotely during image creation.  

That technique is generally reliable, but very difficult to debug.  It is recommended that people developing playbooks as configuration for this plugin debug them extensively before attempting to use this method within the cs-image-system.   Fortunately, that's relatively easy to do by trying any executions in a containerized method before switching to a cloud-based bake.


## Instance Targets
Instance targets are relatively simple.  The invocation, usually remote, is performed against the machine during the modification phases of that machines' lifecycle.

## Image Targets
Invocations against an image are performed in a manner that the image builder sees fit, but are universally performed once per-invocaton during the bake process.  A segment of the bake process indicates that a modification is required and the plugin provides that capability through generated playbooks and possibly through scripting to enable those playbooks.

## Recurring Invocation (currently out of scope)
A recurring builder task here is one that gets invoked repeatedly on a running machine.  That machine, almost always an instance, gets the invocation baked into some scheduler (almost always cron), and run at some interval to ensure that certain configurations remain stable.  This will always be a local invocation, although the target playbooks could easily be remotely maintained.
