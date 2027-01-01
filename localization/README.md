# MixedGame: EN / PT-BR localization

This translation of LightBlueCube's MixedGame (original upstream snapshot f4bbe79a) preserves the original source history, copyright notices, license, identifiers, configuration, and gameplay values. It does not replace original Chinese resource files. The catalog `mixedgame_zh_en_ptbr_catalog.json` contains every distinct Chinese script fragment, its English and Brazilian Portuguese translations, and the implementation status.

The client reports its own language through the custom localization resource and the allowlisted `lb_mg_set_language en|pt` command. The server selects EN by default; a player running the mod in Portuguese receives PT-BR for supported per-player HUD and chat messages after reporting a language. For shared native world/NPC/weapon labels, global broadcasts and other contexts without a verified per-player localization route, English is retained and the PT-BR equivalent is catalogued. Connection-time text can be in English until the handshake completes. Non-EN/PT languages fall back to EN.

Validation: all 791 distinct Chinese script fragments have both translations; 83 original script files inspected/modified, 925 text substitutions (including commented-out blocks), no remaining Han characters in tracked .nut/.gnut files. 177 distinct direct per-player messages and 278 distinct template messages; remaining contexts are documented rather than claiming unverified localization. Some fragment statuses overlap.

The Squirrel runtime has **not** been executed or compiled in Titanfall 2. Before deployment, create a test MP server with MixedGame installed client-side, use one EN and one PT client, inspect initialization and script logs, verify both language reports and observe HUD/chat, especially before and after respawn. Run original gameplay checks and compare score/wave behavior, never use the modified source in the active game installation before this test.

# Localização EN / PT-BR

Esta tradução do MixedGame de LightBlueCube (snapshot original f4bbe79a) preserva o histórico original, créditos, licença, identificadores, configurações e valores de jogo. Os recursos originais em chinês são preservados. O catálogo `mixedgame_zh_en_ptbr_catalog.json` contém cada trecho chinês distinto dos scripts, sua tradução para inglês e português brasileiro e o estado da implementação.

O cliente informa seu próprio idioma por um recurso de localização, com o comando permitido `lb_mg_set_language en|pt`. O servidor usa EN por padrão. O jogador com o mod no idioma português recebe PT-BR em mensagens de HUD/chat compatíveis depois de informar seu idioma. Rótulos nativos compartilhados de mundo/NPC/arma, transmissões globais e contextos sem rota comprovada de localização por jogador permanecem em inglês, com tradução PT-BR no catálogo. Mensagens iniciais podem aparecer em inglês antes da comunicação do idioma. Idiomas fora de EN/PT recorrem ao inglês.

Validação estática: 791 trechos chineses distintos com ambas as traduções; 83 scripts originais inspecionados/alterados e 925 substituições textuais (incluindo blocos comentados). Nenhum caractere Han restante nos .nut/.gnut rastreados. 177 mensagens diretas por jogador e 278 modelos distintos, outros contextos documentados sem afirmar suporte não verificado. Alguns estados de fragmento se sobrepõem.

**Não houve execução ou compilação do Squirrel em Titanfall 2.** Antes de implantar, testar em servidor MP separado com MixedGame instalado nos clientes: um cliente EN e outro PT, conferir logs de inicialização/compilação, o envio do idioma e textos no HUD/chat antes e depois de renascer. Repetir verificações de gameplay, pontuação e ondas. Não aplicar à instalação ativa sem testar.

Original project: https://github.com/LightBlueCube/MixedGame and prior upstream authors as recorded in the original ReadMe and LICENSE.

Localization / Localização: Major Boss / willrauber7-ai, assisted by Dory. Original authorship and the MIT license are retained / Autoria original e licença MIT preservadas.
