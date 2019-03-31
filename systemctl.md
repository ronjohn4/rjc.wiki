A great article is at Digital Ocean:
https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units


systemctl commands require sudo 

systemctl start <.service file>
systemctl stop <.service file>
systemctl restart <.service file>
systemctl reload <.service file>  #will not interrupt current service

systemctl enable <.service file>  #will automatically start on boot
systemctl disable <.service file>

systemctl list-units  #unit files that systemd has listed as "active"
systemctl list-units --all  #units that systemd has loaded or attempted to load
systemctl list-unit-files  #list all of the units installed on the system

journalctl -b -k #display system log entries
  -b since last boot
  -k kernel messages only
  
journalctl status <.service file>  #display unit level status messages
  -u journal entries for the unit
  -b since last boot
  <.service file> messages for this service only
  
  
systemctl cat <.service file>

systemctl poweroff
systemctl reboot