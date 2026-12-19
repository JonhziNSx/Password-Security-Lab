# Auditoria de Segurança de Senhas com Kali Linux e Medusa

## Sobre o projeto

Projeto desenvolvido para o desafio da DIO, com o objetivo de estudar técnicas de auditoria de senhas em ambiente controlado.

Foram utilizados Kali Linux, Medusa, Metasploitable 2 e DVWA.

## Ambiente de laboratório

- VirtualBox
- Kali Linux: 192.168.56.10
- Metasploitable 2: 192.168.56.20
- Rede interna: LAB-CYBER
- Medusa: versão 2.3
- Nmap para reconhecimento

## Reconhecimento

Comando utilizado:

\`\`\`bash
nmap -sV -p 21,80,139,445 192.168.56.20
\`\`\`

Serviços identificados:
- FTP: porta 21 (vsftpd 2.3.4)
- HTTP: porta 80 (Apache)
- SMB: portas 139 e 445 (Samba)

### Captura de tela

![Resultado do reconhecimento com Nmap](images/nmap-reconhecimento.png)

## 1. Auditoria FTP

Foi criado o usuário de laboratório `labftp` e utilizada uma wordlist simples.

Comando:

\`\`\`bash
medusa -h 192.168.56.20 -u labftp -P ftp-wordlist.txt -M ftp -t 1
\`\`\`

Resultado: a Medusa identificou uma combinação válida de usuário e senha. O acesso também foi validado manualmente.

Detalhes: `ftp-anotacoes.txt`.

## 2. Auditoria Web - DVWA

Configuração:
- Nível de segurança: Low
- Módulo: Brute Force
- Método HTTP: GET
- Campos: username, password e Login

As credenciais `admin/password` foram validadas manualmente.

Foi analisada a necessidade de uma sessão autenticada para acessar o formulário. A tentativa independente com curl foi redirecionada para a página de login.

**Limitação:** a automação do formulário com Medusa não foi concluída. O cenário foi documentado com base na análise do formulário e na validação manual.

Detalhes: `dvwa-anotacoes.txt`.

## 3. Auditoria SMB

Enumeração de usuários:

\`\`\`bash
enum4linux -U 192.168.56.20
\`\`\`

Foram identificadas 34 contas sem autenticação.

Enumeração de compartilhamentos:

\`\`\`bash
smbclient -L //192.168.56.20 -U msfadmin
\`\`\`

Compartilhamentos identificados:
- print$
- tmp
- opt
- IPC$
- ADMIN$
- msfadmin

### Password Spraying

Foram criadas duas contas de teste: `labsmb1` e `labsmb2`.

Comando utilizado:

\`\`\`bash
medusa -h 192.168.56.20 -U smb-users.txt -P smb-passwords.txt -M smbnt -t 1
\`\`\`

Resultado: autenticação bem-sucedida nas duas contas de laboratório.

Detalhes: `smb-anotacoes.txt`.

## Medidas de mitigação

- Utilizar senhas fortes, exclusivas e não reutilizadas.
- Implementar autenticação multifator.
- Limitar tentativas de autenticação.
- Monitorar falhas de login.
- Desabilitar enumeração anônima desnecessária.
- Restringir portas SMB por firewall.
- Desabilitar SMBv1.
- Manter sistemas e serviços atualizados.
- Aplicar o princípio do menor privilégio.

## Aprendizados

O projeto permitiu praticar reconhecimento de serviços com Nmap, auditoria de autenticação com Medusa, enumeração de usuários e Password Spraying.

Também demonstrou a importância do gerenciamento de sessões em aplicações web e das medidas preventivas contra tentativas automatizadas.

## Aviso

Projeto exclusivamente educacional, realizado em ambiente virtual isolado e autorizado. Não utilize essas técnicas contra sistemas sem autorização.
