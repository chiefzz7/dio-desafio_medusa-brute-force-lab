# 01 — Reconhecimento do Ambiente

## Objetivo

Realizar o reconhecimento inicial da máquina Metasploitable 2 utilizando o Nmap, identificando portas abertas e os serviços disponíveis no laboratório.

## Ambiente

- **Sistema de auditoria:** Kali Linux
- **Sistema de destino:** Metasploitable 2
- **IP do destino:** `192.168.56.102`
- **Ferramenta:** Nmap 7.99

## Comando utilizado

```bash
nmap -p 20,21,22,445 192.168.56.102
```

## Resultados

| Porta | Protocolo | Estado | Serviço |
|---|---|---|---|
| 20 | TCP | Closed | FTP-data |
| 21 | TCP | Open | FTP |
| 22 | TCP | Open | SSH |
| 445 | TCP | Open | Microsoft-DS (SMB) |

## Análise técnica

O reconhecimento identificou três serviços acessíveis através das portas TCP 21, 22 e 445.

- **FTP (21):** serviço de transferência de arquivos. Será utilizado no experimento de autenticação.
- **SSH (22):** serviço de acesso remoto seguro.
- **SMB (445):** serviço de compartilhamento de arquivos e recursos de rede.

A porta 20/TCP foi identificada como fechada.

A identificação das portas abertas demonstra que existem serviços disponíveis para investigação nas próximas etapas.

## Evidência

![Resultado do reconhecimento com Nmap](../images/01-reconhecimento.png)

## Conclusão

O reconhecimento inicial foi realizado com sucesso. Foram identificados os serviços FTP, SSH e SMB, que serão considerados durante o desenvolvimento dos experimentos de segurança deste laboratório.