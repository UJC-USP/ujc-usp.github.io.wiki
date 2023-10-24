## 📝 Documento

Para criar um post adicione um arquivo ".HTML" no diretório "_posts/" com o seguinte padrão de nome:

> 2023-10-13-adesao-da-ujc-usp-a-reconstrucao-revolucinaria.html

A página precisa ter um cabeçalho com algumas informações básicas. Seguindo o [exemplo](https://github.com/MUP-USP/mup-usp.github.io/blob/main/_posts/2023-10-13-adesao-da-ujc-usp-a-reconstrucao-revolucionaria.html):

```
layout: post
title: "Adesão da UJC-USP à Reconstrução Revolucionária do Partido Comunista Brasileiro (PCB) - PCB RR"
subtitle: "“Somos a favor da Reconstrução Revolucionária do PCB [...].“"
date: 2023-10-13 10:45:13 -0400
background: '/img/posts/20231013_adesao_da_ujc_usp_a_reconstrucao_revolucionaria/pcbrr.jpg'
author: UJC-USP
id: "20231013_adesao_da_ujc_usp_a_reconstrucao_revolucionaria"
```

Vamos por partes.


### 🎨 Layout

O `layout` é uma opção do Jekyll que aponta qual arquivo no diretório "_layouts/" será utilizado como base para a aparência na página. Nesse caso, o arquivo utilizado é o [post.html](https://github.com/MUP-USP/mup-usp.github.io/blob/main/_layouts/post.html).


### ✏️ Título e subtítulo

Talvez não precise de muita explicação. Mas o subtítulo é a descrição que aparece abaixo do título tanto nos cards dos posts quanto no cabeçalho da postagem.


### 🖼️ Background

O `background` é a capa da postagem, que aparece no card e no cabeçalho do post também. Por questão de organização, ele deve estar dentro do diretório "/img/posts/ID-DA-PAGINA/ARQUIVO.jpg".


### 😎 Author

É a autoria do post. Pode ser qualquer coisa.


### 🪪 Id

É o identificador. Por questão de padronização, é bom que tenha o mesmo nome do arquivo do post, mas sem os hífens, como no exemplo acima.


## 📚 Conteúdo

O conteúdo da página em si pode ser escrito em HTML, utilizando as tags da mesma forma que num site comum.
   