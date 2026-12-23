# Android TV e TV box: limpeza e velocidade

Guia e listas usados em dezembro de 2026 para acelerar seis aparelhos: uma TV JVC, uma Mi Box S, um Mi Stick, um Fire TV Stick, um tablet Fire e uma TV box genérica. Serve para repetir neles depois de uma atualização e para aplicar em outros aparelhos.

A causa da lentidão foi quase sempre a mesma: **falta de memória**, ocupada por anúncios, telemetria, tela inicial pesada e apps que sobem sozinhos. O processador estava ocioso nos que medimos.

- **Pessoa:** siga este README.
- **IA (Claude, Codex, Gemini etc.):** leia antes o [AGENTS.md](AGENTS.md).

## Resultados

| Aparelho | Memória disponível | Lista |
|---|---|---|
| TV JVC 2K (Android TV 11, 928 MB) | 213 → 332 MB | [jvc-2k-android-tv.txt](aparelhos/jvc-2k-android-tv.txt) |
| Xiaomi Mi Box S 2ª geração (Android 11, 2 GB) | 649 → 1.026 MB | [xiaomi-mi-box-s-2a-geracao.txt](aparelhos/xiaomi-mi-box-s-2a-geracao.txt) |
| Xiaomi Mi TV Stick (Android 9, 1 GB) | 193 → 308 MB | [xiaomi-mi-tv-stick.txt](aparelhos/xiaomi-mi-tv-stick.txt) |
| Fire TV Stick 4K 2023 (Fire OS 8, 1,7 GB) | 496 → 643 MB | [amazon-fire-tv-stick-4k-2023.txt](aparelhos/amazon-fire-tv-stick-4k-2023.txt) |
| Tablet Fire HD 10 2023 (Fire OS 8) | 945 → 1.304 MB | [amazon-fire-hd-10-2023.txt](aparelhos/amazon-fire-hd-10-2023.txt) |
| "TX3 Mini" com chip S912 (Android 7.1, 2 GB) | 763 → 1.171 MB | [tx3-mini-amlogic-s912.txt](aparelhos/tx3-mini-amlogic-s912.txt) |

"Depois" é, na maioria, com 3 a 5 minutos de ligado; "antes" é como o aparelho estava, às vezes ligado há horas. Parte do ganho vem do reinício.

O cabeçalho de cada lista diz o modelo exato, o que não mexer e os cuidados daquele aparelho.

## Repositórios de referência

As listas e o método vieram destes dois projetos, ambos com licença MIT. São eles que têm as ferramentas; este repositório guarda o que foi decidido e aprendido.

