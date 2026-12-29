# bycoders-dast

Workflow padrão para executar testes dinâmicos de segurança (DAST) com o [OWASP ZAP](https://www.zaproxy.org/) no GitHub Actions.

> Este repositório oferece o **scan passivo**, que é igual para qualquer tecnologia. Os scans ativo e de API dependem das rotas e dos cuidados de cada aplicação, por isso ficam no repositório de cada projeto.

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

## Como usar no seu projeto

Crie o arquivo `.github/workflows/dast.yml` no repositório do projeto:

```yaml
name: DAST

on:
  schedule:
    - cron: "0 6 * * 1" # segunda-feira, 06:00 UTC
  workflow_dispatch:

permissions:
  contents: read

jobs:
  passivo:
    uses: ByCodersTec/bycoders-dast/.github/workflows/zap-passivo.yml@<SHA do commit>
    with:
      alvo: https://staging.example.com
      host-permitido: staging.example.com
      rotas-excluidas: |
        ^https://staging\.example\.com/pagamento.*$
        ^https://staging\.example\.com/sair.*$
```

Troque `<SHA do commit>` pelo SHA completo de um commit da `main` deste repositório. Não use `main` nem uma tag: com o SHA, o código só muda quando o projeto decidir atualizar.

O agendamento e a execução manual só funcionam com o arquivo na branch padrão do projeto. A organização do projeto também precisa permitir workflows reutilizáveis públicos.

| Parâmetro | Obrigatório | Padrão | Descrição |
|---|---|---|---|
| `alvo` | Sim | | URL do ambiente de teste. Precisa ser acessível pela internet, exceto com `script-ambiente` |
| `host-permitido` | Sim | | Único host que pode ser testado. Se for diferente do host do alvo, nada é executado |
| `rotas-excluidas` | Não | nenhuma | Rotas que não podem ser acessadas. Uma regex por linha, para a **URL completa** |
| `arquivo-regras` | Não | nenhum | Caminho do arquivo de regras no projeto, como `.zap/rules.tsv` |
| `script-ambiente` | Não | nenhum | Caminho do script do projeto que sobe um ambiente temporário. Veja abaixo |
| `minutos-spider` | Não | `3` | Tempo máximo de navegação, de 1 a 20 minutos |
| `nome-artefato` | Não | `zap-passivo` | Nome do artefato. Use nomes diferentes se chamar o workflow mais de uma vez |

### Projeto sem ambiente de teste

Se o projeto não tem um ambiente acessível pela internet, ele pode subir a aplicação dentro do próprio job. Informe em `script-ambiente` um script do seu repositório:

```yaml
    with:
      alvo: http://localhost:8080
      host-permitido: localhost
      script-ambiente: .zap/setup-env.sh
```

O workflow baixa o projeto, executa o script com `bash` e só então roda o scan. Ele não conhece a tecnologia usada, então o script é responsável por:

- instalar o que a aplicação precisa, como linguagem, ferramentas e dependências;
- subir a aplicação em segundo plano, por exemplo com `docker compose up -d`;
- terminar com erro se algo falhar, para o scan não rodar em uma aplicação quebrada;
- usar credenciais fictícias e bloquear chamadas a serviços reais.

O limite para o script é de 20 minutos. O alvo precisa ser `localhost` ou `127.0.0.1`.

### Resultado

- O resumo dos alertas aparece na página da execução, em **Actions**.
- O relatório completo (HTML, JSON e Markdown) fica no artefato por até 90 dias, ou menos, se o repositório tiver um limite menor.
- **Se o seu repositório for público, os relatórios também ficam acessíveis a outras pessoas.** Nesse caso, não use este workflow sem avaliar o risco.

O job **não** falha por causa dos alertas, a não ser nas regras marcadas como `FAIL`. Ele falha também quando o ambiente temporário não sobe, o alvo está fora do ar, redireciona para outro host ou quando o scan não termina.

### Arquivo de regras

Uma regra por linha, com três colunas separadas por **TAB**: ID, ação (`IGNORE`, `INFO`, `WARN` ou `FAIL`) e justificativa.

```
10038	FAIL	(CSP é obrigatória neste projeto)
10036	IGNORE	(cabeçalho definido pela hospedagem)
```

`IGNORE` tira a regra da contagem do ZAP, mas o alerta continua no relatório e no resumo.

### Comportamento do scan

- Navega sem login e não envia formulários.
- Usa a imagem do ZAP fixada por digest, sem baixar atualizações. Regras novas chegam quando a imagem é atualizada neste repositório.
- Não executa JavaScript para navegar. Em aplicações SPA, pode encontrar poucas páginas: confira a quantidade no resumo.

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
