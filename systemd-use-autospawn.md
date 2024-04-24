
Ubuntu 20.04 want to use systemd to start and stop pulseaudio for each user.

To see status

systemctl --user status pulseaudio

To disable systemd pulseaudio control

systemctl --user stop pulseaudio.socket
systemctl --user stop pulseaudio.service
systemctl --user mask pulseaudio.service
systemctl --user mask pulseaudio.socket

Then edit /etc/pulse/client.conf and uncomment the 'autospawn = yes' line

