# bycoders-dast

Padrão para executar testes dinâmicos de segurança (DAST) com o [OWASP ZAP](https://www.zaproxy.org/) no GitHub Actions.

> **Status:** em construção. Por enquanto, este repositório tem apenas a documentação. O workflow reutilizável ainda será adicionado.

## O que é o DAST

DAST (*Dynamic Application Security Testing*) é o teste de segurança feito com a aplicação **em execução**. Uma ferramenta acessa o sistema de fora para dentro, como um atacante faria, e analisa como ele responde.

Ele complementa a análise estática (SAST), sem substituí-la:

| | SAST | DAST |
|---|---|---|
| O que analisa | O código-fonte | A aplicação rodando |
| Depende da linguagem | Sim | Não |
| Exemplo do que encontra | Trecho de código inseguro | Cabeçalho de segurança ausente na resposta |

## Por que ele é útil

- Encontra problemas que só aparecem com a aplicação no ar, como falhas de configuração do servidor.
- Funciona com qualquer linguagem ou framework, porque testa as respostas HTTP.
- Roda de forma automática e recorrente, sem depender de alguém lembrar.
- Gera um relatório que serve como evidência em auditorias.
- Usa uma ferramenta gratuita e de código aberto.

## O que ele verifica

**Scan passivo:** navega pela aplicação e só observa as respostas, sem enviar ataques.

- Cabeçalhos de segurança ausentes (CSP, HSTS, proteção contra clickjacking)
- Cookies sem `HttpOnly`, `Secure` ou `SameSite`
- Versões do servidor ou da linguagem expostas
- Mensagens de erro que revelam informação interna
- Formulários sem token anti-CSRF

**Scan ativo:** envia ataques simulados.

- SQL Injection
- Cross-Site Scripting (XSS)
- Acesso indevido a arquivos (*path traversal*)
- Injeção de comandos

### O que ele não cobre bem

- Regras de negócio e permissões, como um usuário acessar os dados de outro.
- Páginas com login, se a autenticação não for configurada.
- Rotas que o ZAP não consegue descobrir. Em APIs, é preciso informar a especificação OpenAPI.

Um relatório sem alertas não significa que a aplicação está livre de falhas.

## Como é executado

1. O GitHub Actions inicia o ZAP em um container Docker, com a imagem oficial.
2. O ZAP recebe o endereço de um ambiente de teste ou a especificação da API.
3. Ele navega pelos links, ou lê a especificação, e monta a lista de páginas e rotas.
4. Analisa as respostas e, no scan ativo, também envia os ataques.
5. Gera um relatório com os alertas por risco: High, Medium, Low e Informational.
6. A equipe analisa os alertas, descarta os falsos positivos e corrige os problemas reais.

| Tipo de scan | Indicado para | Quando rodar |
|---|---|---|
| Baseline (passivo) | Sites e aplicações web | A cada pull request ou deploy no ambiente de teste |
| Full (ativo) | Sites e aplicações web | Periodicamente, por exemplo uma vez por semana |
| API (ativo por padrão) | APIs com especificação OpenAPI | Periodicamente, por exemplo uma vez por semana |

### Experimentar localmente

Com o Docker instalado, rode um scan passivo, trocando o endereço pelo do seu ambiente de teste:

```bash
docker run --rm -t ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t https://staging.example.com
```

O resultado aparece no terminal.

## Cuidados

- **Teste somente sistemas que você tem autorização para testar.**
- **Nunca rode o scan ativo em produção.** Ele pode alterar dados e deixar o sistema indisponível.
- Exclua do scan as rotas com efeito externo, como pagamento, reembolso e envio de e-mail.
- O scan passivo também acessa páginas. Se uma rota `GET` dispara alguma ação, exclua-a também.
- Não publique relatórios: eles podem revelar falhas ainda não corrigidas.

## Contribuição

Este repositório é público. Não inclua em commits, issues ou pull requests:

- endereços de ambientes reais
- nomes de clientes ou de projetos
- relatórios de scan
- senhas, tokens ou qualquer outra credencial

Use sempre exemplos fictícios, como `https://staging.example.com`.

## Referências

- [Documentação do OWASP ZAP](https://www.zaproxy.org/docs/)
- [Scans do ZAP em Docker](https://www.zaproxy.org/docs/docker/about/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
