# Manual de Instalação e Operação — Technet Monitor

**Consultoria Technet** · Manual do Technet Monitor

Este manual cobre a instalação de um servidor Technet Monitor novo, a
ativação da licença, a atualização de versão e a operação do dia a dia.

---

## 1. O que é o Technet Monitor

O Technet Monitor é o sistema de monitoramento da Consultoria Technet para
provedores de internet. Ele coleta dos equipamentos da rede (concentradores
PPPoE, OLTs, roteadores de borda, CGNAT) e entrega topologia viva, sessões
PPPoE, sinal óptico por cliente, BGP, rastreio CGNAT, alertas no WhatsApp,
dashboards e a documentação automática da rede.

Cada cliente roda o seu próprio servidor Monitor, licenciado e atualizado
pela Central da Consultoria Technet.

## 2. Requisitos

- **Servidor:** Debian 12 (recomendado), 2 vCPUs e 4 GB de RAM para redes
  pequenas; 4 vCPUs e 8 GB ou mais para redes maiores. O sistema é leve:
  o crescimento de equipamentos pede apenas mais CPU e memória.
- **Rede:** o servidor Monitor precisa alcançar os equipamentos por SNMP
  (UDP 161) e, conforme o modelo, SSH ou Telnet para coleta detalhada.
- **Acesso:** um usuário com sudo no servidor para a instalação.
- **Licença:** chave de licença ativa emitida pela Consultoria Technet.

## 3. Como obter o pacote

O Technet Monitor é um produto licenciado. O pacote de instalação é
liberado pela Consultoria Technet após o contato e a ativação da licença:

1. Fale com a Consultoria Technet pelo WhatsApp **(11) 96255-4601**.
2. A licença é ativada na Central e o pacote da versão vigente é liberado
   para o seu servidor.
3. A instalação é acompanhada pela Consultoria Technet.

## 4. Instalação nova

Com o pacote liberado no servidor (arquivo `pacote-technet-monitor.zip`):

```bash
sudo apt update && sudo apt install -y python3 python3-venv unzip
mkdir -p /tmp/technet-monitor && cd /tmp/technet-monitor
unzip -o /caminho/pacote-technet-monitor.zip
sudo bash instalar.sh
```

O instalador cria o ambiente em `/opt/technet-monitor`, o banco de dados em
`/var/lib/technet-monitor/monitor.db`, as chaves em
`/etc/technet-monitor/` e os serviços systemd:

- `technet-monitor` — a interface web
- `technet-monitor-coletor` — a coleta dos equipamentos

Ao final, acesse o endereço do servidor na porta do Monitor e faça o
primeiro login com o usuário administrador informado na instalação. Troque
a senha no primeiro acesso.

## 5. Ativação da licença

1. No Monitor, abra a área de licença e informe a **chave de licença**
   emitida pela Consultoria Technet.
2. O Monitor valida a chave com a Central e passa a sincronizar a licença,
   os usuários e as atualizações automaticamente.
3. Sem chave válida há uma tolerância de 3 dias; depois disso o uso é
   bloqueado (a coleta continua) até a regularização.

## 6. Primeiros cadastros

1. Cadastre os **grupos** (por exemplo, por cidade ou POP).
2. Cadastre os **equipamentos** com IP, comunidade SNMP e acesso SSH/Telnet
   quando o modelo exigir coleta detalhada.
3. Aguarde o primeiro ciclo de coleta (poucos minutos) e confira a
   topologia, o PPPoE e as ONUs.
4. Configure as **regras de alerta** e o webhook do WhatsApp, se contratado.
5. Abra a **Documentação**: ela é gerada automaticamente da coleta.

## 7. Atualização de versão

As atualizações são distribuídas pela Central da Consultoria Technet para
licenças ativas:

- **Automática (padrão):** a Central envia a nova versão ao servidor do
  cliente, valida a saúde do sistema após a troca e volta atrás sozinha
  (rollback) se algo falhar.
- **Manual:** com o pacote liberado no servidor, rode
  `sudo bash atualizar-monitor.sh /caminho/pacote-technet-monitor.zip`.
  O atualizador valida o pacote antes de tocar na instalação e confirma a
  versão final.

Nunca baixe pacotes de fontes não oficiais: versões fora do canal da
Consultoria Technet não são suportadas.

## 8. Operação

- **Serviços:** `systemctl status technet-monitor technet-monitor-coletor`
- **Reiniciar a coleta:** `systemctl restart technet-monitor-coletor`
- **Logs:** `journalctl -u technet-monitor -u technet-monitor-coletor -f`
- **Banco de dados:** `/var/lib/technet-monitor/monitor.db` — inclua no
  backup do servidor junto com `/etc/technet-monitor/`.
- **Usuários:** gerencie em Configurações → Usuários. Usuários comuns não
  editam equipamentos nem veem configurações sensíveis.

## 9. Segurança

- Troque as senhas padrão e use senhas fortes nos equipamentos e no Monitor.
- Restrinja o acesso à porta do Monitor (VPN ou firewall) quando possível.
- Mantenha o servidor atualizado (`apt update && apt upgrade`).
- A chave de licença identifica o seu servidor: não a compartilhe.

## 10. Solução de problemas

- **Equipamento não coleta:** confira IP, comunidade SNMP e se o servidor
  Monitor alcança o equipamento (ping/SNMP). Modelos com coleta detalhada
  exigem SSH/Telnet liberado.
- **Tela lenta:** verifique CPU/memória do servidor e o tamanho do banco;
  o Monitor mantém as telas leves mesmo com muitos equipamentos — lentidão
  persistente costuma ser servidor subdimensionado.
- **Licença bloqueada:** regularize a fatura na área Financeiro do Monitor
  ou fale com a Consultoria Technet; o desbloqueio é automático após a
  confirmação do pagamento.
- **Suporte:** pelo botão de suporte dentro do próprio Monitor ou pelo
  WhatsApp (11) 96255-4601.

---

© Consultoria Technet. Manual do Technet Monitor — distribuição a clientes
e interessados autorizados.
