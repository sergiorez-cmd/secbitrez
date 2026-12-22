# Linux Configurações Essenciais de Servidores

## 1° Atualizar pacotes do sistema operacional

---

Debian/Ubuntu
```bash
sudo apt update && sudo apt upgrade -y
```
```bash
sudo apt autoremove -y && sudo apt autoclean
```
RHEL/Rocky/Oracle
```bash
dnf update -y
```
Adicionar repositório opcional em sistemas RHEL
```
dnf install epel-release -y
```

## 2° Usuário administrador (sudoers/sudo su)

---

Debian/Ubuntu
```bash
apt install sudo -y (Somente Debian)
```
```bash
sudo usermod -aG sudo name_user
```
RHEL/Rocky/Oracle
```bash
usermod -aG wheel name_user
```
Arquivo Sudoers para configuração de privilégios administrativos
```text
/etc/sudoers
```
Editar arquivo Sudoers
```bash
visudo -cf /etc/sudoers
```
Adicionar um grupo específico para fins administrativos
```text
%admgrp ALL=(ALL) ALL
```
Verificar usuários do grupo Sudoers
```bash
grep sudo /etc/group
```
```bash
getent group wheel
```

## 3° Configurações de rede (nome de host, endereço IP, gateway, servidores DNS)

---
**Comandos Básicos de Diagnóstico de Redes**

`ip -br a` Listar interfaces e configurações IP

`ip route` Listar rotas de rede

`ping -c 3 nic.br` Verificar conectividade de Internet

`ss -tulnp` Listar portas de serviços TCP/UDP em modo de escuta

`dig nic.br` Verificar resolução de DNS

`curl -I https://nic.br` Consultar servidor web via shell (-I somente cabeçalho de resposta)

`curl -IL https://debian.org` Consultar servidor web via shell (-L segue redirecionamentos de página)

Debian (Edição Manual)
```bash
nano /etc/network/interfaces
```
```text
iface enp0s3 inet static
  address 192.168.1.10
  netmask 255.255.255.0
  network 192.168.1.0
  broadcast 192.168.1.255
  gateway 192.168.1.1
```
```bash
systemctl restart networking
```
```bash
nano /etc/resolv.conf
```
```text
nameserver 9.9.9.9
nameserver 149.112.112.112
```
```bash
hostnamectl set-hostname server1
```
Ubuntu (Edição Manual)
```bash
vim /etc/netplan/50-cloud-init.yaml
```
```text
network:
ethernets:
enp0s3:
dhcp4: false
addresses: [192.168.1.10/24]
nameservers:
addresses: [9.9.9.9,149.112.112.112]
routes:
- to: default
via: 192.168.1.1
```
version: 2
```bash
netplan try
```
```bash
netplan apply
```

RHEL/Rocky/Oracle
```bash
nmtui (modo visual)
```
```bash
nano /etc/sysconfig/network-scripts/ifcfg-enp0s3
```
``` text
BOOTPROTO=static
ONBOOT=yes
IPADDR=192.168.3.20
PREFIX=24
GATEWAY=192.168.3.1
DNS1=208.67.222.222
DNS2=208.67.220.220
```

## 4° Verificar firewall do sistema

---

Debian/Ubuntu
Instalar somente Debian
```bash
sudo apt install ufw -y
```
```bash
sudo ufw status
sudo ufw status verbose
sudo ufw app list
sudo ufw allow OpenSSH
sudo ufw allow 2222/tcp
sudo ufw allow 3000/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw [enable|disable]
sudo ufw reload
sudo ufw show raw
```
RHEL/Rocky/Oracle
```bash
firewall-cmd --state
firewall-cmd --permanent --list-all
firewall-cmd --get-services
firewall-cmd --permanent --add-port=22/tcp
firewall-cmd --permanent --add-service=ssh
firewall-cmd --permanent --add-service=cockpit
firewall-cmd --reload
systemctl [start|stop] firewalld
systemctl [enable|disable] firewalld
```

## 5° Instalar e configurar Fail2Ban para proteção SSH

---

```bash
sudo apt install -y fail2ban
```
Configurar Fail2Ban para proteção SSH
```bash
sudo nano /etc/fail2ban/jail.local
```
```text
[sshd]
enabled = true
port = ssh
logpath = %(sshd_log)s
maxretry = 3
bantime = 3600
```
Reiniciar Fail2Ban para aplicar a configuração
```bash
sudo systemctl restart fail2ban
```
```bash
fail2ban-client status
```

## 6° Criar um par de chaves SSH ed25519 para acesso sem senha

---

