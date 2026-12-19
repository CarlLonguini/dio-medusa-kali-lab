# Laboratório de Auditoria de Autenticação com Kali Linux e Medusa

![Status](https://img.shields.io/badge/status-laborat%C3%B3rio%20a%20executar-yellow) ![Escopo](https://img.shields.io/badge/escopo-rede%20isolada-blue)

## Sobre o projeto

Projeto de estudo para o desafio da DIO **Criando um Ataque Brute Force de Senhas com Medusa e Kali Linux**. O objetivo é compreender riscos de autenticação e testar controles de segurança em um laboratório próprio e isolado, utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA.

> **Estado honesto:** os comandos abaixo são um roteiro reproduzível. **Nenhum resultado de execução ou evidência experimental foi produzido ou validado ainda.** Preencha `docs/resultados.md` após executar o laboratório.

## Objetivos

- Entender tentativas de autenticação por dicionário e *password spraying*.
- Montar um laboratório com VMs isoladas.
- Observar diferenças entre serviços FTP, HTTP/DVWA e SMB.
- Registrar logs, erros de autenticação, resultados e ações de mitigação.
- Construir documentação para portfólio sem expor dados reais.

## Arquitetura

```text
Computador hospedeiro
└── VirtualBox — somente rede Host-Only (ou rede Interna sem acesso ao host)
    ├── Kali Linux (auditor)          IP de exemplo: 192.168.56.10
    └── Metasploitable 2 (alvo)     IP de exemplo: 192.168.56.20
        ├── FTP 21/tcp
        ├── HTTP 80/tcp — DVWA (se disponível)
        └── SMB 139/445/tcp
```

Os IPs são **apenas exemplos**. Descubra os IPs reais com `ip -4 addr`. A configuração *Host-Only* e a configuração *Internal Network* são modos diferentes do VirtualBox: ambas podem isolar as VMs da rede externa, mas *Host-Only* também permite comunicação com o host.

### Requisitos

- VirtualBox
- Máquina virtual oficial do Kali Linux
- Metasploitable 2, intencionalmente vulnerável (mantenha-a isolada)
- Medusa instalado no Kali
- Opcional: navegador, `nmap`, `curl`, `smbclient`

### Preparação e verificação

1. Baixe imagens das fontes oficiais. Crie ou importe as duas máquinas virtuais.
2. Desligue as VMs e selecione **Adaptador 1: Host-Only** em ambas, na mesma rede virtual. Desative interfaces adicionais em modo **Bridge** e **NAT** antes de ligar o Metasploitable.
3. Inicie as VMs e descubra seus endereços.
4. No Kali, após instalar o Medusa por uma conexão temporária de atualização **sem o Metasploitable conectado**, volte ao ambiente isolado.
5. Teste somente o endereço do Metasploitable.

```bash
ip -4 addr
ping -c 3 192.168.56.20
nmap -sV -p 21,80,139,445 192.168.56.20
medusa -d
```

> O resultado de `nmap` não indica automaticamente vulnerabilidade; mostra portas e serviços detectados. Não escaneie máquinas ou redes que não façam parte do laboratório.

## Cenário 1 — FTP: tentativas com lista curta

**Hipótese:** contas protegidas por senhas fracas podem permitir autenticação após poucas tentativas.

A lista `wordlists/senhas-demo.txt` contém apenas senhas fictícias de laboratório. Use uma conta expressamente criada/autorizada no alvo, identificada no exemplo como `usuario_lab`.

```bash
medusa -h 192.168.56.20 -u usuario_lab -P wordlists/senhas-demo.txt -M ftp -t 1 -f
```

**O que registrar:** disponibilidade da porta 21, versões de serviços, total de tentativas, sinais de bloqueio/limitação, sucesso ou falha de login e medidas corretivas. Não publique senhas válidas descobertas nem logs com dados sensíveis.

## Cenário 2 — DVWA: autenticação web

**Hipótese:** uma aplicação web deliberadamente vulnerável pode aceitar muitas tentativas sem controles apropriados.

1. Confirme se o DVWA está instalado e acessível apenas no laboratório (a instalação varia conforme a imagem).
2. Acesse a página de demonstração e identifique as diferenças entre os níveis de segurança apresentados pelo DVWA.
3. Com conta de teste, realize um número **pequeno e controlado** de tentativas manuais, registrando o comportamento da aplicação (falha, sucesso, mensagens de erro e eventual bloqueio).
4. Compare com a mitigação: bloqueio progressivo, MFA, rate limiting e registro de eventos.

**Nota sobre o Medusa:** módulos HTTP genéricos não garantem compatibilidade com tokens CSRF, sessões e o formulário específico do DVWA. Evite apresentar um comando genérico como se tivesse sido validado no DVWA; confirme o endpoint, os parâmetros e a sessão em sua própria instância antes de documentar qualquer automação.

## Cenário 3 — SMB: password spraying controlado

**Hipótese:** reutilizar uma senha fraca para várias contas torna a autenticação vulnerável a *password spraying*.

Crie contas de teste próprias no laboratório e liste apenas esses usuários em `wordlists/usuarios-demo.txt`. Execute uma tentativa por usuário com **uma** senha fictícia:

```bash
medusa -h 192.168.56.20 -U wordlists/usuarios-demo.txt -p 'SenhaLaboratorio2026!' -M smbnt -t 1
```

**Importante:** esse exemplo depende da versão/protocolo SMB habilitado no alvo e do módulo `smbnt` da versão instalada. Confirme os módulos via `medusa -d` e a ajuda via `medusa -M smbnt -q`. Metasploitable 2 não contém necessariamente as contas fictícias indicadas: **crie-as antes de executar**, se o exercício de SMB for realizado. Limite tentativas para não gerar bloqueios desnecessários.

## Matriz de comparação

| Cenário | O que pode ser observado | Mitigação prioritária |
|---|---|---|
| FTP | Aceitação de senhas fracas; ausência de limites | Desabilitar FTP legado, usar SFTP/FTPS conforme necessidade, senhas fortes e limites |
| DVWA | Tentativas repetidas e erros de autenticação | MFA, atrasos progressivos, limitação de taxa, mensagens genéricas |
| SMB | Uma senha testada contra várias contas de laboratório | Senhas únicas, MFA onde aplicável, política de bloqueio, monitoramento |

## Evidências e resultados

Preencha `docs/resultados.md` depois dos testes reais. Coloque em `images/` apenas capturas de tela **reais**, com nomes consistentes e dados pessoais ocultados. Não fabrique resultados.

## Cuidados éticos

Este repositório documenta um exercício educacional. Execute apenas em VMs de sua propriedade, sem acesso externo e sem credenciais reais. Mantenha Metasploitable e DVWA isolados; não encaminhe portas e não publique os serviços na internet.

## Referências

- [Material do desafio DIO (PDF)](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Kali Linux](https://www.kali.org/)
- [Medusa — Kali Tools](https://www.kali.org/tools/medusa/)
- [Medusa — documentação do projeto](https://jmk-foofus.github.io/medusa/medusa.html)
- [DVWA](https://github.com/digininja/DVWA)
- [Nmap](https://nmap.org/book/man.html)

## Aprendizados e próximos passos

Este laboratório foi desenhado para mostrar como ferramentas de auditoria identificam riscos de autenticação e como controles defensivos reduzem ataques automatizados. Os próximos passos são concluir as execuções, registrar evidências, aplicar controles e repetir os testes para comparar os resultados.
