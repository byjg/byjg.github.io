---
slug: cast-a-spell-with-your-llm-agent
title: "Neste ano novo, lance um encantamento com o seu agente de IA"
authors: [byjg]
date: 2026-12-29
tags: [parolsh, ai, shell, acp, mcp, automation]
description: "O Parolsh é um shell onde a linguagem natural e o terminal ficam no mesmo prompt. Meu recurso favorito é o encantamento: o agente avalia, e um shell script faz o resto."
image: ./cover.png
---

# Neste ano novo, lance um encantamento com o seu agente de IA

![Um prompt do Parolsh com o texto: cast the spell of deploy my website](./cover.png)

Os agentes de IA, como o Claude Code e o Codex, vêm de duas formas: uma CLI com interface de texto (TUI), que toma conta do terminal, ou um aplicativo desktop. Para programar é ótimo. Tudo é organizado, e tem um menu para trabalhar.

Só que falta alguma coisa quando eu quero usar a IA no meu shell, como parte do meu terminal. Eu passo a maior parte do dia ali, e o shell dentro de uma TUI é muito limitado. Tudo o que eu faço vai direto para o agente. Não consigo digitar a minha senha para o `sudo`, nem responder a qualquer outro comando que me pergunte algo. Para isso tenho que abrir outro terminal.

Eu não queria um agente com um pequeno shell dentro dele. Queria o contrário: um shell com o agente dentro.

{/* truncate */}

## Um shell que entende o que eu digo

Foi por isso que criei o [Parolsh](/docs/ai/parolsh). Ele é um shell, e a linguagem natural e o terminal ficam no mesmo prompt. O que eu digito vai para o agente. O que começa com `!` vai para o Bash:

```text
[claude] ~ ✦ qual serviço está usando a porta 8080?
[claude] ~ ✦ !sudo systemctl restart nginx
```

A segunda linha é um comando normal em um terminal de verdade. O `sudo` pede a minha senha, eu digito, e nem a senha nem a saída vão para o agente.

Para quem é usuário pesado de terminal, as coisas com que estamos acostumados estão lá:

- **O meu shell**: o meu `~/.bashrc`, os meus aliases, o `Tab` para completar, e um `cd` ou um `export` que continua valendo no próximo comando. O `vim` e o `top` também funcionam.
- **Modo shell**: `!` sozinho trava o prompt no Bash, e `?` sozinho volta para o agente.
- **Compartilhar uma saída**: `!+comando` roda o comando, e a saída vai junto com a minha próxima pergunta.
- **Tarefas longas não me travam**: quando o agente roda algo demorado, um comando ou um encantamento (spell, em inglês), isso pode ir para segundo plano e eu recebo o prompt de volta. Também posso mandar para lá com `Ctrl+Z`. Quando termina, vejo o resultado no prompt.
- **Sessões**: `#sessions` lista as conversas antigas e `#resume` volta para uma delas.
- **Dupla de agentes**: `#pair` coloca dois agentes para trabalhar juntos no mesmo terminal.

O `!+` é muito útil para investigar um problema. Por exemplo, quando um pod não está funcionando bem:

```text
[claude] ~ ✦ !+kubectl logs -n byjg api-web-a6bg65
[claude] ~ ✦ !+kubectl get events -n byjg
[claude] ~ ✦ procura anomalias nesse log e cruza
  com a disponibilidade da imagem no GitHub
```

As duas primeiras linhas são comandos que eu conheço e eu mesmo rodo, e vejo a saída dos dois. A terceira é a pergunta, e as duas saídas vão junto com ela. Não preciso copiar e colar um log, e o agente não precisa adivinhar de qual pod estou falando.

A dupla de agentes também merece um exemplo. Eu trabalho com o Claude e chamo o Codex para dar uma segunda opinião:

```text
[claude] ~/projects/api ✦ #pair codex
[claude ⇄ codex] ~/projects/api ✦ a transferência aceita valor negativo
```

O Claude trabalha no problema. Toda vez que ele para, o Parolsh envia automaticamente ao Codex a resposta do Claude desde a última chamada de ferramenta. Na primeira vez, o meu pedido original vai junto. Isso pode levar o contexto da conversa a outro provedor. Se o Claude pergunta "A ou B?", eu leio a sugestão do Codex e posso perguntar "por que não A?". Só quando aperto Enter é que a resposta do Codex volta para o Claude.

