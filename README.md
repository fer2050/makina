#!/bin/bash

# Enable IP forwarding
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.conf
sysctl -p /etc/sysctl.conf

# Install tailscale
yum install yum-utils
yum-config-manager --add-repo https://pkgs.tailscale.com/stable/amazon-linux/2/tailscale.repo
yum --disablerepo="*" --enablerepo=tailscale-stable install -y tailscale
systemctl enable --now tailscaled
tailscale up --advertise-routes={{.SubnetRoutes}} --authkey={{.AuthKey}}