Gerar par de chaves (cliente)
```bash
ssh-keygen -t ed25519
```
Diretório das chaves
```bash
/home/user_name/.ssh/id_ed25519
```
Copiar chave para servidor remoto
```bash
ssh-copy-id username@remote_host
```
Acessar servidor remoto via SSH
```bash
ssh user_name@remote_IP
```
Desativar autenticação de senhas SSH
```bash
sudo nano /etc/ssh/sshd_config.d/01-hardenig.conf
```
Editar linha
```text
PermitRootLogin no
PasswordAuthentication no
```
Testar sintaxe do arquivo de configuração
```bash
sudo sshd -t
```
Reiniciar configuração de serviços
```bash
sudo systemctl reload ssh
```
Opcional
```bash
sudo systemctl daemon-reload
```

**Gerenciamento SSH**

Comandos rápidos (systemd / journalctl)

• Ver logs do serviço: `sudo journalctl -u ssh` (ou sshd)

• Acompanhar em tempo real: `sudo journalctl -fu ssh`

• Filtrar por período: `sudo journalctl -u ssh --since today` ou --since "1 hour ago"

Arquivos de log tradicionais

• Debian / Ubuntu: `sudo grep sshd /var/log/auth.log`

• RHEL / Rocky / Alma / CentOS: `sudo grep sshd /var/log/secure`

• Últimas linhas ao vivo: `sudo tail -n 200 -f /var/log/auth.log | grep sshd`

Filtros úteis para investigação

• Tentativas falhas: `sudo journalctl -u ssh | grep -i "Failed password"` (ou grep "Failed" /var/log/auth.log)

• Logins aceitos: `sudo journalctl -u ssh | grep -i "Accepted"`

• Resumo do último acesso por usuário: /var/log/lastlog

## 7° Atualizações de segurança automáticas Debian/Ubuntu

---

Debian/Ubuntu
```bash
sudo apt install -y unattended-upgrades
```
```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```
```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```
```bash
sudo systemctl status unattended-upgrades.service
```

RHEL/Oracle/Rocky Linux
```bash
dnf install -y dnf-automatic
```
```bash
vim /etc/dnf/automatic.conf
```
Alterar o tipo de atualização somente para segurança
```text
upgrade_type = security
```
```bash
systemctl enable dnf-automatic-install.timer
```
```bash
systemctl status dnf-automatic-install
```

## 8° Instalar Htop para monitorar processos e recursos do sistema

---

Debian/Ubuntu
```bash
sudo apt install -y htop
```

Oracle/Rocky Linux
```bash
dnf install epel-release
```
```bash
dnf install -y htop
```

## 9° Habilitar Painel de Gerenciamento Cockpit Debian/Rocky Linux

---

```bash
sudo apt install -y cockpit
```
```bash
sudo dnf install -y cockpit
```
```bash
sudo systemctl enable --now cockpit.socket
```
```bash
sudo systemctl start cockpit
```
https://cockpit-project.org/running

## 10° Gerenciar serviços (systemctl)

---

Os comandos centrais do systemd giram em torno de systemctl (serviços, unidades e targets), journalctl (logs) e systemd-analyze (diagnóstico de boot).

• `sudo systemctl start <servico>` — inicia o serviço agora.

• `sudo systemctl stop <servico>` — para o serviço.

• `sudo systemctl restart <servico>` — reinicia o serviço.

• `sudo systemctl reload <servico>` — recarrega a configuração sem derrubar conexões (quando suportado).

• `sudo systemctl reload-or-restart <servico>` — recarrega se possível; senão, reinicia.

• `systemctl status <servico>` — mostra estado atual, PID e últimas linhas de log.

---

Boot e bloqueio de units

• `sudo systemctl enable <servico>` — ativa no boot.

• `sudo systemctl enable --now <servico>` — ativa no boot e já inicia.

• `sudo systemctl disable <servico>` — remove do boot.

• `sudo systemctl mask <servico>` — bloqueia completamente qualquer início (manual ou automático).

• `sudo systemctl unmask <servico>` — remove o bloqueio.

• `sudo systemctl daemon-reload` — relê arquivos de unit após criar ou editar .service/.timer.

---

Inspeção e falhas

• `systemctl list-units --type=service` — lista serviços ativos.

• `systemctl list-units --type=service --all` — lista ativos e inativos.

• `systemctl --state=failed` — mostra units que falharam.

• `systemctl list-unit-files` — lista arquivos de unit e seus estados (enabled, disabled, masked).

• `systemctl cat <servico>` — exibe o conteúdo efetivo da unit (incluindo overrides).

• `systemctl edit <servico>` — cria um drop-in override sem mexer no arquivo original do pacote.

