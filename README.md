
# Auditoria de Segurança de Senhas com Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio da DIO. O objetivo foi montar um laboratório para testar técnicas de auditoria de senhas e entender como funcionam as tentativas de acesso a serviços.

Utilizei Kali Linux, Metasploitable 2, DVWA e a ferramenta Medusa. Todos os testes foram realizados em um ambiente virtual isolado.

## Ambiente utilizado

- VirtualBox
- Kali Linux: 192.168.56.10
- Metasploitable 2: 192.168.56.20
- Rede interna: LAB-CYBER
- Medusa 2.3
- Nmap
- enum4linux
- smbclient

## Reconhecimento com Nmap

Comecei identificando os serviços disponíveis na máquina Metasploitable 2.

Comando utilizado:

```bash
nmap -sV -p 21,80,139,445 192.168.56.20
```

Foram encontrados os seguintes serviços:

- FTP na porta 21, utilizando vsftpd 2.3.4
- HTTP na porta 80, utilizando Apache
- SMB nas portas 139 e 445, utilizando Samba

### Resultado do Nmap

![Resultado do reconhecimento com Nmap](images/nmap-reconhecimento.png)

## 1. Teste de autenticação FTP

Para o primeiro teste, criei um usuário chamado `labftp` na máquina de laboratório e preparei uma pequena lista de senhas.

Utilizei o comando:

```bash
medusa -h 192.168.56.20 -u labftp -P ftp-wordlist.txt -M ftp -t 1
```

A Medusa encontrou uma combinação válida de usuário e senha. Depois, fiz um teste manual para confirmar que o acesso funcionava.

As anotações estão no arquivo `ftp-anotacoes.txt`.

## 2. Teste no DVWA

Acessei o DVWA para analisar o formulário de login do módulo Brute Force.

O ambiente estava configurado com nível de segurança Low. Consegui validar manualmente as credenciais de teste `admin/password`.

Também analisei os campos enviados pelo formulário e o funcionamento da sessão.

Não consegui concluir a automação do teste com a Medusa, pois o acesso ao formulário dependia de uma sessão autenticada. A tentativa feita com curl foi redirecionada para a página de login.

Por isso, documentei essa etapa com os testes manuais e a análise realizada.

Mais detalhes estão em `dvwa-anotacoes.txt`.

## 3. Testes no SMB

Comecei utilizando o enum4linux para identificar usuários disponíveis no servidor.

Comando:

```bash
enum4linux -U 192.168.56.20
```

Foram identificadas 34 contas sem autenticação.

Depois, utilizei o smbclient para listar os compartilhamentos disponíveis:

```bash
smbclient -L //192.168.56.20 -U msfadmin
```

Foram encontrados os compartilhamentos print$, tmp, opt, IPC$, ADMIN$ e msfadmin.

### Password Spraying

Para testar o Password Spraying, criei duas contas específicas para o laboratório:

- labsmb1
- labsmb2

As duas contas foram configuradas com a mesma senha de teste.

Em seguida, executei:

```bash
medusa -h 192.168.56.20 -U smb-users.txt -P smb-passwords.txt -M smbnt -t 1
```

A Medusa identificou acesso válido nas duas contas.

A senha utilizada foi omitida do arquivo público por segurança. As anotações estão em `smb-anotacoes.txt`.

## O que aprendi

Durante o projeto, pratiquei o reconhecimento de serviços com Nmap, a enumeração de usuários com enum4linux e os testes de autenticação utilizando Medusa.

Também entendi melhor a diferença entre brute force e Password Spraying e como o gerenciamento de sessões pode influenciar os testes em aplicações web.

## Como evitar esse tipo de ataque

- Utilizar senhas fortes e diferentes para cada serviço.
- Ativar autenticação em dois fatores sempre que possível.
- Limitar tentativas de login.
- Monitorar tentativas de acesso que falharam.
- Desabilitar recursos de enumeração desnecessários.
- Restringir o acesso às portas SMB.
- Manter os sistemas e serviços atualizados.
- Conceder somente as permissões necessárias para cada usuário.

## Observação

Este projeto foi realizado exclusivamente para fins de estudo, em um ambiente virtual isolado. Os testes não devem ser realizados em sistemas de terceiros sem autorização.
