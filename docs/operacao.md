# Operação

## Cockpit

O Cockpit é o painel web do Fedora Server. Ele permite observar recursos do host, serviços systemd, armazenamento e atualizações do sistema.

## Estado dos containers

```bash
sudo systemctl status adguard navidrome uptimekuma --no-pager
sudo podman ps
sudo podman stats --no-stream
```

## Logs

```bash
sudo journalctl -u adguard -f
sudo journalctl -u navidrome -f
sudo journalctl -u uptimekuma -f
```

Para sair do acompanhamento contínuo, pressione `Ctrl+C`.

## Atualizações

As atualizações do Fedora podem ser consultadas e aplicadas pelo Cockpit. Os containers são geridos por Quadlet e systemd; após alterações em arquivos Quadlet, recarregue a configuração systemd e reinicie a unidade correspondente.

```bash
sudo systemctl daemon-reload
sudo systemctl restart navidrome
```

## Diagnóstico rápido

```bash
df -h
free -h
lsblk -f
sudo podman stats --no-stream
```
