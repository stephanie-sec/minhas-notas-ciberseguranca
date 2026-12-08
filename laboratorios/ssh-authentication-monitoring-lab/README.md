# Laboratório de Monitoramento de Autenticação SSH e Bloqueio Automatizado

## 1. Sobre o projeto

Este projeto consiste na construção de um laboratório prático de segurança defensiva, desenvolvido em ambiente virtualizado, com o objetivo de estudar o monitoramento de autenticações SSH, a identificação de falhas de acesso e o bloqueio automatizado de origens que excedem um limite configurado de tentativas malsucedidas.

A prática foi realizada utilizando Ubuntu Server, OpenSSH, Fail2ban e Nmap.

O laboratório permitiu explorar conceitos de administração Linux, serviços de rede, autenticação, análise de logs, monitoramento e resposta a eventos de segurança.

## 2. Objetivos

- Configurar um servidor Ubuntu em máquina virtual.
- Implementar acesso remoto utilizando SSH.
- Compreender o funcionamento do serviço OpenSSH.
- Realizar reconhecimento de portas e serviços com Nmap.
- Configurar o Fail2ban para monitorar falhas de autenticação.
- Analisar registros de acesso e eventos de segurança.
- Validar o bloqueio automatizado após tentativas malsucedidas.
- Executar a liberação manual de um endereço IP bloqueado.

## 3. Documentação do laboratório

- [Arquitetura do ambiente](arquitetura.md)
- [Implementação e configurações](implementação.md)
- [Resultados dos testes](resultado-dos-testes.md)

## 4. Ambiente utilizado

| Componente | Configuração |
|---|---|
| Sistema operacional | Ubuntu Server 24.04.5 LTS |
| Virtualização | Oracle VirtualBox |
| Acesso remoto | OpenSSH |
| Monitoramento e bloqueio | Fail2ban |
| Reconhecimento de serviços | Nmap 7.94 |
| Rede virtual | NAT |
| Endereço IP do servidor | 10.0.2.15 |
| Porta SSH | TCP 22 |

## 5. Ferramentas e tecnologias

**Ubuntu Server:** sistema operacional utilizado para hospedar o laboratório.

**OpenSSH:** serviço responsável por permitir conexões remotas seguras por meio do protocolo SSH.

**Fail2ban:** ferramenta de proteção que monitora registros de autenticação e aplica bloqueios temporários quando os critérios configurados são atingidos.

**Nmap:** ferramenta utilizada para reconhecimento de portas abertas e identificação de serviços de rede.

**VirtualBox:** plataforma de virtualização utilizada para manter o ambiente de testes isolado do sistema principal.

## 6. Configuração do Fail2ban

Foi criada uma configuração específica para monitorar o serviço SSH.

Parâmetros utilizados:

| Parâmetro | Valor |
|---|---|
| Jail | sshd |
| maxretry | 3 |
| findtime | 600 segundos |
| bantime | 600 segundos |

A configuração determina que três falhas de autenticação dentro de uma janela de dez minutos acionam um bloqueio temporário de dez minutos.

## 7. Reconhecimento com Nmap

Foi realizado inicialmente um reconhecimento local utilizando:

```bash
nmap localhost
```

Resultado observado:

- Host ativo: 127.0.0.1
- Porta TCP 22: aberta
- Serviço identificado: SSH
- 999 portas TCP fechadas
- Tempo de execução: aproximadamente 0,08 segundo.

Em seguida, foi utilizada a detecção de versão:

```bash
nmap -sV -p 22 localhost
```

Resultado observado:

- Porta: 22/tcp
- Estado: open
- Serviço: SSH
- Software identificado: OpenSSH 9.6p1
- Protocolo: SSH 2.0
- Tempo de execução: aproximadamente 0,33 segundo.

## 8. Teste controlado de autenticação

Para validar a configuração de proteção, foram realizadas tentativas controladas de autenticação utilizando uma conta de testes separada da conta administrativa do laboratório.

Após três falhas de autenticação contabilizadas pelo Fail2ban, o mecanismo aplicou automaticamente um bloqueio temporário ao endereço de origem 10.0.2.2.

Resultado observado:

| Indicador | Resultado |
|---|---:|
| Falhas totais contabilizadas | 3 |
| Bloqueios totais | 1 |
| Bloqueios ativos após o teste | 1 |
| Endereço bloqueado | 10.0.2.2 |

O teste demonstrou o funcionamento do mecanismo de detecção e contenção de tentativas malsucedidas de autenticação.

## 9. Recuperação do acesso

Após a confirmação do bloqueio, foi realizada a liberação manual do endereço IP por meio do comando:

```bash
sudo fail2ban-client set sshd unbanip 10.0.2.2
```

O comando retornou `1`, indicando que a operação foi executada.

A consulta posterior ao estado da jail confirmou:

- Currently failed: 0
- Total failed: 3
- Currently banned: 0
- Total banned: 1
- Banned IP list: vazia.

## 10. Análise e limitações do ambiente

O laboratório utilizou a configuração de rede NAT do VirtualBox.

Nesse cenário, o servidor Ubuntu identificou as conexões originadas do Windows pelo endereço 10.0.2.2.

Consequentemente, diferentes conexões realizadas pelo computador hospedeiro foram apresentadas ao servidor com o mesmo endereço de origem.

Essa característica limita a distinção entre diferentes clientes no ambiente atual e representa um aspecto importante a considerar em uma implementação mais próxima de uma infraestrutura real.

O teste foi realizado exclusivamente em ambiente virtual próprio, com finalidade educacional e defensiva.

## 11. Conhecimentos desenvolvidos

Durante a implementação, foram praticados:

- Administração básica de servidores Linux.
- Navegação e execução de comandos no terminal.
- Gerenciamento de serviços com systemd.
- Configuração de acesso remoto SSH.
- Reconhecimento de portas e serviços com Nmap.
- Monitoramento de autenticações.
- Interpretação de registros com journalctl.
- Configuração e gerenciamento de jails do Fail2ban.
- Detecção e contenção de falhas de autenticação.
- Recuperação de acesso após bloqueio.

## 12. Próximas etapas

Com a primeira fase do laboratório concluída, as próximas etapas incluem:

- Aprofundar a análise de registros de segurança.
- Explorar melhorias na arquitetura de rede do laboratório.
- Estudar ferramentas de monitoramento e centralização de logs.
- Desenvolver novas práticas de detecção e resposta a eventos de segurança.

## 13. Considerações finais

Este laboratório representa uma etapa prática do meu processo de formação em cibersegurança.

O desenvolvimento permitiu relacionar conceitos estudados em redes e segurança da informação com a administração de um servidor Linux e a implementação de mecanismos de proteção.

O foco foi compreender o funcionamento dos serviços, interpretar eventos de autenticação e validar, na prática, uma resposta automatizada a falhas de acesso.

**Status:** Primeira fase concluída.

**Autoria:** Stephanie V. Freitas  
**Data:** Dezembro de 2026.
