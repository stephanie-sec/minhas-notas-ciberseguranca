# Arquitetura — Laboratório de Monitoramento de Autenticação SSH

## 1. Visão geral

Este documento descreve a arquitetura do Laboratório de Monitoramento de Autenticação SSH, um ambiente controlado desenvolvido para estudar acesso remoto, registros de autenticação e bloqueio automatizado após falhas consecutivas de login.

## 2. Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema operacional hospedeiro | Windows 11 |
| Virtualização | Oracle VirtualBox |
| Sistema operacional da máquina virtual | Ubuntu Server 24.04.5 LTS |
| Serviço SSH | OpenSSH 9.6p1 |
| Monitoramento e bloqueio | Fail2ban |
| Verificação de rede | Nmap 7.94SVN |
| Modo de rede | NAT |
| Endereço IP da máquina virtual | 10.0.2.15 |
| Porta SSH | 22 |

## 3. Arquitetura de rede

A máquina virtual Ubuntu Server utiliza o modo de rede NAT do VirtualBox.

O acesso SSH a partir do Windows é realizado por meio de uma regra de redirecionamento de portas:

| Configuração | Valor |
|---|---|
| IP do hospedeiro | 127.0.0.1 |
| Porta do hospedeiro | 2222 |
| IP da máquina virtual | 10.0.2.15 |
| Porta da máquina virtual | 22 |
| Protocolo | TCP |

A conexão é iniciada pelo PowerShell do Windows:

```bash
ssh -p 2222 analyst@127.0.0.1
```

Essa conexão permite acessar o terminal do Ubuntu Server remotamente.

## 4. Componentes de segurança

### OpenSSH

Disponibiliza acesso remoto criptografado ao Ubuntu Server por meio do protocolo SSH.

### Fail2ban

Monitora eventos de autenticação relacionados ao serviço SSH.

Configuração aplicada:

- Máximo de tentativas malsucedidas: 3
- Janela de monitoramento: 10 minutos
- Duração do bloqueio: 10 minutos

### Nmap

Utilizado para verificar o serviço SSH localmente e identificar a porta aberta.

## 5. Fluxo de monitoramento de autenticação

1. Um usuário tenta realizar uma autenticação via SSH.
2. O OpenSSH processa a solicitação de autenticação.
3. Os eventos de autenticação são registrados no diário de logs do sistema.
4. O Fail2ban monitora os eventos relacionados ao SSH.
5. Ao atingir o limite de falhas configurado, o Fail2ban aplica um bloqueio temporário ao endereço IP de origem.

## 6. Escopo do laboratório

O ambiente foi desenvolvido para testes controlados em uma máquina virtual.

O endereço de origem observado, `10.0.2.2`, pertence ao contexto da rede NAT do VirtualBox. Ele não deve ser interpretado como o endereço público de um invasor.

O laboratório demonstra o monitoramento de autenticações e a resposta automatizada a falhas consecutivas em um ambiente de aprendizagem isolado.
