---
slug: cast-a-spell-with-your-llm-agent
title: "This New Year, Cast a Spell with Your LLM Agent"
authors: [byjg]
date: 2026-12-29
tags: [parolsh, ai, shell, acp, mcp, automation]
description: "Parolsh is a shell where natural language and the terminal live in the same prompt. The feature I like most is the spell: the agent does the judgement, and a shell script does the rest."
image: ./cover.png
---

# This New Year, Cast a Spell with Your LLM Agent

![A Parolsh prompt with the text: cast the spell of deploy my website](./cover.png)

The LLM agents, like Claude Code and Codex, come in two forms: a CLI with a text interface (TUI) that takes over the terminal, or a desktop application. That is great to program. Everything is organized, and there is a menu I can work on.

However, there is a gap when I want to use the LLM in my shell, as part of my terminal. I spend most of my day there, and the shell inside a TUI is very limited. Everything I do goes directly to the agent. I cannot type my password for `sudo`, or answer any other command that asks me something. For that I have to open another terminal.

I did not want an agent with a small shell inside it. I wanted the opposite: a shell with the agent inside it.

{/* truncate */}

## A shell that understands what I say

This is why I created [Parolsh](/docs/ai/parolsh). It is a shell, and natural language and the terminal are in the same prompt. What I type goes to the agent. What starts with `!` goes to Bash:

```text
[claude] ~ ✦ which service is using port 8080?
[claude] ~ ✦ !sudo systemctl restart nginx
```

The second line is a normal command in a real terminal. `sudo` asks for my password, I type it, and neither the password nor the output goes to the agent.

For someone who is a hard user of the terminal, the things we are used to are there:

- **My shell**: my `~/.bashrc`, my aliases, `Tab` to complete, and a `cd` or an `export` that is still valid in the next command. `vim` and `top` work too.
- **Shell mode**: `!` alone locks the prompt to Bash, and `?` alone goes back to the agent.
- **Sharing an output**: `!+command` runs the command, and the output goes with my next question.
- **Long jobs do not block me**: when the agent runs something that takes long, a command or a spell, it can go to the background and I get the prompt back. I can also send it there myself with `Ctrl+Z`. When it ends, I see the result in the prompt.
- **Sessions**: `#sessions` lists the old conversations and `#resume` goes back to one of them.
- **Pairing**: `#pair` puts two agents to work together in the same terminal.

The `!+` is very useful to investigate a problem. For example, when a pod is not working well:

```text
[claude] ~ ✦ !+kubectl logs -n byjg api-web-a6bg65
[claude] ~ ✦ !+kubectl get events -n byjg
[claude] ~ ✦ check for anomalies in this log and cross
  with the image availability on GitHub
```

The first two lines are commands that I know and I run myself, and I see the output of both. The third one is the question, and the two outputs go with it. I do not have to copy and paste a log, and the agent does not have to guess which pod I am talking about.

The pairing is another one that is worth an example. I work with Claude and call Codex to give a second opinion:

```text
[claude] ~/projects/api ✦ #pair codex
[claude ⇄ codex] ~/projects/api ✦ the transfer accepts a negative amount
```

Claude works on the problem. Each time it stops, Parolsh automatically sends Codex Claude’s response since its last tool call. The first time, my original question goes too. That can send context to another provider. If Claude asks "A or B?", I read Codex’s suggestion and can ask "why not A?". Only when I press Enter does Codex’s answer go back to Claude.

