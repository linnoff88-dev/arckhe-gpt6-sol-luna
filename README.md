# GPT-6 Sol & Luna — Observatório ARCKHÉ AI

Pesquisa do lançamento de 22/09/2026, comparações e planejamento de integração.

**[Abrir guia e simulador](https://linnoff88-dev.github.io/arckhe-gpt6-sol-luna/guia/index.html)**

**Idiomas:** [Português](https://linnoff88-dev.github.io/arckhe-gpt6-sol-luna/guia/index.html) · [English](https://linnoff88-dev.github.io/arckhe-gpt6-sol-luna/guia/en/) · [Español](https://linnoff88-dev.github.io/arckhe-gpt6-sol-luna/guia/es/)

![Capa GPT-6 Sol e Luna](capa/capa.png)

## Entregas

- Análise em português, inglês e espanhol com 11 referências oficiais e recomendações ARCKHÉ AI identificadas.
- Gráfico de preços e três avaliações selecionáveis, com esforço e metodologia.
- Calculadora de texto: entrada comum, leitura/gravação de cache, contexto longo, modalidade e roteamento/revisão.
- Gerador local de JSON para Responses; não envia requisições.
- Plano para atendimento, busca, bots, conteúdo, WebMCP e mídia.
- Dados editáveis em `data/research.json` e exportações CSV.

## Executar

```sh
python3 -m http.server 8080
# http://localhost:8080/guia/
node scripts/verify.mjs
```

HTML/CSS/JavaScript sem build ou dependências de runtime. Fontes Google têm fallback local. Nenhuma chave de API é necessária. O conteúdo de `data/research.json` também está embutido no HTML para funcionar sem fetch; o verificador acusa divergências.

## Limites

Os benchmarks são publicados pela OpenAI, não reproduzidos neste projeto. O simulador estima custo de tokens; não mede qualidade nem latência, nem inclui ferramentas e mídia. Exemplos de API foram revisados contra documentação, mas não executados com uma chave. Nenhuma integração de produção foi ativada.

Capa gerada na ferramenta de imagem embutida do Codex, com pedido de GPT Image 2.5; o retorno e os metadados não expõem a subversão. Não é possível certificar 2.5. Prompt e proveniência em [docs/imagem.md](docs/imagem.md).

Versão: **1.1.1**. Pesquisa consultada em **2026-09-22**.

## Manutenção multilíngue

Fonte editorial: `i18n/source/pt.html`; textos e traduções revisadas em `i18n/source/pt.json` e `i18n/translations/{en,es}.json`. Chaves são hashes do texto original; textos novos exigem tradução explícita. Não editar as páginas geradas diretamente.

```sh
python3 scripts/build-i18n.py
node scripts/verify.mjs
```

O gerador compartilha estrutura, lógica e imagens. Traduz conteúdo, acessibilidade, metadados, notas dos gráficos, validações e exemplos. Mantém os IDs de modelos, endpoints, chaves JSON e valores de benchmark. A troca de idioma preserva a seção e os campos do simulador na mesma aba. A URL determina o idioma; não há redirecionamento automático.

As exportações de dados usam identificadores estáveis; o README e os documentos técnicos do repositório permanecem em português. A tradução não atualiza a pesquisa original de 22/09/2026. Nenhuma API de tradução foi chamada: custo de API de tradução US$ 0; consumo do agente não medido.
