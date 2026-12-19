# Bird Isle • Releases

Distribuição pública do Bird Isle. Aqui ficam as builds compiladas, o manifesto `update.json` e os arquivos que o launcher baixa.

## Jogar
Baixe o **[Bird Isle Launcher](https://github.com/firedrag1010/bird-isle-launcher/releases/latest/download/BirdIsleLauncher.exe)**, coloque numa pasta e abra. Ele instala o jogo e baixa as atualizações sozinho.

## Como uma versão é publicada
1. O código do jogo fica no repositório privado `bird-isle`.
2. O workflow **Publicar versão do jogo** baixa esse código (deploy key só de leitura), compila com o Electron e roda `tools/publicar.mjs`.
3. `publicar.mjs` calcula o SHA-256 de cada arquivo da build e cria a release `vX.Y.Z` com:
   - `update.json`: versão, notas e a lista de arquivos (caminho, SHA-256, tamanho, URL);
   - um `<sha256>.gz` para cada arquivo **novo ou modificado**. Arquivos iguais aos da versão anterior continuam apontando para a release onde já estão.
4. A release é criada como rascunho, recebe todos os arquivos e só então vira a mais nova (o launcher nunca vê uma versão pela metade).
5. `update.json` também é guardado na raiz deste repositório.

> Não apague releases antigas: as mais novas reaproveitam os arquivos delas.

## Formato do update.json
```json
{
  "jogo": "Bird Isle",
  "versao": "0.3.0",
  "executavel": "Bird Isle.exe",
  "notas": "...",
  "anterior": "0.2.0",
  "arquivos": [
    { "caminho": "resources/app/web/game.js", "sha256": "…", "tamanho": 123, "url": "https://github.com/…/<sha256>.gz", "gz": true }
  ]
}
```
