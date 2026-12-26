---
description: Tutorial on how to configure a local RPM repository with selected packages.
---

# Configure a local RPM repository

This tutorial provides an example on how to configure a local RPM repository with selected packages on a server. This might be useful, for example, when you need to install RPM packages to worker nodes without internet access. This tutorial has been tested with AlmaLinux 10, but the commands should also work on other RPM based distros, such as Rocky Linux.

!!! warning "This example uses HTTP"

    This example does not configure encryption for the HTTP server. Suitable only for development use in private networks.

The RPM repository is accessed using HTTP, so we will need an HTTP server (`httpd`) on the machine.

```sh
# Install and enable the HTTP server daemon.
sudo dnf install httpd -y
sudo systemctl enable --now httpd

# Create a directory for the packages
sudo mkdir -p /var/www/html/Internal
```

If you are using a source image that enables firewall by default, allow access to the HTTP port.

```sh
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```

Next, download the packages you want to include in the repository to the `/var/www/html/Internal` directory. The snippet below downloads `httpd`, `firewalld`, `tar` and `zip` packages with their dependencies. The `dnf download` sub-command comes from a plugin, so on minimal installations you might to install the plugin separately.

```sh
packages="httpd firewalld tar zip"
for pkg in $packages; do
  sudo dnf download --resolve --alldeps --downloaddir /var/www/html/Internal $pkg
done
```

Note that your worker nodes should use the same CPU architecture and OS version for these packages to be installable.

The packages were downloaded using sudo so we need to fix the permissions to make the files available to httpd server.

```sh
# Set the ownership of the repository directory to the Apache user.
cd /var/www/
sudo chown -R apache:apache html/
```

Finally, we need to create the repository metadata.

```sh
cd /var/www/html/Internal
sudo dnf install createrepo_c -y
sudo createrepo .
```

The local repository is now available in the `/Internal` path of the server.

If you download more packages to the repository, run `createrepo` again with the `--update` parameter and clean repository metadata on worker nodes with `sudo dnf clean metadata`.
