# 04 — Análise de autenticação no DVWA

## 1. Objetivo

Analisar o funcionamento do formulário de autenticação do Damn Vulnerable Web Application (DVWA), identificando os parâmetros HTTP enviados e as diferenças entre uma tentativa de login válida e inválida.

## 2. Ambiente

- Sistema de testes: Kali Linux
- Aplicação vulnerável: DVWA
- Endereço: `http://192.168.56.102/dvwa/`
- Ferramenta de análise: Firefox Developer Tools (Network)

## 3. Análise da requisição HTTP

Durante a inspeção do formulário, foi identificada uma requisição com as seguintes características:

| Campo | Valor |
|---|---|
| Método HTTP | POST |
| Endpoint | `/dvwa/login.php` |
| Porta | 80 |
| Content-Type | application/x-www-form-urlencoded |
| Parâmetro de usuário | `username` |
| Parâmetro de senha | `password` |
| Parâmetro do botão | `Login` |

Payload observado:

```text
username=admin
password=admin
Login=Login
```

## 4. Comparação dos resultados

Foram realizadas duas tentativas manuais de autenticação:

| Critério | Login inválido | Login válido |
|---|---|---|
| Usuário | admin | admin |
| Senha | admin | password |
| Método | POST | POST |
| Status HTTP | 302 | 302 |
| Location | login.php | index.php |
| Resultado | Falha | Sucesso |

O servidor utiliza redirecionamentos HTTP 302 nos dois cenários. O destino do redirecionamento permite distinguir os resultados observados.

## 5. Evidências

### Tentativa inválida

![Login inválido](../images/08-dvwa-login-invalido.png)

### Tentativa válida

![Login válido](../images/09-dvwa-login-valido.png)

## 6. Conclusão

A análise permitiu identificar o endpoint de autenticação, o método HTTP utilizado e os parâmetros enviados pelo formulário.

Também foi possível observar que as respostas HTTP apresentam comportamentos diferentes conforme o resultado da autenticação.

Essas informações servirão de base para o próximo experimento controlado com o Medusa, utilizando exclusivamente o ambiente vulnerável do laboratório.

**Observação:** os testes foram realizados em ambiente local e controlado.
