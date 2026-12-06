# Análise de Incidente: Detecção de Trojan no Cache do Opera GX

**Data:** 05/12/2026  
**Sistema operacional:** Windows 11 Home  
**Navegador envolvido:** Opera GX  
**Ferramenta de segurança:** Microsoft Defender Antivirus  
**Classificação:** Investigação de detecção de malware  
**Status:** Ameaças colocadas em quarentena; verificações complementares concluídas.

---

## 1. Objetivo da investigação

Investigar duas detecções de malware realizadas pelo Microsoft Defender em arquivos temporários do cache do Opera GX.

Os objetivos foram:

- Identificar as ameaças detectadas e seus respectivos arquivos.
- Verificar se o Microsoft Defender conseguiu neutralizá-las.
- Investigar possíveis atividades relacionadas no histórico de navegação.
- Verificar possíveis sinais de execução, persistência ou comprometimento do Windows.
- Realizar procedimentos de contenção e limpeza.
- Avaliar as condições para voltar a utilizar o navegador.

## 2. Identificação das ameaças

O Microsoft Defender identificou duas ocorrências da mesma ameaça:

**Detecção:** `Trojan:Python/RemoteShellExec.Z!MTB`

**Threat ID:** `2147981084`

**Classificação:** Trojan  
**Gravidade:** Grave  
**Origem da detecção:** Proteção em Tempo Real  
**Processo associado:** `opera.exe`

### Arquivos detectados

**Primeira ocorrência — 18:25**

```text
%LOCALAPPDATA%\Opera Software\Opera GX Stable\Default\Cache\Cache_Data\f_013b7f
```

**Segunda ocorrência — 20:11**

```text
%LOCALAPPDATA%\Opera Software\Opera GX Stable\Default\Cache\Cache_Data\f_013c95
```

Os dois objetos estavam localizados no diretório de cache do navegador.

A localização no cache não identifica, por si só, qual site ou recurso forneceu o conteúdo.

## 3. Análise dos eventos do Microsoft Defender

Foram consultados os eventos 1116 e 1117 do log:

`Microsoft-Windows-Windows Defender/Operational`

### Evento 1116 — Detecção

Registra a identificação de uma ameaça pelo Microsoft Defender.

Foram encontrados dois eventos correspondentes às ocorrências investigadas.

### Evento 1117 — Ação de proteção

Registra a ação executada pelo Defender após a detecção.

Nas duas ocorrências, os resultados indicaram:

- Ação executada: Quarentena.
- Código de erro: `0x00000000`.
- Resultado da operação: sucesso.
- `ActionSuccess = True`.
- `IsActive = False`.
- `DidThreatExecute = False`.
- `ThreatStatusErrorCode = 0`.
- `Additional Actions = No additional actions required`.

Também foram identificados:

- `Execution Name = Suspenso`.
- `Pre Execution Status = 0`.
- `Post Clean Status = 0`.

**Interpretação:** os registros são compatíveis com a interceptação da ameaça e sua colocação bem-sucedida em quarentena. O campo `DidThreatExecute = False` é uma evidência favorável de que o Defender não identificou execução da ameaça.

Isso não equivale a uma prova forense absoluta de que nenhum código tenha sido executado.

## 4. Investigação do histórico de navegação

Como os arquivos estavam no cache do Opera GX, foi investigado o histórico de navegação para identificar possíveis correlações temporais.

O banco de dados utilizado foi:

```text
%APPDATA%\Opera Software\Opera GX Stable\Default\History
```

Foi criada uma cópia de trabalho para análise, preservando o arquivo original.

A consulta foi realizada no DB Browser for SQLite, relacionando registros de visitas e horários.

### Descoberta relevante

Foram encontradas duas visitas à página inicial do MITRE ATT&CK:

| Horário | Atividade |
|---|---|
| 18:25:19 | Acesso a `https://attack.mitre.org/` |
| 18:25:22 | Primeira detecção do Defender |
| 20:11:20 | Acesso a `https://attack.mitre.org/` |
| 20:11:25 | Segunda detecção do Defender |

A usuária informou que acessou apenas a página inicial, sem navegar por técnicas ou links específicos.

As detecções ocorreram poucos segundos após os acessos.

### Interpretação

A proximidade temporal sugere uma possível relação entre o carregamento da página e as detecções.

Uma hipótese é que algum recurso carregado automaticamente pela página, como script, biblioteca ou conteúdo de terceiros, tenha sido identificado pelo Defender.

Entretanto, o histórico de navegação não registra necessariamente a URL de cada recurso armazenado no cache.

Portanto, não foi possível confirmar que o MITRE ATT&CK tenha sido a origem do conteúdo detectado.

Também permanece possível a hipótese de falso positivo.

**Conclusão desta etapa:** foi identificada uma correlação temporal relevante, mas a origem exata dos arquivos permanece indeterminada.

## 5. Verificações complementares no Windows

Após a contenção, foram realizadas verificações para procurar possíveis sinais de comprometimento do sistema.

### 5.1 Firewall

Foi verificado o estado do Firewall do Windows.

**Resultado:** ativo nos perfis examinados.

### 5.2 Conexões e portas

Foram verificadas portas e serviços em escuta, incluindo:

- 22 — SSH.
- 3389 — Área de Trabalho Remota.
- 5900 — VNC.
- 135 — RPC.
- 139 e 445 — NetBIOS/SMB.
- 7680 — Delivery Optimization.
- Portas dinâmicas RPC.

