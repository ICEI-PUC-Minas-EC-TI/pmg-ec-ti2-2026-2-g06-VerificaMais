# Código do Projeto

Esta pasta contém a parte computacional do Verifica+: uma aplicação web em HTML, CSS e JavaScript puro, sem servidor próprio e sem etapa de instalação ou compilação.

---

## Estrutura da pasta

| Arquivo | Descrição |
| --- | --- |
| `index.html` | Estrutura da página e toda a lógica em JavaScript (chamadas às APIs, chat, análise, voz e controles éticos) |
| `style.css` | Estilo visual da aplicação (cores, tipografia, layout responsivo e acessibilidade) |
| `README.md` | Este documento |

O JavaScript fica dentro do `index.html`, em uma tag `<script>`, e o CSS é carregado pelo `<link>` para o `style.css`. Os dois arquivos devem ficar na mesma pasta.

---

## Plataforma

Não se aplica hardware. A aplicação roda em navegador e é publicada no GitHub Pages: https://raphaelsilva01.github.io/Sprint_III-Raphael_e_Sergio/

---

## Tecnologias e ferramentas

* **Linguagens:** HTML5, CSS3 e JavaScript (ES6+, com `async/await`).
* **Frameworks e bibliotecas:** nenhum. Todo o código é JavaScript puro.
* **APIs de IA:**
  * Google Gemini (`generateContent`, endpoint `v1beta`, modelo `gemini-3.5-flash-lite`), para texto e imagem.
  * Web Speech API do navegador (`SpeechRecognition`, idioma `pt-BR`), para voz.
* **Ferramentas:** Git, GitHub Pages e VS Code (extensão Live Server opcional).

---

## Dependências

* Navegador Chrome ou Edge, necessário para o reconhecimento de voz. Os demais recursos funcionam em navegadores modernos.
* Conexão com a internet.
* Chave gratuita da API do Gemini, gerada no [Google AI Studio](https://aistudio.google.com/apikey).
* HTTPS para o microfone funcionar (o GitHub Pages já usa). Em execução local, o navegador libera o microfone em `localhost`.

Não há pacotes para instalar (sem `npm`, `pip` ou similares).

---

## Configuração

Nenhuma chave, token ou arquivo de configuração é versionado. A chave da API é digitada pelo usuário no campo "Chave da API do Gemini", no topo da página. Ela fica apenas na memória da página e é enviada somente ao Google, no cabeçalho `x-goog-api-key`.

As únicas configurações fixas estão no início do `<script>`:

| Constante | Função |
| --- | --- |
| `model` | Nome do modelo do Gemini utilizado |
| `apiUrl` | Endereço da API, montado a partir do modelo |
| `chatRules` | Instruções de sistema do assistente (escopo, tom e regras de segurança) |
| `scanRules` | Instruções de sistema da análise (formato JSON da resposta e defesa contra injeção de prompt) |

---

## Como executar

**Online:** acesse o link do GitHub Pages acima, cole a chave no campo do topo e use a aplicação.

**Localmente:**

1. Baixe ou clone o repositório.
2. Abra o `index.html` no navegador, ou clique com o botão direito no arquivo no VS Code e escolha "Open with Live Server".
3. Cole a chave da API no campo do topo.

Não há comandos de instalação ou compilação.

---

## Funcionamento do código

### Fluxo geral

A fala é transcrita para os campos de texto (voz). O texto, a pergunta e a imagem em base64 são enviados juntos ao Gemini, que devolve a análise em JSON. O resultado é exibido na tela e registrado no histórico da sessão. O chat segue o mesmo caminho, mas devolve texto puro e envia as últimas 6 mensagens como contexto.

### Funções e procedimentos principais

| Nome | Tipo | Descrição |
| --- | --- | --- |
| `callGemini(contents, rules, config)` | Função | Envia a requisição à API, trata os erros por código HTTP (400/403, 429 e outros) e devolve o texto da resposta |
| `addLine(who, text)` | Procedimento | Escreve uma linha no chat, removendo os asteriscos do texto |
| `sendChat()` | Procedimento | Envia a pergunta do chat com o histórico recente e exibe a resposta |
| `readFile(file)` | Função | Lê a imagem e devolve seu conteúdo em base64, por meio de uma `Promise` |
| `showResult(r)` | Procedimento | Monta e exibe o resultado da análise (risco, categoria, elementos suspeitos, explicação e recomendação) |
| `analyze()` | Procedimento | Valida a entrada, monta as partes da mensagem (texto e imagem), chama a API, converte o JSON e atualiza o resultado e o histórico |
| `okToSend(text)` | Função | Procura CPF, número de cartão e a frase "minha senha" por expressão regular e pede confirmação antes do envio |
| `listen(inputId, buttonId)` | Procedimento | Inicia o reconhecimento de voz e escreve a fala no campo indicado |

### Formato da resposta da análise

O `scanRules` instrui o Gemini a devolver somente um JSON com os campos `risco` (baixo, moderado ou alto), `categoria` (golpe, fake news, conteudo de IA ou nenhuma), `elementos_suspeitos` (lista), `explicacao` e `recomendacao`. A requisição usa `responseMimeType: "application/json"` para reforçar esse formato.

### Controles éticos no código

* Aviso permanente de que os resultados são gerados por IA.
* Verificação de dados sensíveis com confirmação (`okToSend`) antes de enviar texto ao chat ou à análise.
* Chat limitado a assuntos do Verifica+, sem pedir senhas, CPF ou dados bancários.
* Análise instruída a ignorar ordens escritas dentro do conteúdo analisado.

### Trechos desenvolvidos com auxílio de IA

A função `readFile` e o bloco `try/catch` do procedimento `analyze` tiveram auxílio maior de IA e estão sinalizados com comentários "ATENÇÃO" no código. Eles foram estudados, testados e ajustados pela equipe.

---

## Testes

O projeto não possui testes automatizados. A validação foi feita manualmente, na aplicação, com os cenários abaixo.

| Cenário | Resultado esperado |
| --- | --- |
| Clicar em Analisar com a chave vazia | Pede para colar a chave no campo do topo |
| Usar uma chave inválida | "Chave da API inválida ou sem permissão" |
| Clicar em Analisar sem texto e sem imagem | Pede para escrever um texto ou enviar uma imagem |
| Enviar um arquivo que não é imagem | Informa que o arquivo precisa ser uma imagem |
| Enviar uma imagem acima de 4 MB | Pede uma imagem menor |
| Digitar um CPF ou número de cartão no texto | Exibe a confirmação antes de enviar |
| Analisar um texto típico de golpe | Retorna risco, categoria, elementos suspeitos, explicação e recomendação |
| Desconectar a internet e analisar | "Sem conexão com a internet ou com o serviço" |
| Clicar em Falar e negar o microfone | Alerta orientando a conferir a permissão |
| Usar um navegador sem suporte a voz | Alerta orientando a usar Chrome ou Edge |
| Fazer uma pergunta fora do assunto no chat | O assistente recusa com gentileza |
