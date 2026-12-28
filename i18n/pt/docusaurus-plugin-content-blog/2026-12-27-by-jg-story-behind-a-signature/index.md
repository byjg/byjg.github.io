---
slug: by-jg-story-behind-a-signature
title: "By JG: a história por trás de uma assinatura"
authors: [byjg]
date: 2026-12-27
tags: [historia, opensource, linux, delphi, xmlnuke, gluo]
description: "Do CP 200 aos componentes PHP: a origem do nome ByJG e a relação entre os programas que escrevi desde 1992 e o que a ByJG faz hoje."
image: ./cover.png
---

# By JG: a história por trás de uma assinatura

![Programas antigos da ByJG de 1997 (JGInstall, Equation Draw e BuscaFoto) ao lado dos projetos de 2026: Gluo, DockNimbus, EasyHAProxy, n8n-gitops, Parolsh e ByJG Docs MCP](./cover.png)

Desde pequeno eu gostava de brincar com as iniciais do meu nome, o J e o G. Eu também gostava de fazer muitas coisas, e tudo o que eu fazia eu dizia que era "designed by JG".

Com 9 anos ganhei o meu primeiro computador, um CP 200, versão brasileira do Sinclair ZX81, com processador Z80. Comecei a estudar coisas que eu nem sabia como funcionavam, e a assinatura foi junto para os programas.

{/* truncate */}

## Uma ficha de estudo em 16 KB

O primeiro programa que eu fiz no CP 200 levou alguns anos para ficar pronto. É sério. Ele simulava uma ficha de estudo, daquelas de papel, com o título e o resumo.

A memória era de 16 KB e não dava para muita coisa. Pior era não ter onde salvar: cada vez que eu começava, tinha que reescrever o programa do zero. Isso só acabou quando ganhei um gravador National e pude guardar os meus programas em fita K7.

O programa da ficha nunca foi usado de verdade. Mas coisas simples, como fazer um letreiro correr de um canto a outro da tela, eram desafios a serem vencidos, e eu anotava o que aprendia em um caderno chamado "Dica Boa".

Os 16 KB também me ensinaram a prestar atenção nas limitações da máquina, e isso é algo de que eu sempre cuidei depois.

Depois tive uma passagem breve por um Exato Pro, da CCE, baseado no Apple II, e foi nele que conheci mais a fundo a linguagem Assembly. No IBM XT comecei com o DOS, e depois veio o Windows.

## De "by JG" a ByJG

Os programas do CP 200 não existem mais, mas a forma como o conhecimento foi moldado naquela época continua e foi evoluindo.

Há pouco tempo fui procurar o site antigo da ByJG em um HD externo, onde guardo a cópia de vários computadores, e encontrei também o código-fonte de programas que escrevi desde 1992. A assinatura estava em quase todos.

Nos utilitários em Clipper de 1993 os comentários já terminavam com "by J.G.". Nos programas em Visual Basic havia um "Design By JG" na tela, e no CatDisco, que catalogava os arquivos dos disquetes, dava para clicar nele.

Em uma das minhas bibliotecas encontrei até uma animação. Enquanto o programa esperava uma tecla, as letras ficavam mudando no canto da tela:

```text
STATIC VetAnima := {"   jg","   Jg","   JG","   jG",;
  "b  jg","b  Jg","b  JG","b  jG","by jg","by Jg","by JG","by jG",;
  "By jg","BY Jg","bY JG","by jG","by jg","   Jg","   JG","   jG"}
```

Em 1995 o cabeçalho padrão dos meus relatórios era "BYJG DESENVOLVIMENTO DE SISTEMAS E CONSULTORIA". O "by" e o "JG" já estavam juntos, como um nome só.

## O código comum

Outra coisa se repete nesses programas. Eu sempre procurava colocar o código comum em lugares que pudessem ser reaproveitados.

Em Clipper, entre 1993 e 1996, fiz sistemas para escolas, folha de pagamento e controle de loja. O lugar do código comum era a CLIPLIB, a minha biblioteca pessoal, com os menus, o cadastro genérico, a impressão e as senhas. Em Visual Basic era uma pasta chamada `PUB`, com os módulos que os programas compartilhavam.

## Os programas em Delphi

Em 1997 eu já escrevia em Delphi, e os programas dessa época foram para o site da ByJG:

- **JGInstall**: criava o instalador de outros programas, em disquetes ou em um único executável.
- **BuscaFoto**: navegava em um site e baixava as imagens, com fila e até 10 downloads simultâneos.
- **Equation Draw**: desenhava o gráfico de uma função matemática.
- **Tags e Tips**: mostrava uma frase divertida quando o Windows iniciava.
- **Catalogador de Discos**: a continuação do CatDisco.

O JGInstall foi o maior deles. A cópia mais antiga que eu tenho é a versão 1.2, de julho de 1997, e a última é a 5.03, de 2003. Em 1998 ele ganhou uma opção de proteção: o instalador protegido só funcionava com uma chave liberada pela internet. Quem calculava a chave era um CGI, também em Delphi, no site da ByJG.

## O Linux

Foi na Unitech que fui introduzido ao Linux. Vi que as coisas eram bem mais simples do que pareciam com a camada do Windows, em que tudo precisava ser instalado, registrado e pago.

Eu conhecia bem esse mundo, porque o JGInstall fazia exatamente isso: instalava, registrava e pedia uma chave.

## Do framework aos componentes

