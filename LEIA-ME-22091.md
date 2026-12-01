# Alt Flow — migração para GD 2.2091

Alvo: Windows 64 bits, Android 32 bits e Android 64 bits, usando Geode 6.x.

Este ZIP contém o código-fonte atualizado. Não é um mod `.geode` pronto para instalar.
A compilação e os testes dentro do jogo ainda precisam ser realizados.

## Gerar o mod pelo GitHub

1. Extraia este ZIP.
2. No seu repositório, substitua os arquivos pelos desta pasta, mantendo também a pasta `.github/workflows`.
3. Abra **Actions → Build Alt Flow → Run workflow** (um push também inicia a compilação).
4. Aguarde Windows, Android32, Android64 e Package builds ficarem verdes.
5. Baixe o artefato **Alt Flow** e extraia o arquivo `alternate.altflow.geode`.
6. Importe esse arquivo no Geode. No Windows, também é possível colocá-lo em `geode/mods` dentro da pasta do jogo.

Atualize o Geometry Dash para **2.2091** e use **Geode 6.x** nos dois aparelhos.
Não foi assumida compatibilidade com a 2.209 exata: os bindings do SDK 6.0.0 usam 2.2091 em ambas as plataformas.

## O que mudou

- SDK: 5.11.2 → 6.0.0; GD: 2.2081 → 2.2091; mod: v1.9.0 → v1.9.1.
- Inclusões explícitas dos cabeçalhos de configurações e da biblioteca padrão.
- Compilação explícita para Win64, Android32 e Android64.
- O artefato final só é disponibilizado depois da verificação das três plataformas e da versão do jogo.

Os hooks `handleButton`, `processCommands`, `setupHasCompleted` e `postUpdate`,
os campos de comandos enfileirados e a API dos atalhos foram conferidos nas fontes oficiais.
A lógica do assistente foi preservada; essa inspeção não substitui compilar e testar.

## Verificação no jogo

Em Windows e Android: abrir uma fase, abrir e fechar o painel pelo menu de pausa,
acionar o assistente por spam, parar o spam e conferir a devolução do controle.
Testar ship, wave, UFO e swing, reiniciar a fase e testar o modo prática.
No Windows, conferir também F5 e F7. Guardar qualquer log de erro da compilação ou de crash.

Referências: https://docs.geode-sdk.org/tutorials/migrate-v6
e https://github.com/geode-sdk/geode/releases/tag/v6.0.0
