# Catálogo do acervo criativo do Hub Jarvis

Metadados públicos do acervo de mídia, templates, personagens e fluxos do ecossistema OpenBot.
**Nenhum arquivo de mídia está neste repositório.** Só descrições: caminho relativo dentro de `Shared`, tipo, tamanho, entidade, status declarado e proveniência.

## Arquivos

- `resumo.json` — leitura rápida para o Hub: contagens por tipo, templates, personagens, anúncios, recursos, relações e grupos por entidade.
- `catalog.json` — lista completa de arquivos com metadados compactos (sem hash e sem caminho absoluto).

## O que os campos significam

- `publication`: `publicavel` indica que o arquivo pode ser exibido quando houver hospedagem; `interno` indica que só o metadado é público.
- `provenance`: origem registrada de como a mídia foi criada. `não registrada` significa que não há registro de job — não é acusação nem aprovação.
- `review`: status do arquivo lido do nome ou da pasta. **Status inferido não equivale a aprovação.**
- `relations[].evidence_status`: `comprovado`, `relatado_não_verificado` ou `não registrado`.

## Como é gerado

No workspace do Jarvis:

```
python -m acervo_hub.gerar_catalogo
python -c "..."  # copia hub-acervo-publico.json -> catalog.json e hub-acervo-resumo.json -> resumo.json
```

Fontes: inventário reconciliado em `Shared/orquestracao/modelos/evidencias/`, `Shared/personas/*/book.json` e o registro curado em `acervo_hub/dados/`.

## Limites declarados

- Cobre as raízes varridas pelo inventário, não o computador inteiro.
- Não inclui fotos originais de vendedor, capturas de usuário, insumos de entrada, ferramentas externas e cópias de transferência.
- Aprovação formal só aparece quando existe registro; a ausência é declarada, não presumida.
