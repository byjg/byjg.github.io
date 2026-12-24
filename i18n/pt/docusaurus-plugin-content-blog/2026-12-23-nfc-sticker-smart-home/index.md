---
slug: nfc-sticker-smart-home
title: Controlando minha casa com um adesivo NFC de $0,20
authors: [byjg]
date: 2026-12-23
tags: [automação-residencial, nfc, tuya, python, simplicidade]
description: Como um adesivo NFC barato e um pequeno servidor Python permitem que qualquer pessoa da minha casa controle as tomadas inteligentes, sem instalar nenhum app.
image: ./cover.jpg
---

# Controlando minha casa com um adesivo NFC de $0,20

![Placa de WIFI ZONE com um QR code para a rede de visitantes e um adesivo NFC atrás](./cover.jpg)

Tenho várias tomadas inteligentes em casa. Cada uma é de uma marca diferente, e cada marca tem o seu próprio app. Depois de um tempo, desisti da parte inteligente e passei a usar só o botão da tomada para ligar e desligar.

Recentemente descobri adesivos NFC baratos. A primeira coisa que fiz foi uma placa de WIFI ZONE: um QR code para a rede de visitantes e, atrás dele, um adesivo NFC com a mesma informação. Aí comecei a pensar mais sobre isso.

Uma coisa que eu não gostava era a luz da garagem. Ela está em uma tomada inteligente e, para acender, eu tinha que abrir o celular, achar o app e apertar o botão. Eu podia fazer isso manualmente, mas tinha que atravessar a garagem primeiro. Então, por que não usar um adesivo NFC para acender as luzes?

{/* truncate */}

Eu queria algo simples. Algo que não precisasse instalar nada no celular e, voilà, eu conseguisse controlar um dispositivo.

A primeira pergunta era como controlar as tomadas inteligentes que eu já tinha. Eu poderia comprar outro dispositivo inteligente para controlá-las, ou colocá-las na Alexa, no Google ou no Home Assistant. Mas eu queria algo simples e barato, sem uma grande infraestrutura, e com os meus comandos ficando na minha rede local.

Então comecei a olhar as tomadas inteligentes e como elas funcionam. PrimeWire, Treatlife, marcas diferentes e apps diferentes. Mas, por baixo, a maioria desses dispositivos genéricos usa a mesma plataforma: Tuya. O app da marca é basicamente o app da Tuya com outro logo.

A Tuya não só me deixou controlar todos esses dispositivos por uma única API, como também me deixou criar a minha própria API em cima dela, onde eu podia programar os meus próprios controles.

Agora eu tinha uma única API para controlar tudo. A próxima pergunta era como tornar isso acionável. Eu também tinha outro requisito: qualquer pessoa da minha casa deveria conseguir usar, sem instalar um app.

A resposta mais simples era uma URL. Todo celular sabe abrir um link. Mas eu não queria ninguém digitando uma URL. Então, por que não usar os adesivos NFC de $0,20 que eu comprei e gravar a URL neles?

Por trás da URL há um único e pequeno servidor Python. Ele recebe a URL e envia o comando para o dispositivo. Ele roda em casa, fala com os dispositivos na minha rede local e só responde a um token válido.

Gravei a URL de liga/desliga no adesivo. Encosto o celular nele, o navegador abre o link, e o dispositivo liga ou desliga. Testei no Android.

![Adesivo NFC no batente da porta da garagem e a tomada inteligente que ele controla](./garage.jpg)

Depois conectei a luz da garagem, abajures e o ar-condicionado de parede. O ar-condicionado é antigo e os controles são analógicos. Quando a energia volta, ele continua com as últimas configurações, porque os botões são físicos. A tomada que usei para ele é de 1800W.

O adesivo tem cola, então posso colocá-lo em qualquer lugar: ao lado da cama, na porta, na parede.

No fim, tenho um adesivo que custa $0,20 e um pequeno servidor em casa, e qualquer pessoa da minha casa consegue usar.
