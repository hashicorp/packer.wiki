The purpose of this page is work through a real-world example that touches on different cloud and Linux technologies.

Start with: Official Ubuntu 14.04 AMI

Complaints:

* on first boot, apt is not updated or upgraded or dist-upgraded
* /etc/hosts is not managed (try: `sudo true`)

Now, we could just manually edit `/etc/cloud/cloud.cfg` and capture the image in order to resolve these complaints.  Can we make Packer do this (and more) for us?  Note that cloud-init's ability to update packages will result in longer first boot times as the AMI gets more stale.

# Package updates

AMIs start to get stale the moment they are created.  This is not a big problem, but it's one we can solve pretty smoothly.  First, we will use Packer to generate an up-to-date AMI by installing the latest packages.  Then we will use Packer to edit `/etc/cloud/cloud.cfg` to make sure that our new AMI will have the latest packages even if it is booted months later.  In other words: Packer will bring the AMI up to date, and cloud-init will bring the machine (generated from the AMI) even further up to date.

# /etc/hosts

If your hostname is not present in /etc/hosts, then some system utilities will complain or even misbehave (block for long timeouts, or worse).  The default Ubuntu 14.04 AMI does not automatically manage /etc/hosts for the user, expecting the user to make manual edits to match the expected environment: `sudo true` complains, if not on first boot then at least after a reboot.  Instead, for our purposes, we will want cloud-init to add an entry for 127.0.1.1 with the machine's hostname to /etc/hosts.  This is accomplished by setting `manage_etc_hosts: true` at the toplevel in `/etc/cloud/cloud.cfg`