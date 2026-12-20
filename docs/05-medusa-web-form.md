# Etapa 05 — Auditoria FTP com Medusa

## Objetivo

Realizar um teste controlado de autenticação no serviço FTP do Metasploitable 2 utilizando o Medusa e listas pequenas de usuários e senhas.

## Ambiente

- Máquina atacante: Kali Linux
- Máquina alvo: Metasploitable 2
- IP do alvo: `192.168.56.102`
- Serviço: FTP
- Servidor: vsFTPd 2.3.4
- Ferramenta: Medusa 2.3

## Metodologia

Foram utilizadas duas wordlists locais:

- `users.txt`: 5 nomes de usuário.
- `passwords.txt`: 6 senhas de teste.

Comando executado:

```bash
medusa -h 192.168.56.102 -U ~/users.txt -P ~/passwords.txt -M ftp -t 2
```

O parâmetro `-t 2` limitou a execução a duas tarefas simultâneas.

## Resultado

O Medusa identificou uma combinação válida de autenticação FTP.

```text
ACCOUNT FOUND: [ftp]
Host: 192.168.56.102
User: msfadmin
[SUCCESS]
```

Foram identificadas 30 combinações possíveis (5 usuários × 6 senhas), com uma combinação válida encontrada.

A senha não é reproduzida neste documento.

## Análise de segurança

O experimento demonstrou que credenciais fracas ou previsíveis podem permitir acesso não autorizado a serviços FTP.

Principais riscos:

- Acesso indevido a arquivos e diretórios.
- Exposição de informações armazenadas no servidor.
- Possibilidade de utilização da conta comprometida para outras atividades.

## Recomendações

- Utilizar senhas fortes e exclusivas.
- Desabilitar contas e serviços desnecessários.
- Restringir o acesso ao FTP por firewall.
- Preferir SFTP ou FTPS em ambientes reais.
- Monitorar tentativas repetidas de autenticação.
- Aplicar políticas de bloqueio e controle de acesso.

## Evidências

- ![Credencial Encontrada](../images/11-medusa-ftp-success.png)

## Conclusão

O teste demonstrou, em ambiente isolado de laboratório, o funcionamento do Medusa na auditoria de autenticação FTP.

A identificação de uma credencial válida evidencia a importância de políticas de senhas fortes, restrição de serviços e monitoramento de autenticação.
