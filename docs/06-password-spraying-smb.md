# Etapa 06 — Auditoria de autenticação SMB

## Objetivo

Analisar a exposição do serviço SMB no Metasploitable 2, verificar o acesso anônimo aos compartilhamentos e realizar uma validação controlada de autenticação utilizando o Medusa.

## Ambiente

- Máquina atacante: Kali Linux
- Máquina alvo: Metasploitable 2
- Endereço IP: `192.168.56.102`
- Serviço: SMB
- Servidor: Samba 3.0.20-Debian
- Ferramentas: smbclient e Medusa 2.3

## 1. Enumeração de compartilhamentos

Comando utilizado:

```bash
smbclient -L //192.168.56.102 -N
```

O servidor permitiu enumeração anônima e revelou os seguintes compartilhamentos:

| Compartilhamento | Tipo |
|---|---|
| print$ | Disk |
| tmp | Disk |
| opt | Disk |
| IPC$ | IPC |
| ADMIN$ | IPC |

Também foram identificados:

- Servidor: `METASPLOITABLE`
- Workgroup: `WORKGROUP`
- Login anônimo: permitido.

## 2. Verificação de acesso anônimo

Comando utilizado:

```bash
smbclient //192.168.56.102/tmp -N
```

O acesso foi realizado com sucesso, sem fornecimento de usuário ou senha.

A listagem do diretório confirmou a possibilidade de leitura do conteúdo do compartilhamento `tmp`.

Esse comportamento demonstra exposição de informações por meio de acesso SMB não autenticado.

## 3. Validação de autenticação com Medusa

Foi realizada uma tentativa controlada utilizando uma credencial previamente identificada durante a auditoria FTP.

Comando utilizado:

```bash
medusa -h 192.168.56.102 -u msfadmin -p [REDACTED] -M smbnt
```

### Resultado

O Medusa retornou:

```text
ACCOUNT FOUND: [smbnt]
Host: 192.168.56.102
User: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

O resultado confirmou que a credencial utilizada era válida e possuía acesso administrativo ao compartilhamento `ADMIN$`.

**Observação:** este procedimento foi uma validação de credencial única, não uma execução completa de password spraying.

## 4. Análise de segurança

Foram identificados dois problemas principais:

- **Acesso anônimo:** o servidor permite enumeração e leitura de um compartilhamento sem autenticação.
- **Credenciais reutilizadas:** uma credencial identificada no serviço FTP também permitiu acesso administrativo ao SMB.

Essas condições aumentam a superfície de ataque e podem facilitar o comprometimento de outros serviços.

## 5. Recomendações

- Desabilitar acesso anônimo quando não for necessário.
- Restringir compartilhamentos SMB por usuário e grupo.
- Remover permissões administrativas desnecessárias.
- Utilizar senhas fortes e exclusivas para cada serviço.
- Evitar reutilização de credenciais.
- Restringir portas SMB (139 e 445) por firewall.
- Monitorar tentativas de autenticação e acessos a compartilhamentos.
- Atualizar versões antigas do Samba.

## 6. Evidências

![Enumeração dos compartilhamentos](../images/12-smb-enumeration.png)      

![Acesso anônimo ao compartilhamento- tmp](../images/13-smb-anonymous-acces.png)      

![Autenticação SMB com acesso administrativo confirmado](../images/14-medusa-smb-success.png)    

## Conclusão

O experimento demonstrou que o servidor Metasploitable 2 apresenta configurações inseguras de SMB, permitindo acesso anônimo a compartilhamentos e autenticação administrativa com uma credencial reutilizada.

A atividade reforçou a importância do controle de acesso, da proteção de credenciais e da segmentação de serviços em ambientes de rede.