---

Logs (journalctl)

• `journalctl -u <servico>` — logs de um serviço específico.

• `journalctl -u <servico> -f` — acompanha logs em tempo real.

• `journalctl -u <servico> --since "1 hour ago"` — filtra por janela de tempo.

• `journalctl -b -1` — logs do boot atual.

• `journalctl -p err -xb` — erros relevantes do boot atual com explicação (quando disponível).

---

Targets, energia e diagnóstico

• `systemctl get-default / sudo systemctl set-default multi-user.target` — consulta ou altera o alvo padrão de boot.

• `sudo systemctl isolate rescue.target` — troca para modo de manutenção/resgate.

• `sudo systemctl reboot / sudo systemctl poweroff` — reinicia ou desliga via systemd.

• `systemd-analyze / systemd-analyze blame` — tempo total de boot e o que mais demorou para subir.

• `systemctl list-timers --all` — confere timers agendados (alternativa nativa ao cron).

## 11° Controles de acesso para as aplicações, processos e arquivos

---

**SELinux (Red Hat/Rocky)**

O SELinux (Security-Enhanced Linux) é um módulo de segurança integrado ao kernel do Linux que aplica controle de acesso mandatório (MAC) por meio de rótulos e políticas de "negação padrão". Na prática, ele limita o que processos, usuários e aplicativos podem fazer — mesmo que algo rode como root — indo além das permissões tradicionais (chmod / DAC).


Como ele funciona na prática

**• Rótulos (contextos de segurança):** Arquivos, portas, processos e soquetes recebem rótulos (vistos com ls -Z), geralmente no formato usuário:função:tipo:nível.

**• Políticas:** Regras definem quais tipos podem acessar quais alvos e com quais permissões (ex.: permitir que o servidor web leia apenas arquivos marcados para conteúdo HTTP).


Modos de operação:

**• Enforcing:** Bloqueia violações e registra logs (padrão recomendado em produção).

**• Permissive:** Não bloqueia, apenas registra negações (ótimo para diagnóstico).

**• Disabled:** Desligado (evite em ambientes que exigem reforço de segurança).

Comandos essenciais

• `getenforce / sestatus` — conferem o modo atual e o status geral.

• `setenforce 0 / setenforce 1` — alternam temporariamente entre permissive e enforcing.

• `restorecon -R <caminho>` — reaplica os rótulos padrão de arquivos/diretórios.

• `ausearch -m AVC` — busca negações registradas nos logs de auditoria.

• `semanage / setsebool` — ajustam políticas, portas e booleanos (em distribuições que usam esses utilitários).

Para configuração permanente em servidores Linux, o arquivo principal costuma ser `/etc/selinux/config` (e, ao reativar algo que estava desativado, vale usar o modo permissive e refazer rótulos antes de voltar ao enforcing para evitar falhas de boot). 

https://www.redhat.com/pt-br/topics/linux/what-is-selinux

---

**AppArmor (Debian/Ubuntu)**

O AppArmor é um módulo de segurança do kernel Linux que aplica controle de acesso obrigatório (MAC) por meio de perfis associados a programas, limitando o que cada aplicação pode ler, escrever, executar ou acessar na rede.
Ele funciona como uma camada extra além das permissões tradicionais do Unix (DAC) e é comum em distribuições como Ubuntu, Debian e SUSE (além de ser usado em isolamento de contêineres, como no Docker).


Como funciona na prática

**• Perfis em texto:** ficam em `/etc/apparmor.d/` e definem caminhos, capacidades, sockets e IPC permitidos.

Modos principais:

**• Enforce:** bloqueia ações fora do perfil.
   
**• Complain:** registra violações sem bloquear (ótimo para testar ou criar regras).
  
**• Baseado em caminhos:** ao contrário do SELinux (focado em rótulos/inodes), o AppArmor amarra regras principalmente a caminhos de arquivos, o que costuma facilitar a leitura inicial.


Comandos do dia a dia

• Ver status e perfis carregados: `sudo apparmor_status` (ou `sudo aa-status`)

• Colocar um perfil em modo de registro: `sudo aa-complain /caminho/do/binario`

• Ativar bloqueio: `sudo aa-enforce /caminho/do/binario`

• Recarregar um perfil após editar: `sudo apparmor_parser -r /etc/apparmor.d/nome.do.perfil`

• Acompanhar bloqueios nos logs: `sudo journalctl -fx -k --grep=apparmor`

https://debian-handbook.info/browse/pt-BR/stable/sect.apparmor.html

https://ubuntu.com/server/docs/how-to/security/apparmor
