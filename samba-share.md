# Samba file share

Install and create the folder:
    sudo apt install -y samba
    sudo mkdir -p /srv/share
    sudo chown -R <user>:<user> /srv/share

Add to /etc/samba/smb.conf:
    [KhanShare]
       path = /srv/share
       browseable = yes
       read only = no
       valid users = <user>
       create mask = 0664
       directory mask = 0775

Set the Samba password and restart:
    sudo smbpasswd -a <user>
    sudo systemctl restart smbd

Test: `smbclient //localhost/KhanShare -U <user>` and `sudo smbstatus`.
Connect: `smb://<address>/KhanShare` as a registered user.

git add . && git commit -m "Add Samba file share notes" && git push
