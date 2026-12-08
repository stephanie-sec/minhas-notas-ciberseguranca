# Resultados dos Testes — Laboratório de Monitoramento de Autenticação SSH

## 1. Objetivo

Registrar os resultados obtidos durante a validação do serviço SSH, da identificação de portas com Nmap e do monitoramento de falhas de autenticação com Fail2ban.

Os testes foram realizados em ambiente virtualizado e controlado.

## 2. Verificação do serviço SSH

Foi executado o comando:

```bash
nmap localhost
```

**Resultado observado:**

- Host identificado como ativo;
- Porta TCP 22 identificada como aberta;
- Serviço SSH disponível;
- 999 portas TCP identificadas como fechadas;
- Tempo aproximado de execução: 0,08 segundo.

Em seguida, foi executado:

```bash
nmap -sV -p 22 localhost
```

**Resultado observado:**

- Porta: 22/tcp;
- Estado: open;
- Serviço: SSH;
- Versão identificada: OpenSSH 9.6p1 Ubuntu;
- Protocolo SSH: versão 2.0;
- Tempo aproximado de execução: 0,33 segundo.

## 3. Verificação do Fail2ban

O serviço foi consultado com:

```bash
sudo fail2ban-client status
```

O resultado confirmou:
- Uma proteção ativa (jail);
- Proteção associada ao serviço SSH.

A consulta específica foi realizada com:

```bash
sudo fail2ban-client status sshd
```

Os parâmetros configurados foram confirmados:

| Parâmetro | Resultado |
|---|---:|
| Máximo de falhas (`maxretry`) | 3 |
| Janela de observação (`findtime`) | 600 segundos |
| Duração do bloqueio (`bantime`) | 600 segundos |

## 4. Teste controlado de autenticação

Foram realizadas tentativas controladas de autenticação com credenciais incorretas utilizando a conta de teste `labuser`.

O Fail2ban identificou as falhas e aplicou um bloqueio temporário ao endereço de origem `10.0.2.2`.

**Resultado observado antes do desbloqueio:**

| Indicador | Resultado |
|---|---:|
| Falhas totais registradas | 3 |
| Endereços atualmente bloqueados | 1 |
| Bloqueios totais registrados | 1 |
| Endereço bloqueado | 10.0.2.2 |

Esse resultado confirmou o funcionamento do mecanismo de monitoramento e bloqueio automatizado.

## 5. Desbloqueio e validação final

Após a confirmação do bloqueio, foi executado:

```bash
sudo fail2ban-client set sshd unbanip 10.0.2.2
```

O comando retornou `1`, indicando que o desbloqueio foi realizado.

A consulta posterior ao estado do Fail2ban apresentou:

| Indicador | Resultado |
|---|---:|
| Falhas atualmente contabilizadas | 0 |
| Falhas totais registradas | 3 |
| Endereços atualmente bloqueados | 0 |
| Bloqueios totais registrados | 1 |
| Lista de IPs bloqueados | Vazia |

O resultado confirmou que o endereço foi removido da lista de bloqueio, mantendo o registro histórico de um bloqueio aplicado.

## 6. Conclusão

Os testes demonstraram que:

- O serviço SSH estava ativo e acessível;
- O Nmap identificou corretamente a porta SSH aberta;
- O Fail2ban reconheceu as falhas de autenticação;
- O limite de três falhas foi aplicado;
- Um bloqueio temporário foi registrado;
- O desbloqueio manual foi executado com sucesso.

O laboratório permitiu praticar administração Linux, análise de registros, configuração de serviços e validação de controles defensivos.

## 7. Limitações

Os testes foram realizados em uma máquina virtual utilizando rede NAT.

O endereço `10.0.2.2` corresponde ao contexto de rede do VirtualBox e não representa um endereço público de origem.

A verificação com `nmap localhost` analisou a interface de loopback do próprio servidor, não uma varredura externa da rede.

Os resultados demonstram o funcionamento do mecanismo no ambiente de laboratório, não uma avaliação de segurança de uma infraestrutura de produção.
