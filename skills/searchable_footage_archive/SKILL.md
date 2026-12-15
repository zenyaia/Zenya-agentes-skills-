# Searchable Footage Archive

Origem: adaptado em 2026-12-15 a partir de octimot/StoryToolkitAI, commit 91ab42b, licença GPL-3.0. Original só para leitura em `~/workspace/agent-skills-import/src7/storytoolkitai/`; nenhum código copiado ou executado.

Use para transformar gravações acumuladas em arquivo pesquisável: transcrever, indexar cenas e falas, buscar por sentido (não só palavra exata) e montar seleções que voltam para a edição. O que acrescenta: nenhuma skill atual indexa o acervo; `shorts_extraction` pontua um vídeo por vez e `codebase_knowledge_graph` mapeia código, não gravação.

## Indexar uma vez, achar sempre
- Cada gravação entra com transcrição com tempos, locutores, descrição de cena e metadados (data, tema, quem aparece, direito de uso). Índice é arquivo local consultável, não memória solta.
- Busca por sentido: "momento em que ele fala do funil" encontra a fala mesmo sem a palavra exata; resultado devolve trecho com tempo de entrada/saída pronto para cortar.
- Perguntas e respostas detectadas viram marcadores; grupos de trechos por tema viram pauta reutilizável.

## Da busca para a edição
- Seleção montada a partir da busca sai como lista de trechos (arquivo, entrada, saída, motivo) e, quando o destino pede, EDL/XML para o editor — sem reexportar o acervo inteiro.
- História montada só com fala real gravada: nada de costurar frase que a pessoa não disse; corte respeita sentido e contexto.
- Dado de cliente no acervo fica local, com acesso mínimo; transcrição não vai para nuvem sem decisão do usuário.

## Limits
- Só método adaptado: não instalar a ferramenta original nem conectar LLM pago sem decisão expressa; índice e busca locais, custo zero.
- Busca semântica sugere, humano confirma: trecho fora de contexto não entra em peça pública sem conferência.
- Não publicar seleção sem aprovação; arquivo pesquisável não é autorização de uso de imagem/voz.
