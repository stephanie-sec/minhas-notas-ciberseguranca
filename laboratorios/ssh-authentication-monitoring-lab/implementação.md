# Implementação — Laboratório de Monitoramento de Autenticação SSH

## 1. Preparação do ambiente

O laboratório foi desenvolvido utilizando uma máquina virtual Ubuntu Server 24.04.5 LTS, executada no Oracle VirtualBox.

A máquina virtual foi configurada com:
- 2 GB de memória RAM;
- 2 processadores virtuais;
- Disco virtual de 25 GB;
- Adaptador de rede em modo NAT.

O acesso remoto foi configurado por meio do redirecionamento da porta 2222 do Windows para a porta 22 do Ubuntu Server.

## 2. Configuração do serviço SSH

O OpenSSH foi utilizado para disponibilizar acesso remoto ao servidor.

A instalação e a verificação do serviço foram realizadas com:

```bash
sudo apt install openssh-server -y
```

Verificação do estado do serviço:

```bash
sudo systemctl status ssh
```

Validação da configuração do servidor SSH:

```bash
sudo sshd -t
```

O serviço foi confirmado como ativo e funcional.

## 3. Instalação e verificação do Nmap

O Nmap foi instalado para verificar as portas e identificar os serviços disponíveis no ambiente.

Instalação:

```bash
sudo apt install nmap -y
```

Verificação das portas locais:

```bash
nmap localhost
```

Identificação da versão do serviço SSH:

```bash
nmap -sV -p 22 localhost
```

O resultado identificou a porta TCP 22 como aberta e o serviço OpenSSH 9.6p1.

## 4. Instalação e configuração do Fail2ban

O Fail2ban foi instalado para monitorar falhas de autenticação e aplicar bloqueios temporários automaticamente.

Instalação:

```bash
sudo apt install fail2ban -y
```

Foi criado o arquivo de configuração:

`/etc/fail2ban/jail.d/sshd.local`

Configuração aplicada:

```ini
[sshd]
enabled = true
maxretry = 3
findtime = 10m
bantime = 10m
```

Os parâmetros foram definidos da seguinte forma:

| Parâmetro | Função | Valor |
|---|---|---|
| enabled | Ativa a proteção do serviço SSH | true |
| maxretry | Número máximo de falhas permitidas | 3 |
| findtime | Janela de observação das falhas | 600 segundos |
| bantime | Duração do bloqueio | 600 segundos |

## 5. Validação da configuração

A sintaxe da configuração foi verificada com:

```bash
sudo fail2ban-client -t
```

O estado geral do Fail2ban foi consultado com:

```bash
sudo fail2ban-client status
```

O estado específico da proteção SSH foi consultado com:

```bash
sudo fail2ban-client status sshd
```

Também foram consultados os parâmetros ativos:

```bash
sudo fail2ban-client get sshd maxretry
sudo fail2ban-client get sshd findtime
sudo fail2ban-client get sshd bantime
```

Os valores retornados confirmaram a aplicação dos parâmetros configurados.

## 6. Teste controlado de autenticação

Foi utilizada uma conta de teste separada, denominada `labuser`, para validar o monitoramento de falhas de autenticação.

A partir do Windows PowerShell, foi estabelecida uma conexão SSH com o servidor e realizadas tentativas controladas de autenticação com credenciais incorretas.

O objetivo foi verificar se o Fail2ban identificaria as falhas e aplicaria o bloqueio conforme a política configurada.

Por enquanto, teste ainda não envolveu a execução de uma ferramenta de força bruta.

## 7. Consulta aos registros

Os registros do serviço SSH foram consultados por meio do comando:

```bash
sudo journalctl -u ssh --since "2026-12-08 19:00:00" --no-pager
```

A consulta permitiu observar eventos de autenticação bem-sucedida e malsucedida.

O estado do Fail2ban foi utilizado para confirmar a contagem de falhas e os bloqueios aplicados.

## 8. Desbloqueio manual

Após a validação do bloqueio, foi executado o comando:

```bash
sudo fail2ban-client set sshd unbanip 10.0.2.2
```

O retorno `1` confirmou a execução do desbloqueio.

Uma nova consulta ao estado da proteção SSH confirmou que não havia endereços IP bloqueados naquele momento.
