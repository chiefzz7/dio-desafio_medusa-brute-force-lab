# 02 — Identificação de Versões e Sistema Operacional

## Objetivo

Identificar as versões dos serviços disponíveis no Metasploitable 2 e obter uma estimativa do sistema operacional utilizando o Nmap.

## Ambiente

- **Sistema de auditoria:** Kali Linux
- **Sistema de destino:** Metasploitable 2
- **IP do destino:** `192.168.56.102`
- **Ferramenta:** Nmap 7.99

## 1. Identificação de versões

### Comando utilizado

```bash
nmap -sV -p 21,22,445 192.168.56.102
```

### Resultados

| Porta | Serviço | Versão |
|---|---|---|
| 21/TCP | FTP | vsftpd 2.3.4 |
| 22/TCP | SSH | OpenSSH 4.7p1 Debian 8ubuntu1 |
| 445/TCP | SMB | Samba smbd 3.X - 4.X |

### Análise

A identificação revelou versões antigas de serviços de rede.

O FTP utiliza vsftpd 2.3.4, enquanto o SSH utiliza OpenSSH 4.7p1. O serviço SMB foi identificado como Samba, porém o Nmap não conseguiu determinar sua versão exata.

Essas informações serão utilizadas para contextualizar os próximos experimentos.

## 2. Identificação do sistema operacional

### Comando utilizado

```bash
nmap -O 192.168.56.102
```

### Resultados

- **Tipo de dispositivo:** General Purpose.
- **Sistema operacional estimado:** Linux 2.6.X.
- **Faixa estimada:** Linux 2.6.9 até 2.6.33.
- **Distância de rede:** 1 salto.

### Análise

O Nmap identificou características compatíveis com um sistema Linux baseado no kernel 2.6.

Essa identificação é uma estimativa baseada nas respostas de rede da máquina, não uma confirmação definitiva da versão instalada.

## 3. Superfície de exposição identificada

A varredura também revelou outras portas abertas:

| Porta | Serviço |
|---|---|
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 | HTTP |
| 111 | RPCbind |
| 139 | NetBIOS |
| 3306 | MySQL |
| 5432 | PostgreSQL |
| 5900 | VNC |

Além dessas, foram identificados outros serviços nas portas 512, 513, 514, 1099, 1524, 2049, 2121, 6000, 6667, 8009 e 8180.

## 4. Evidências

### Identificação de versões

![Identificação de versões](../images/02-identificacao-versoes.png)

### Identificação do sistema operacional

![Identificação do sistema operacional](../images/03-identificacao-sistema.png)

## 5. Conclusão

A identificação de versões permitiu conhecer melhor os serviços disponíveis no Metasploitable 2.

Foram identificados FTP, SSH e SMB, além de diversas outras portas abertas.

O reconhecimento evidencia a importância de manter serviços atualizados, reduzir a exposição desnecessária de portas e aplicar controles adequados de autenticação e acesso.