Na Unitech também criei um padrão para as páginas ASP, em que os includes guardavam o código comum. Essa parte eu contei em [Um ecossistema completo](/blog/byjg-engineering-ecosystem).

Depois veio a ideia do framework. Em vez de uma biblioteca que o programa chama, o XMLNuke era a estrutura inteira, e eu só escrevia o que cada página fazia. Ele foi o meu primeiro projeto open source, e passou até pela faculdade: o meu projeto final na UCSal, em 2003, foi o XMLNukeDB, um banco de documentos XML que depois virou a camada de armazenamento dele.

Com o tempo percebi que um framework enorme e engessado não era muito bom. Para usar uma parte pequena do XMLNuke era preciso instalar tudo. Então resolvi quebrar o XMLNuke em componentes menores, que podem ser usados separados.

De certa forma eu voltei para a ideia da CLIPLIB. A diferença é que agora cada parte tem o seu próprio repositório, os seus testes e a sua versão.

## O que chegou até hoje

Com o código antigo na mão, fui verificar o que continua vivo.

O caso mais claro é o [AnyDataset](/docs/php/anydataset). As classes `AnyDataset`, `AnyIterator` e `IteratorFilter` estão na cópia do site da ByJG de 2005, dentro do XMLNuke. Em 2015 elas foram para um projeto separado, e a mensagem do primeiro commit é "Started the migration from XMLNuke". O [Cache Engine](/docs/php/cache-engine), o [XmlUtil](/docs/php/xmlutil) e o [ImageUtil](/docs/php/imageutil) também saíram de lá.

A consulta de CEP, que começou em 2006, continua no ar, reescrita com o [Gluo](/docs/php/gluo). O Gluo é um framework de novo, mas feito com o que eu aprendi. Ele junta os componentes, e cada um continua funcionando sem ele.

Do JGInstall não sobrou código, mas o problema que ele resolvia continua comigo. Em 1997 era instalar um programa a partir de disquetes. Hoje é preparar uma máquina com o [shellscript.download](https://shellscript.download) ou transformar servidores em uma plataforma com o [DockNimbus](/docs/devops/nimbus).

O BuscaFoto, o Equation Draw e o Tags e Tips terminaram ali.

## O trabalho que ficou nas empresas

Até aqui falei dos produtos, os que foram mantidos e os que evoluíram. Mas boa parte do que eu fiz não tem um repositório com o meu nome. É o trabalho de modernização, de transformação e de DevOps que ficou nas empresas por onde passei:

- **ECOS**: nos anos 90, eu migrava dados do mainframe para serem processados em Clipper.
- **SOMAR**: na Unitech, liderei a ida para a web, em ASP, do sistema de matrícula escolar que era feito em VB6. Era algo totalmente inovador para a época.
- **Power Inc.**: uma startup que juntava Orkut, MySpace, Hi5 e LinkedIn em um único login. Fui founding engineer e criei lá o PowerScript, uma linguagem em XML para automatizar o acesso a cada rede.
- **Peixe Urbano**: uma das startups que fizeram história no Brasil. Refiz a parte de pagamentos, e isso ajudou a empresa a expandir para o México, a Argentina e o Chile.
- **MaxMilhas**: outra que fez história. Eu era o CTO e refizemos o motor de busca e de preços. Foi nessa época que extraí os primeiros componentes do XMLNuke.
- **Audima**: fui founding engineer. Construí a plataforma que transformava o texto de um site em áudio. O [YAJ](/docs/js/yaj) nasceu ali, para evitar conflito com o jQuery dos sites dos clientes.
- **SkipTheDishes**: já no Canadá, eu trabalhava no Core Services, o time que cuidava da infraestrutura compartilhada por toda a empresa. Uma das coisas que fiz foi automatizar o cluster de RabbitMQ com Terraform. Também refiz o CI/CD da empresa sem parar o trabalho dos times.
- **Rivalry**: levei para o Kubernetes serviços que rodavam em máquinas virtuais, e cuidei do monitoramento e da automação da infraestrutura.
- **KingPanda**: criei a plataforma do zero, usando o [RestServer](/docs/php/restserver) e os outros componentes.

Um lado sempre alimentou o outro. Os problemas das empresas viraram componentes, e os componentes voltaram para resolver os problemas da empresa seguinte.

## A linha do tempo

| Período | O que eu escrevia | Onde ficava o código comum |
|---|---|---|
| Infância | Os primeiros programas, no CP 200 e no Exato Pro | O caderno "Dica Boa" |
| 1992 a 1996 | Sistemas em dBase, Clipper e Visual Basic | CLIPLIB e a pasta `PUB` |
| 1997 a 2003 | JGInstall, BuscaFoto e outros programas em Delphi | Componentes Delphi |
| 2000 a 2003 | Sistemas web em ASP | Includes |
| 2002 a 2014 | Sites e serviços, como SMS e CEP | XMLNuke, tudo em um só lugar |
| 2015 a 2024 | APIs em PHP e ferramentas Docker | Componentes PHP independentes |
| 2025 e 2026 | Gluo, DockNimbus, n8n-gitops, Parolsh e ByJG Docs MCP | Os mesmos componentes, unidos pelo Gluo |

Hoje a ByJG mantém mais de 50 projetos open source e presta consultoria em arquitetura de plataformas, Kubernetes e DevOps.

O nome ainda é a assinatura que eu colocava nas coisas quando era criança, mas, como todo nome, ele carrega consigo os aprendizados e a sua evolução.