Parolsh does not have a model. It talks to the agent using the [Agent Client Protocol (ACP)](https://agentclientprotocol.com), so it works with Claude Code, Codex, Gemini CLI, Qwen Code and others, including an agent connected to a model that runs at home.

Among all of these features, the one I like most is the spell.

## What is a spell

I run a Vintage Story server for my son. From time to time he asks for a new mod. Then I have to find the mod, check if it is compatible with the version of the server, copy the file, restart the server and wait to see if it comes back.

I had a script for the last part. The first part was always manual, because a script does not know how to read the page of a mod and decide if it is the right one.

Today I just say:

```text
[claude] ~ ✦ download the instruments mod from the website
  and cast the spell to deploy it
```

The name comes from Merlin, the wizard. He does not reinvent a spell every time he needs it. He knows which spell to cast, when to cast it, and how to adapt it to the situation.

That is the idea behind spells in Parolsh. The agent is the wizard. It brings judgement. The script brings predictability.

A spell is like a skill, but with a shell script at its core. A skill teaches the wizard. A spell is written in a book. Any wizard can cast it, whether it is Claude, Codex or a model running at home.

A skill can include scripts too. The difference is who controls the execution. With a skill, the agent decides how to carry out the steps. When it casts a spell, Parolsh runs the script exactly as I wrote it.

In this example, the spell is a directory with two files:

- **The script** does the part that is always the same. It does not improvise.
- **The instructions** tell the agent what to check before it runs the script, and what to do if it fails.

In my example, the agent downloads the mod because I asked. Then it follows the instructions of the spell: it reads the version of the mod, checks if it works with the version of my server and if another mod is missing. If it has a doubt, it asks me.

After that it casts the spell, and from there it is only the script. The script checks if the file is really a mod and if it is not already on the server. It stops the server, makes a backup of the world, copies the mod, checks if the copy is correct, starts the server and waits until the game is ready.

The server takes some minutes to start, but I do not have to wait for it. A spell that takes more than 30 seconds goes to the background automatically, and I continue my work. I can ask "how is it going?", and when it ends Parolsh tells me and the agent, so the agent can report the result or tell me what to do if it failed.

I did not have to teach a script to choose a mod. And I do not have to trust that the agent will remember the backup.

## Deploying my website

The second example is smaller. To deploy a website I have to call an URL that has a secret in it. The agent does not need to know this secret. It only needs to know that there is a script that does the deploy.

This is the whole spell, in `~/.config/parolsh/spells/deploy-website/`:

```toml
# spell.toml
description = "Deploy my website"
run = "deploy.sh"
instructions = """
Before casting: the deploy uses what is on GitHub.
Check that there is nothing to commit or push. If there is, stop and tell me.
If it fails, show me the error.
"""
```

```bash
#!/usr/bin/env bash
# deploy.sh
set -euo pipefail
hook=$(cat "$HOME/.secrets/website-deploy-hook")
curl -fsS -X POST "$hook"
```

First, I make the script executable.

```bash
chmod +x ~/.config/parolsh/spells/deploy-website/deploy.sh
```

And I say:

```text
[claude] ~/projects/website ✦ cast the website deployment spell
```

One detail is important here. The agent reads the script before it casts the spell, so the secret cannot be written in the script or in the `spell.toml`. The script reads it from another file. This keeps the secret out of the conversation, but it is not a vault. The agent runs with my user, and it could open that file if it decided to.

## It does not need the best model

As the script does the difficult part, and also does the validations, the agent has less to decide. It has to understand what I asked, follow the instructions and call the script with the right argument.

Because of this I can cast a spell with a smaller model that runs on my own machine. If it chooses the wrong file, the script refuses it. The steps are the same with any agent.

## The same spells in Claude Code and Codex

Parolsh gives the spells to the agent through a local MCP server. The same server works outside Parolsh, so I can use my spells when I am in Claude Code or in Codex:

```bash
claude mcp add --scope user parolsh-spells -- parolsh mcp --spells
codex mcp add parolsh-spells -- parolsh mcp --spells
```

I write the spell once, and all of them know how to cast it.

Inside Parolsh the agent also receives the history of the project in the same way. I can ask "how did we fix this last week?" and it searches the old sessions, even the ones I had with another agent.

## Your first spell

You do not need to write it by hand. Do the task once with the agent, the way you do today, and in the end ask:

```text
[claude] ~ ✦ save what we just did as a spell
```

The agent writes the two files. Read them before you use them, because it is a script that will run on your machine.

Parolsh is still young and things can change between the versions. The [getting started](/docs/ai/parolsh/getting-started) page shows how to install it, and the [spells](/docs/ai/parolsh/spells) page has all the details.

There is always that task that we do every month and every time we have to remember how it was. My suggestion for the new year is to start with that one.
