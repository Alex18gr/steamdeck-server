We need to disable the DSN Listener for the systemd-resolved.

bash# Edit το resolved config
sudo nano /etc/systemd/resolved.conf
Add or change

[Resolve]
DNSStubListener=no

Then:

bash# Restart το service
sudo systemctl restart systemd-resolved

Remove the symlink and create newresolv.conf
sudo rm /etc/resolv.conf
echo "nameserver 127.0.0.1" | sudo tee /etc/resolv.conf

If something goes wrong:

Backup Plan
Αν κάτι πάει στραβά και χάσεις internet:
bash# Γύρνα πίσω
sudo nano /etc/systemd/resolved.conf
# Βάλε: DNSStubListener=yes
sudo systemctl restart systemd-resolved