| Projeto | Para que serve | Versão usada |
|---|---|---|
| [gathin23/cleanyourtv](https://github.com/gathin23/cleanyourtv) | Android TV, Google TV e Fire TV: scripts, launcher leve e listas testadas por modelo | `e63c72080a417a129c555c1c275c7c733bf718ac` |
| [mrhaydendp/Fire-Tools](https://github.com/mrhaydendp/Fire-Tools) | Tablets Amazon Fire: lista de apps da Amazon que podem sair | `3a03e71b792878ec24d7118a6aeac0c7237a1431` |

Páginas do cleanyourtv que mais ajudam: [PROMPT.md](https://github.com/gathin23/cleanyourtv/blob/main/PROMPT.md) (procedimento completo), [REMOTE.md](https://github.com/gathin23/cleanyourtv/blob/main/docs/REMOTE.md) (aparelho em outra casa), [TROUBLESHOOTING.md](https://github.com/gathin23/cleanyourtv/blob/main/docs/TROUBLESHOOTING.md) e [examples/](https://github.com/gathin23/cleanyourtv/tree/main/examples) (listas por modelo).

## Passo a passo

Os comandos são para Windows (PowerShell), com git e Python 3 instalados. Em Linux e macOS, use os scripts `.sh` de mesmo nome.

### 1. Preparar o computador

```powershell
git clone https://github.com/rribeiro/android-tv-box.git
git clone https://github.com/gathin23/cleanyourtv.git
cd cleanyourtv
git checkout e63c72080a417a129c555c1c275c7c733bf718ac
py -3 -m venv tools\venv
tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt
```

O `git checkout` usa a mesma versão que testamos. Sem ele, você usa a mais nova.

Se o Windows recusar os scripts `.ps1`, libere só nesta janela: `Set-ExecutionPolicy -Scope Process RemoteSigned`.

### 2. Ligar a depuração no aparelho

- **Android TV / Google TV:** Configurações → Preferências do dispositivo → Sobre → clicar 7 vezes em **Build**. Voltar → Opções do desenvolvedor → **Depuração USB**.
- **Fire TV:** Configurações → Minha Fire TV → Sobre → clicar 7 vezes no nome do aparelho. Voltar → Opções do desenvolvedor → **Depuração ADB**.
- **Tablet Fire:** usa depuração sem fio com pareamento. Veja o cabeçalho da [lista dele](aparelhos/amazon-fire-hd-10-2023.txt).

Anote o IP do aparelho em Configurações → Rede.

### 3. Conectar

Na mesma rede Wi-Fi, a partir da pasta `cleanyourtv`:

```powershell
$env:TV_HOST = "<IP do aparelho>"
tools\venv\Scripts\python.exe -I tools\tv.py --probe
```

Aceite o aviso na tela do aparelho, marcando "Sempre permitir". Se ele estiver em outra casa, veja [acesso remoto](LICOES.md#acesso-remoto).

**Nunca abra a porta 5555 no roteador.** O ADB dá controle total do aparelho, sem criptografia.

### 4. Medir e guardar o estado atual

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py "getprop ro.product.model; getprop ro.build.fingerprint"
tools\venv\Scripts\python.exe -I tools\tv.py "grep -E 'MemTotal|MemAvailable|SwapFree' /proc/meminfo; df -h /data"
tools\venv\Scripts\python.exe -I tools\tv.py "ps -A -o RSS,NAME | sort -rn | head -20"
tools\venv\Scripts\python.exe -I tools\tv.py "pm list packages" > pacotes-antes.txt
tools\venv\Scripts\python.exe -I tools\tv.py "pm list packages -d" > desativados-antes.txt
tools\venv\Scripts\python.exe -I tools\tv.py "pm list packages -3" > instalados-antes.txt
```

Compare o modelo com o cabeçalho das listas em `aparelhos/`. Se for outro modelo, veja [aparelho sem lista](#aparelho-sem-lista).

### 5. Aplicar a lista, um lote por vez

Copie a lista para uma pasta fixa (por exemplo `minhas-listas`), deixe com `#` na frente as linhas dos lotes seguintes e aplique:

```powershell
tools\disable.ps1 -TvHost $env:TV_HOST ..\minhas-listas\<lista>.txt
```

Edite sempre o mesmo arquivo, sem mudar de pasta: o registro para desfazer é ligado ao caminho dele e ao IP do aparelho.

Depois de cada lote, confira a tela inicial, o controle, o Wi-Fi e um app de vídeo. Só então libere o próximo.

Antes, tire da lista o que a casa usa. Os itens que mais dependem de gosto:

| Se alguém usa | Não desative |
|---|---|
| Botão de microfone do controle | `com.google.android.katniss` |
| Transmitir do celular para a TV | `com.google.android.apps.mediashell` |
| Celular como controle remoto | `com.google.android.tv.remote.service` |
| Leitura de tela (acessibilidade) | `com.google.android.tts`, `com.google.android.marvin.talkback` |
| YouTube, Netflix, Prime Video | `com.google.android.youtube.tv`, `com.netflix.ninja`, `com.amazon.amazonvideo.livingroom` |

### 6. Trocar a tela inicial (Android TV e Google TV, Android 8 ou mais novo)

Foi um dos maiores ganhos. O launcher do cleanyourtv ocupou de 35 a 48 MB; os originais, de 85 a 360 MB. O APK compilado está em [launcher/](launcher/), com as instruções de instalação. Não serve para Fire TV, que não deixa trocar a tela inicial.

### 7. Bloquear o que sobe sozinho

Para um app que você usa, mas que não precisa rodar escondido (Globoplay, Netflix, YouTube, TiviMate):

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py "cmd appops set <pacote> RUN_ANY_IN_BACKGROUND ignore; cmd appops set <pacote> RUN_IN_BACKGROUND ignore; am force-stop <pacote>"
```

Ele abre normalmente. Para desfazer, troque `ignore` por `allow`.

### 8. Reiniciar e medir

```powershell
tools\venv\Scripts\python.exe -I tools\tv.py --reboot
```

Espere 5 minutos e repita a medição do passo 4. Confira também se algum app desativado voltou (`pm list packages -d`).

### 9. Fechar o acesso

Desligue a depuração no aparelho, revogue as autorizações e confira do computador:

```powershell
tools\venv\Scripts\python.exe -I tools\adb-closed.py $env:TV_HOST
```

Só vale quando a resposta disser que a porta está **fechada**. "Sem resposta" pode ser o aparelho desligado.

## Desfazer

```powershell
tools\restore.ps1 -TvHost $env:TV_HOST ..\minhas-listas\<lista>.txt
```

Com o mesmo computador, o mesmo arquivo e o mesmo IP, o script usa o registro que gravou em `~/.cleanyourtv` e volta ao estado de antes. Fora disso, inclusive ao usar as listas deste repositório nos seis aparelhos já limpos, ele religa a lista inteira; o cabeçalho diz o que já vinha desativado.

Um pacote só: `pm enable <pacote>`. Bloqueio do passo 7: os mesmos comandos com `allow`.

## Depois de uma atualização do sistema

Os apps desativados podem voltar. Para comparar e reaplicar:

```powershell
tools\venv\Scripts\python.exe -I tools\check.py ..\android-tv-box\aparelhos\<lista>.txt
```

Acrescente `--fix` antes do nome da lista para reaplicar. Onde o launcher leve não foi instalado, ponha no fim do comando o pacote da tela inicial: `com.amazon.tv.launcher` no Fire TV Stick, `com.amazon.firelauncher` no tablet, `com.oranth.tvlauncher` no TX3. No Fire TV Stick, restaure a lista **antes** de atualizar (motivo no cabeçalho dela).

## Aparelho sem lista

1. Procure o modelo em [examples/](https://github.com/gathin23/cleanyourtv/tree/main/examples) do cleanyourtv. Aparelhos com o mesmo chip e o mesmo fabricante da placa costumam ter os mesmos pacotes, mesmo com outra marca.
2. Veja como as outras listas tratam cada pacote do seu aparelho:
   ```powershell
   tools\venv\Scripts\python.exe -I tools\match.py pacotes-antes.txt
   ```
3. Monte a sua lista na ordem dos lotes: telemetria, anúncios e instaladores automáticos, recomendações, apps que a casa não usa e, por último, a tela inicial.
4. Pacote que você não reconhece: leia `dumpsys package <nome>` antes. Na dúvida, deixe ligado.
5. Guarde a lista em `aparelhos/`, com o mesmo cabeçalho: modelo, build, medição antes e depois, o que não mexer.

## Leia também

- [LICOES.md](LICOES.md): o que deu errado, por quê e como evitar. Inclui acesso remoto e ajustes de imagem e som.
- [IPTV.md](IPTV.md): comparação dos players testados e avaliados.
- [aparelhos/tx3-mini-rom.md](aparelhos/tx3-mini-rom.md): backup do firmware e troca de sistema da TV box S912 (avaliada, não feita).

## O que não está aqui, de propósito

Senhas, login e servidor da lista de IPTV, IPs da casa, nome do Wi-Fi, MACs, números de série e o backup do firmware do TX3, que contém chaves de fábrica. Não acrescente nada disso, mesmo com o repositório privado.
