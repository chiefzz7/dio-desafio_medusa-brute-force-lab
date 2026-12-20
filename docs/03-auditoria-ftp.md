# 03 — Preparação da Auditoria FTP

## Objetivo

Investigar o serviço FTP disponível no Metasploitable 2 e preparar wordlists para um exercício controlado de auditoria de autenticação utilizando o Medusa.

## Ambiente

- Sistema de auditoria: Kali Linux
- Sistema de destino: Metasploitable 2
- IP do destino: `192.168.56.102`
- Serviço: FTP
- Servidor: vsFTPd 2.3.4

## 1. Verificação do serviço FTP

Foi estabelecida uma conexão utilizando o cliente FTP do Kali Linux.

O servidor apresentou o banner:

`220 (vsFTPd 2.3.4)`

Durante a interação, o servidor solicitou usuário e senha. Uma tentativa de autenticação não foi aceita, retornando `530 Login incorrect`.

A conexão foi encerrada corretamente.

## 2. Preparação das wordlists

Foram criados dois arquivos de texto para representar conjuntos de usuários e senhas fictícias:

- `users.txt`: contém cinco entradas.
- `passwords.txt`: contém seis entradas.

Os arquivos foram organizados para que cada valor ocupasse uma linha individual.

## 3. Evidências

### Banner FTP

![Banner FTP](../images/04-ftp-banner.png)

### Wordlists

![Wordlists](../images/05-wordlists.png)

## 4. Conclusão

A conexão FTP foi estabelecida e o mecanismo de autenticação foi observado. As wordlists foram preparadas e verificadas.

A preparação do ambiente está concluída. Os testes automatizados de autenticação ainda não foram executados.
