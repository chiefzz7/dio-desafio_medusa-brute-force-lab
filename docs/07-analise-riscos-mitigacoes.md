# Etapa 07 — Análise de riscos e mitigações

## 1. Objetivo

Consolidar os resultados obtidos durante o laboratório de auditoria de segurança, identificar os principais riscos encontrados e apresentar recomendações para reduzir a exposição dos serviços analisados.

## 2. Ambiente analisado

- Máquina de auditoria: Kali Linux.
- Máquina alvo: Metasploitable 2.
- Endereço IP: `192.168.56.102`.
- Serviços analisados: FTP, SMB e HTTP.
- Ferramentas: Nmap, Medusa, smbclient, curl e Firefox Developer Tools.

## 3. Achados de segurança

### 3.1. Credenciais fracas no FTP

**Evidência:** durante o experimento com Medusa, foi identificada uma combinação válida de autenticação FTP.

**Risco:** credenciais fracas podem permitir acesso não autorizado ao serviço, possibilitando exposição ou manipulação de arquivos conforme as permissões da conta.

**Severidade estimada:** Alta.

**Mitigações:**
- Exigir senhas fortes e exclusivas.
- Desabilitar contas desnecessárias.
- Restringir o acesso ao serviço por firewall.
- Monitorar tentativas repetidas de autenticação.
- Preferir SFTP ou FTPS em ambientes reais.

### 3.2. Acesso anônimo ao SMB

**Evidência:** o comando `smbclient` permitiu enumerar compartilhamentos e acessar o diretório `tmp` sem autenticação.

**Risco:** usuários não autenticados podem visualizar informações disponibilizadas pelo compartilhamento, dependendo das permissões configuradas.

**Severidade estimada:** Média.

**Mitigações:**
- Desabilitar acesso anônimo quando não for necessário.
- Revisar permissões dos compartilhamentos.
- Restringir o acesso às redes e usuários autorizados.
- Monitorar acessos aos compartilhamentos.
- Remover arquivos desnecessários de diretórios compartilhados.

### 3.3. Reutilização de credenciais entre serviços

**Evidência:** uma credencial identificada durante a auditoria FTP também foi aceita pelo SMB, com resultado `ADMIN$ - Access Allowed`.

**Risco:** o comprometimento de uma conta em determinado serviço pode facilitar o acesso a outros serviços e ampliar o impacto de um incidente.

**Severidade estimada:** Crítica.

**Mitigações:**
- Utilizar credenciais diferentes para cada serviço.
- Aplicar o princípio do menor privilégio.
- Evitar contas compartilhadas entre serviços.
- Implementar autenticação multifator quando disponível.
- Monitorar autenticações e acessos administrativos.

### 3.4. Testes de autenticação no DVWA

**Evidência:** foram realizadas requisições de autenticação com credenciais inválidas e válidas. O comportamento observado diferenciou os resultados pelos redirecionamentos HTTP.

- Credenciais inválidas: redirecionamento para `login.php`.
- Credenciais válidas: redirecionamento para `index.php`.

O nível de segurança do DVWA permaneceu em `HIGH` durante os testes com curl.

**Observação:** o experimento demonstrou o comportamento do formulário, mas não comprovou uma vulnerabilidade de força bruta na aplicação.

**Recomendações:**
- Implementar limitação de tentativas de autenticação.
- Monitorar tentativas repetidas de login.
- Aplicar controles de sessão adequados.
- Utilizar mensagens de erro que não revelem informações desnecessárias.
- Manter a aplicação e suas dependências atualizadas.

## 4. Recomendações gerais

As seguintes medidas devem ser consideradas para melhorar a segurança do ambiente:

1. Atualizar serviços e sistemas operacionais desatualizados.
2. Desabilitar serviços e compartilhamentos desnecessários.
3. Aplicar políticas de senhas fortes.
4. Evitar reutilização de credenciais.
5. Restringir serviços por firewall e segmentação de rede.
6. Aplicar o princípio do menor privilégio.
7. Monitorar eventos de autenticação e atividades suspeitas.
8. Realizar auditorias periódicas de segurança.

## 5. Conclusão

O laboratório demonstrou, por meio de testes controlados, como configurações inadequadas de autenticação e compartilhamento podem aumentar os riscos de segurança em uma infraestrutura.

Os principais problemas identificados foram a utilização de credenciais fracas, a reutilização de credenciais entre serviços e a permissão de acesso anônimo a compartilhamentos SMB.

A atividade também demonstrou a importância do reconhecimento de serviços, da validação de autenticação e da análise das evidências para identificar riscos e propor medidas corretivas.

Todos os testes foram realizados em um ambiente virtual isolado, utilizando o Metasploitable 2 como máquina alvo.
