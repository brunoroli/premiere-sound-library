# BRN Sound Effects

BRN Sound Effects — painel (plugin UXP) para o Adobe Premiere Pro: biblioteca de músicas e efeitos sonoros com categorias, e clique para colocar direto na timeline.

## Versão 1.0.0

### O que o painel faz
- **Biblioteca** da sua pasta (ex.: "SFX e Trilhas" no Google Drive): cada pasta vira uma categoria; lembra a pasta entre aberturas.
- **Tela inicial**: "Usados recentemente" no topo + cards (⭐ Favoritos, 🕘 Recentes, Todos e cada categoria).
- **Busca** por nome e filtro **Curto / Médio / Longo** (≤1s, ≤3s, >3s), com a **duração** de cada som.
- **▶ Preview** no Source Monitor (toca no primeiro clique; ■ para parar). Clicar no card também toca.
- **+ Coloca na timeline** no playhead:
  - **Faixa livre (automático, padrão):** a partir da faixa escolhida (padrão A3), usa a primeira faixa sem clipe no trecho; se todas estiverem ocupadas, cria uma faixa nova.
  - Ou "Sempre na faixa" (sobrescreve / empurra clipes).
- **☆/★ Favoritar** direto no painel; sons da pasta "Preferidos" já são favoritos.
- **🔊 Volume (dB)** aplicado ao som inserido (−18 a +6 dB).
- **Layout compacto** que se ajusta ao painel: grade com várias colunas em painel largo e rolagem.
- Favoritos e recentes ficam em **`.soundlibrary.json`** na pasta da biblioteca (sincroniza pelo Drive entre Mac e Windows).

### Requisitos
- Premiere Pro com suporte a plugins UXP (25.6 ou mais novo; testado na versão atual no Mac).
- **Google Drive:** a pasta da biblioteca precisa estar **"Disponível off-line"**.

### Instalar de vez (.ccx)
1. Na **UXP Developer Tool**: Add Plugin → `plugin/manifest.json` → nos **"..."** → **Package** → salve o `.ccx`.
2. Feche o Premiere e dê **dois cliques no `.ccx`** (o Creative Cloud instala; pode avisar que o plugin não é verificado — é normal para uso próprio).
3. Remova o plugin da UXP Developer Tool (Remove) para não ficar duplicado.
4. No Premiere: menu **Window** → BRN Sound Effects. Encaixe o painel onde quiser.

### Desenvolvimento
Para testar mudanças sem instalar: UXP Developer Tool → Add Plugin → `plugin/manifest.json` → **Load** (temporário: some ao fechar o Premiere).

### Ainda não testado / limitações conhecidas
- **Windows:** o código foi feito para os dois sistemas, mas só foi testado no Mac.
- **Faixas travadas (cadeado):** a API não informa, então o modo automático não consegue pulá-las.
- **Preview dentro do painel** (sem Source Monitor): desligado (`PANEL_PREVIEW = false`) — no Premiere o player do painel ficou mudo com WAV.

## Estrutura

```
plugin/
  manifest.json   configuração do plugin (nome, permissões, versão mínima do Premiere)
  index.html      interface do painel
  main.js         lógica: biblioteca, abas/busca, preview, faixa livre, volume, favoritos/recentes
```
