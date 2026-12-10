# Escopo e Requisitos

---

## Escopo da solução

A solução entregue é uma aplicação web em HTML, CSS e JavaScript puro, sem servidor próprio e sem banco de dados, publicada no GitHub Pages. Ela integra três serviços de IA:

* **LLM de texto (Google Gemini):** analisa o texto suspeito, devolvendo a resposta estruturada em JSON, e responde às dúvidas do chat.
* **Visão computacional (Google Gemini, entrada multimodal):** lê e analisa o print ou a foto enviada.
* **Voz (Web Speech API do navegador):** transcreve a fala do usuário para os campos de texto.

A aplicação oferece um assistente de chat, a análise de texto e imagem com pergunta opcional, entrada por voz e um histórico da sessão. Cada usuário informa a própria chave da API do Gemini na interface.

---

## Fora do escopo

* Garantir ou certificar que um conteúdo é golpe, verdadeiro ou falso. O sistema apenas estima o risco.
* Verificação automática em bases oficiais ou checagem de links, domínios e números de telefone.
* Análise de áudio, vídeo e documentos (PDF, planilhas). Só são aceitos texto e imagem.
* Cadastro de usuários, login e armazenamento de dados ou de histórico entre sessões.
* Servidor próprio (back-end) e proteção da chave de API por infraestrutura do projeto.
* Análise do conteúdo de imagens para detectar dados sensíveis.
* Aplicativo móvel nativo e suporte a outros idiomas além do português.
* Suporte ao reconhecimento de voz em navegadores diferentes de Chrome e Edge.

---

## Requisitos funcionais

| ID | Requisito | Prioridade | Observações |
| --- | --- | --- | --- |
| RF-001 | Permitir que o usuário informe a própria chave da API do Gemini em um campo da interface | Alta | A chave fica apenas na memória da página e não é salva |
| RF-002 | Analisar um texto suspeito e indicar o nível de risco (baixo, moderado ou alto) | Alta | Resposta do Gemini em JSON |
| RF-003 | Apresentar categoria provável, elementos suspeitos, explicação e recomendação em cada análise | Alta | Todo resultado termina com o aviso de que foi gerado por IA |
| RF-004 | Permitir o envio de imagem (print ou foto) para análise, junto ou separada do texto | Alta | Imagem enviada em base64; aceita apenas arquivos de imagem de até 4 MB |
| RF-005 | Permitir uma pergunta opcional do usuário sobre o conteúdo analisado | Média | Enviada junto com o texto e a imagem |
| RF-006 | Oferecer um assistente de chat que tire dúvidas sobre o uso do site | Alta | Envia as últimas 6 mensagens a cada pergunta, para manter o contexto |
| RF-007 | Permitir a entrada por voz nos campos de texto, pergunta e chat | Média | Botões "Falar" com transcrição em pt-BR |
| RF-008 | Alertar o usuário e pedir confirmação quando o texto parecer conter CPF, número de cartão ou a frase "minha senha" | Alta | Verificação por expressão regular antes do envio |
| RF-009 | Registrar no histórico da sessão cada análise feita (horário, risco e categoria) | Baixa | Fica só em memória e some ao recarregar a página |
| RF-010 | Validar a entrada antes de enviar (entrada vazia, arquivo que não é imagem, imagem acima de 4 MB) | Alta | Mensagens exibidas ao usuário |
| RF-011 | Tratar e exibir em linguagem simples os erros da API (chave inválida, limite excedido, falha do serviço, sem conexão, resposta vazia ou em formato inesperado) | Alta | Erros HTTP 400, 403 e 429 têm mensagens próprias |
| RF-012 | Desabilitar o botão Analisar durante o processamento | Média | Evita envios duplicados |

---

## Requisitos não funcionais

| ID | Requisito | Prioridade | Observações |
| --- | --- | --- | --- |
| RNF-001 | Usabilidade: interface simples, com poucos campos, botões grandes e linguagem clara em português | Alta | Pensada para idosos e pessoas com pouca familiaridade tecnológica |
| RNF-002 | Acessibilidade: fonte grande, alto contraste, indicador de foco visível nos campos e botões e redução de animações para quem prefere | Alta | Implementado no CSS (`prefers-reduced-motion`, `outline` no foco) |
| RNF-003 | Privacidade: nenhum dado do usuário é armazenado pelo projeto | Alta | Sem servidor nem banco de dados; texto e imagens são enviados apenas ao Gemini |
| RNF-004 | Segurança: nenhuma chave de API escrita no código | Alta | A chave é enviada somente ao Google, no cabeçalho `x-goog-api-key` |
| RNF-005 | Confiabilidade: o sistema nunca afirma certeza e orienta a confirmar com alguém de confiança | Alta | Instruções de sistema e aviso permanente na página |
| RNF-006 | Segurança do conteúdo: o chat se limita a assuntos do Verifica+ e a análise ignora ordens escritas dentro do conteúdo analisado | Alta | Defesa contra injeção de prompt e uso indevido |
| RNF-007 | Compatibilidade: funcionar em Chrome e Edge, com voz exigindo conexão HTTPS | Média | Outros navegadores usam a análise e o chat normalmente, sem voz |
| RNF-008 | Responsividade: layout adaptado para telas pequenas | Média | `media query` para telas de até 600px |
| RNF-009 | Manutenibilidade: código em JavaScript puro, sem frameworks, e comentado | Média | Facilita a leitura e a explicação do código pela equipe |
| RNF-010 | Desempenho: exibir o estado "Analisando..." enquanto a resposta não chega | Baixa | O tempo de resposta depende da API do Gemini |

---

## Requisitos físicos e ambientais

Não se aplica. O projeto é apenas software e não envolve hardware.

---

## Restrições

* **Infraestrutura:** aplicação sem servidor próprio, hospedada no GitHub Pages, o que obriga o usuário a informar a própria chave de API.
* **Custo e uso da API:** uso do plano gratuito do Gemini, sujeito a limite de requisições (erro 429).
* **Tecnologia:** uso de HTML, CSS e JavaScript puro, sem frameworks.
* **Navegador:** reconhecimento de voz disponível apenas em Chrome e Edge e somente em HTTPS.
* **Dados:** imagens limitadas a 4 MB; histórico mantido só em memória.
* **Privacidade:** textos e imagens são processados por um serviço de terceiro (Gemini), o que limita o que o usuário deve enviar.
* **Precisão:** os resultados são estimativas de IA e estão sujeitos a falsos positivos e falsos negativos.