O Parolsh não tem um modelo. Ele conversa com o agente usando o [Agent Client Protocol (ACP)](https://agentclientprotocol.com), então funciona com Claude Code, Codex, Gemini CLI, Qwen Code e outros, inclusive um agente ligado a um modelo que roda em casa.

Entre todos esses recursos, o que eu mais gosto é o encantamento.

## O que é um encantamento

Eu tenho um servidor de Vintage Story para o meu filho. De vez em quando ele pede um mod novo. Aí eu tenho que procurar o mod, ver se é compatível com a versão do servidor, copiar o arquivo, reiniciar o servidor e esperar para ver se ele volta.

Para a última parte eu tinha um script. A primeira era sempre manual, porque um script não sabe ler a página de um mod e decidir se é o certo.

Hoje eu só digo:

```text
[claude] ~ ✦ baixa o mod de instrumentos do site
  e lança o encantamento para fazer o deploy
```

O nome vem do mago Merlin. Ele não reinventa um encantamento toda vez que precisa. Ele sabe qual encantamento lançar, quando lançar e como adaptar para a situação.

Essa é a ideia por trás dos encantamentos do Parolsh. O agente é o mago. Ele avalia a situação. O script traz a previsibilidade.

Um encantamento é parecido com uma skill, mas com um shell script no centro. Uma skill ensina o mago. Um encantamento fica registrado em um livro. Qualquer mago pode lançá-lo, seja o Claude, o Codex ou um modelo que roda em casa.

Uma skill também pode incluir scripts. A diferença é quem controla a execução. Com uma skill, o agente decide como executar os passos. Quando ele lança um encantamento, o Parolsh roda o script exatamente como eu escrevi.

Neste exemplo, o encantamento é um diretório com dois arquivos:

- **O script** faz a parte que é sempre igual. Ele não improvisa.
- **As instruções** dizem ao agente o que verificar antes de rodar o script, e o que fazer se ele falhar.

No meu exemplo, o agente baixa o mod porque eu pedi. Depois ele segue as instruções do encantamento: lê a versão do mod, vê se funciona com a versão do meu servidor e se falta algum outro mod. Se tiver dúvida, ele me pergunta.

Aí sim ele lança o encantamento, e daí em diante é só o script. O script verifica se o arquivo é mesmo um mod e se já não está no servidor. Ele para o servidor, faz um backup do mundo, copia o mod, confere se a cópia está correta, inicia o servidor e espera até o jogo estar pronto.

O servidor demora alguns minutos para iniciar, mas não preciso ficar esperando. Um encantamento que leva mais de 30 segundos vai para segundo plano automaticamente, e eu continuo o meu trabalho. Posso perguntar "como está indo?", e quando ele termina o Parolsh avisa a mim e ao agente, que pode me dar o resultado ou dizer o que fazer se falhou.

Não precisei ensinar um script a escolher um mod. E não preciso confiar que o agente vai se lembrar do backup.

## O deploy do meu site

O segundo exemplo é menor. Para fazer o deploy de um site eu tenho que chamar uma URL que tem um segredo dentro dela. O agente não precisa conhecer esse segredo. Só precisa saber que existe um script que faz o deploy.

Este é o encantamento inteiro, em `~/.config/parolsh/spells/deploy-website/`:

```toml
# spell.toml
description = "Faz o deploy do meu site"
run = "deploy.sh"
instructions = """
Antes de lançar: o deploy usa o que está no GitHub.
Verifique se não falta nenhum commit ou push. Se faltar, pare e me avise.
Se falhar, me mostre o erro.
"""
```

```bash
#!/usr/bin/env bash
# deploy.sh
set -euo pipefail
hook=$(cat "$HOME/.secrets/website-deploy-hook")
curl -fsS -X POST "$hook"
```

Primeiro, dou permissão de execução ao script.

```bash
chmod +x ~/.config/parolsh/spells/deploy-website/deploy.sh
```

E eu digo:

```text
[claude] ~/projects/website ✦ lança o encantamento de deploy do site
```

Um detalhe é importante aqui. O agente lê o script antes de lançar o encantamento, então o segredo não pode estar escrito no script nem no `spell.toml`. O script lê o segredo de outro arquivo. Isso mantém o segredo fora da conversa, mas não é um cofre. O agente roda com o meu usuário, e poderia abrir esse arquivo se resolvesse fazer isso.

## Não precisa do melhor modelo

Como o script faz a parte difícil, e também faz as validações, o agente tem menos para decidir. Ele tem que entender o que eu pedi, seguir as instruções e chamar o script com o argumento certo.

Por causa disso eu posso lançar um encantamento com um modelo menor, que roda na minha própria máquina. Se ele escolher o arquivo errado, o script recusa. Os passos são os mesmos com qualquer agente.

## Os mesmos encantamentos no Claude Code e no Codex

O Parolsh entrega os encantamentos para o agente por um servidor MCP local. O mesmo servidor funciona fora do Parolsh, então posso usar os meus encantamentos quando estou no Claude Code ou no Codex:

```bash
claude mcp add --scope user parolsh-spells -- parolsh mcp --spells
codex mcp add parolsh-spells -- parolsh mcp --spells
```

Eu escrevo o encantamento uma vez, e todos eles sabem lançar.

Dentro do Parolsh o agente também recebe o histórico do projeto do mesmo jeito. Posso perguntar "como resolvemos isso na semana passada?" e ele procura nas sessões antigas, até nas que eu tive com outro agente.

## O seu primeiro encantamento

Você não precisa escrever à mão. Faça a tarefa uma vez com o agente, do jeito que você faz hoje, e no final peça:

```text
[claude] ~ ✦ salva o que acabamos de fazer como um encantamento
```

O agente escreve os dois arquivos. Leia antes de usar, porque é um script que vai rodar na sua máquina.

O Parolsh ainda é novo e as coisas podem mudar entre as versões. A página [Getting started](/docs/ai/parolsh/getting-started) mostra como instalar, e a página de [encantamentos](/docs/ai/parolsh/spells) tem todos os detalhes.

Sempre tem aquela tarefa que a gente faz todo mês e toda vez tem que lembrar como era. A minha sugestão para o ano novo é começar por ela.
