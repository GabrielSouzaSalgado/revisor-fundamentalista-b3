# Revisor Fundamentalista de Ações da B3 (MVP)

MVP educacional que revisa ações da B3 com análise fundamentalista e **3 serviços de IA** integrados.
Feito apenas com HTML, CSS e JavaScript puro (um único arquivo, sem build e sem backend).

**Autor:** Gabriel Souza Salgado
**Aplicação publicada:** https://github.com/GabrielSouzaSalgado/revisor-fundamentalista-b3/

> Aviso: os resultados são gerados por IA, podem conter imprecisões e **não constituem recomendação de compra ou venda de valores mobiliários**.

## O que o app faz
Você informa (ou extrai de um print) os indicadores de uma ação (ticker, cotação, Dividend Yield, P/L, P/VP, ROE, Dívida Líquida/EBITDA) e o app calcula:
- **Preço Teto (Bazin/Barsi):** `DPA / 6%`, com DPA derivado de `cotação × DY`, e a **margem de segurança** em relação à cotação.
- **P/VP** e **P/L** (informados ou calculados a partir de VPA e LPA).
- **Selos automáticos:** pagadora de dividendos, lucrativa, abaixo/acima do Preço Teto, desconto/ágio patrimonial.

## Serviços de IA utilizados
Todos usam a **Gemini API (Google AI Studio)**, chamada direto do navegador.

| # | Serviço | Tipo de IA | Uso no app |
|---|---------|-----------|-----------|
| 1 | Leitura de imagem | Visão computacional (multimodal) | Extrai os indicadores de um print de Fundamentus, Status Invest ou RI e preenche os campos |
| 2 | Parecer fundamentalista | LLM (geração de texto) | Gera interpretação do Preço Teto e do P/VP, justificativa dos selos, pontos fortes e riscos |
| 3 | Resumo em áudio | Síntese de voz (TTS) | Narra o resumo executivo e exibe um player de áudio |

Modelos (com fallback automático, em `app` → constantes `TEXT_MODELS` e `TTS_MODELS`): `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-2.5-flash` (visão e texto) e `gemini-3.8-flash-lite-tts`, `gemini-3.8-flash-tts`, `gemini-2.5-flash-preview-tts` (voz).

Cada serviço tem seu próprio `try/catch`, indicador de carregamento e mensagem de erro específica. Se um falhar (por exemplo, o áudio), os demais resultados continuam visíveis.

## Como configurar e executar
1. Gere uma chave em https://aistudio.google.com/apikey (camada gratuita).
2. Abra o app publicado (link acima) **ou** baixe este repositório e abra o `index.html` no navegador.
3. Cole a chave no campo do topo, clique em **Salvar na sessão** e depois em **Testar conexão**.
4. A chave fica só em `sessionStorage` (some ao fechar a aba) e pode ser apagada em **Limpar chave**. Ela nunca é gravada no código.

Se abrir o arquivo localmente e aparecer "Falha de rede", rode um servidor simples na pasta (`python -m http.server 8000`) e acesse `http://localhost:8000`.

## Como testar
- **Visão:** envie um print de indicadores e clique em *Ler dados da imagem*. Confira os campos e marque a caixa de revisão humana.
- **Texto:** exemplo: `BBAS3`, cotação 28, DY 10, P/L 5, P/VP 0,9 → Preço Teto R$ 46,67 e margem de 40%. Clique em *Gerar parecer*.
- **Voz:** clique em *Ouvir Resumo Executivo*.
- **Histórico:** clique em um ticker da barra lateral para recarregar tudo sem nova chamada à API.

## Uso ético de IA e controles na interface
- Banner permanente de transparência e isenção.
- **Guardrail de escopo:** recusa pedidos de garantia de lucro, manipulação de mercado, consultoria personalizada ou assuntos fora da B3 (filtro local + instrução no prompt do sistema).
- **Detector de dados pessoais (PII):** bloqueia o envio se houver CPF, e-mail, telefone ou conta bancária nas observações.
- **Revisão humana:** dados extraídos de imagem exigem confirmação antes de gerar o parecer.
- Chave de API nunca fixa no código.

## Limitações
- Os selos usam os indicadores atuais (DY e P/L), não o histórico de anos de dividendos ou prejuízos.
- Os números lidos por IA podem errar; sempre confira com a fonte.
- A camada gratuita tem limites de uso e os modelos podem ficar sobrecarregados; o app tenta modelos alternativos e explica cada falha.

## Uso de IA no desenvolvimento
O código foi desenvolvido com apoio do **Claude (Anthropic)** a partir de um prompt de especificação escrito por mim. A IA gerou a primeira versão e as correções iterativas (troca de provedor, tratamento de erros, ajustes de campos e selos). Eu testei o app, defini as mudanças e revisei o resultado.

## Estrutura
```
index.html   # aplicação completa (HTML + CSS + JS)
README.md
.gitignore
```
