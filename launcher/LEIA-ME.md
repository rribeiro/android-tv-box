# Launcher leve

`app-release.apk` é o launcher do [cleanyourtv](https://github.com/gathin23/cleanyourtv) (`com.gathin.tvhome` 3.7), compilado em 10/12/2026 do commit `e63c720`, sem alterações. Foi instalado na TV JVC, na Mi Box e no Mi Stick. Exige Android 8 e não pede acesso à internet.

SHA-256: `fea2ddb364f98b980c6de99586eb5999588caa65309ae1e971d13d95c496746e`

## Instalar

Na pasta `cleanyourtv`, com `$env:TV_HOST` definido:

```powershell
New-Item -ItemType Directory -Force launcher\app\build\outputs\apk\release
Copy-Item ..\android-tv-box\launcher\app-release.apk launcher\app\build\outputs\apk\release\
$env:SKIP_BUILD = "1"
launcher\build-and-install.ps1 -TvHost $env:TV_HOST
```

- **Sticks da Xiaomi:** acrescente `-HomeKeyService`, senão o botão Início não abre o launcher.
- **Google TV:** antes, refaça o Wi-Fi (veja [LICOES.md](../LICOES.md#limpeza)).
- O script confirma que o launcher virou a tela inicial e só então desativa a original. Não inverta essa ordem.

Troque o protetor de tela **antes** de desativar o original (`backdrop` ou `dreamx`):

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py "settings put secure screensaver_components com.gathin.tvhome/.ClockDream; settings put secure screensaver_default_component com.gathin.tvhome/.ClockDream"
```

## Atualizar

Este APK foi assinado com uma chave de teste criada na compilação. Uma versão compilada em outro computador não instala por cima: religue a tela original (`pm enable <pacote>`), desinstale o launcher e instale o novo. Para compilar: `tools\docker-build.ps1` no cleanyourtv, que precisa só do Docker (cerca de 1,5 GB).

## Licenças

Código sob MIT (`LICENSE-cleanyourtv.txt`), fonte sob OFL (`FONT-LICENSE-OFL.txt`) e ícones Fluent Emoji (`ICONS-LICENSE-FLUENT-EMOJI.txt`).
