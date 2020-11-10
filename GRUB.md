## Alterar timeout de logon Grub


1. `sudo nano /etc/default/grub`
1. `TIMEOUT=` (configurar o tempo em segundos em que o grub ficará aguardando - para entrar direto colocar 0)
1. `sudo update-grub` (atualizar a configuração)
1. `sudo reboot` (reiniciar o sistema)