Não foram identificadas portas 22, 3389 ou 5900 em escuta.

As demais portas observadas eram compatíveis com serviços do Windows e softwares instalados. A presença de uma porta, isoladamente, não caracteriza comprometimento.

### 5.3 SMB

Foram consultadas as configurações do protocolo SMB.

| Configuração | Resultado |
|---|---|
| SMB1 | Desativado |
| SMB2 | Ativado |
| Assinatura obrigatória | Desativada |

A assinatura obrigatória do SMB estava desativada. Esse resultado foi registrado como configuração de segurança a avaliar, mas não constitui evidência de infecção.

### 5.4 Inicialização automática

Foram examinados programas configurados para iniciar com o Windows.

Foram encontrados itens associados a softwares conhecidos e instalados, incluindo OneDrive, Opera GX, Notion, Proton, EA, Edge e componentes de segurança do Windows.

Não foi identificado, nessa verificação, um item claramente desconhecido ou suspeito relacionado à detecção.

### 5.5 Tarefas agendadas

Foram verificadas tarefas agendadas, incluindo componentes ASUS, Npcap e Windows.

Um executável relacionado ao pacote `MicrosoftWindows.Client.CBS` foi localizado e sua assinatura digital Microsoft foi validada.

Não foi identificada evidência suficiente para associar essas tarefas à ameaça investigada.

### 5.6 Auditoria de criação de processos

Foi consultado o log de segurança do Windows em busca de eventos 4688, relacionados à criação de processos.

Não foram encontrados registros correspondentes no intervalo investigado.

Essa ausência não comprova que nenhum processo tenha sido criado: a auditoria pode não estar habilitada ou os eventos podem não estar disponíveis.

## 6. Contenção e limpeza

Após a investigação inicial, foram realizados os seguintes procedimentos:

1. As ameaças foram mantidas em quarentena pelo Microsoft Defender.
2. Nenhum arquivo foi restaurado ou autorizado.
3. Os itens foram removidos do Histórico de Proteção após a contenção.
4. O Opera GX foi fechado.
5. O computador foi reiniciado.
6. O diretório de cache foi limpo.

Diretório analisado:

```text
%LOCALAPPDATA%\Opera Software\Opera GX Stable\Default\Cache\Cache_Data
```

A limpeza foi realizada com o navegador fechado, removendo o conteúdo do diretório de cache.

Em seguida, foi verificado que o diretório estava vazio.

O perfil completo do navegador não foi removido.

## 7. Verificação final do Microsoft Defender

Foram conferidos os principais estados de proteção:

| Verificação | Resultado |
|---|---|
| Antivírus habilitado | Sim |
| Proteção em tempo real | Ativa |
| Atualizações de inteligência | Atualizadas após verificação |
| Verificação rápida | Realizada no mesmo dia |
| Verificação completa | Registro de verificação no mesmo dia |
| Novas detecções após reinicialização | Não observadas |

O computador foi reiniciado e, após as verificações, não foram observadas novas detecções relacionadas ao incidente.

## 8. Conclusão técnica

A investigação identificou duas detecções de `Trojan:Python/RemoteShellExec.Z!MTB` em arquivos temporários do cache do Opera GX.

O Microsoft Defender registrou ações de quarentena bem-sucedidas nas duas ocorrências, sem indicar execução da ameaça nos registros consultados.

A análise do histórico de navegação revelou uma correlação temporal entre os acessos à página inicial do MITRE ATT&CK e as detecções.

Entretanto, não foi possível identificar conclusivamente a origem dos arquivos nem determinar se houve falso positivo.

As verificações complementares não encontraram sinais evidentes de persistência ou comprometimento do Windows nos itens examinados.

Após a quarentena, limpeza do cache, atualização das definições e reinicialização, não foram observadas novas detecções.

**Status final:** incidente contido, com investigação complementar concluída e origem ainda não determinada.

## 9. Aprendizados técnicos

Durante a investigação, foram praticadas atividades relacionadas a:

- Análise de eventos do Windows Defender.
- Interpretação de eventos 1116 e 1117.
- Consulta de logs com PowerShell e `Get-WinEvent`.
- Extração de campos de eventos XML.
- Análise de banco de dados SQLite.
- Correlação temporal entre eventos e histórico de navegação.
- Verificação de processos, portas e serviços.
- Inspeção de configurações SMB.
- Verificação de inicialização automática e tarefas agendadas.
- Procedimentos de contenção e limpeza.
- Diferenciação entre evidência, hipótese e conclusão.

## 10. Limitações da investigação

Não foram obtidos:

- Hashes dos arquivos detectados.
- Conteúdo integral dos objetos em quarentena.
- URL exata de origem dos arquivos.
- Identificação do recurso específico que acionou a detecção.
- Evidência conclusiva de falso positivo ou comprometimento externo.

Por isso, a investigação não atribui responsabilidade a um site específico e não declara o sistema comprovadamente livre de qualquer comprometimento.

---

**Natureza do registro:** estudo de caso prático de análise de incidente, investigação de alertas e resposta inicial a malware.

**Privacidade:** caminhos pessoais foram substituídos por variáveis de ambiente do Windows. Identificadores de usuário, dispositivo e credenciais não fazem parte desta documentação.
