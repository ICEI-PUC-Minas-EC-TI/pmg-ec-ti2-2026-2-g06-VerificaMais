# Contexto, Problema e Justificativa

---

## Contexto

Golpes por mensagem, notícias falsas e conteúdos gerados por inteligência artificial circulam cada vez mais em aplicativos de mensagens e redes sociais. Fraudes como falsas centrais bancárias, links de prêmios e pedidos de dinheiro em nome de parentes chegam ao celular das pessoas todos os dias, e a IA generativa torna esses conteúdos mais convincentes e mais fáceis de produzir.

O Verifica+ se insere nesse cenário como uma aplicação web que usa serviços de IA para ajudar o usuário a avaliar um texto, uma mensagem ou um print antes de agir. O público principal são idosos e pessoas com pouca familiaridade tecnológica, que usam essas plataformas no dia a dia, mas nem sempre sabem reconhecer sinais de fraude.

---

## Problema

Pessoas com pouca familiaridade tecnológica, principalmente idosos, têm dificuldade de identificar se uma mensagem é golpe, notícia falsa ou conteúdo gerado por IA. Na hora em que recebem o conteúdo, muitas vezes não têm a quem recorrer e acabam clicando em links, respondendo ou enviando dinheiro e dados pessoais.

Faltam ferramentas simples, em português claro e acessíveis a esse público, que orientem a pessoa antes que o dano aconteça. Os verificadores existentes costumam exigir cadastro, linguagem técnica ou conhecimento prévio para serem usados.

---

## Objetivos

### Objetivo geral

Desenvolver uma aplicação web que indique o nível de risco de textos e imagens suspeitos de golpe, fake news ou conteúdo gerado por IA, explicando o resultado em linguagem simples e recomendando o que fazer.

### Objetivos específicos

* Integrar três serviços de IA em um único fluxo: LLM de texto, interpretação de imagem e reconhecimento de voz.
* Apresentar o resultado da análise com nível de risco (baixo, moderado ou alto), categoria provável, elementos suspeitos, explicação e recomendação.
* Oferecer um assistente de chat que tire dúvidas sobre o uso do site, com respostas curtas e em português simples.
* Permitir a entrada por voz para facilitar o uso por quem tem dificuldade de digitar.
* Implementar controles éticos: aviso de que o resultado é gerado por IA, alerta de dados sensíveis, escopo delimitado do chat e defesa contra injeção de prompt.
* Tratar os erros de uso e de comunicação com a API e exibi-los ao usuário em linguagem simples.

---

## Justificativa

Do ponto de vista social, o projeto ajuda a proteger um grupo vulnerável contra prejuízos financeiros e emocionais causados por fraudes, oferecendo orientação no momento da dúvida, quando a pessoa ainda pode evitar o golpe. Ao explicar por que o conteúdo é suspeito, a ferramenta também educa o usuário e o ajuda a reconhecer padrões de fraude por conta própria.

Do ponto de vista técnico e acadêmico, o projeto permite aplicar na prática a integração de múltiplos serviços de IA (texto, visão e voz), o consumo de APIs, o tratamento de erros e a engenharia de prompts. Também exige reflexão sobre riscos éticos reais, como privacidade, falsos positivos e negativos, vieses e dependência excessiva da tecnologia.

O sistema nunca afirma certeza: ele indica risco e recomenda a confirmação com uma pessoa ou órgão de confiança, o que mantém a supervisão humana no processo.

---

## Público-alvo

* Idosos e pessoas com pouca familiaridade tecnológica, usuários principais da ferramenta.
* Familiares e cuidadores que ajudam essas pessoas a lidar com mensagens suspeitas.
* Qualquer usuário de aplicativos de mensagens e redes sociais que queira checar um conteúdo antes de agir.
