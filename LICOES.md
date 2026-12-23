# Lições dos seis aparelhos

O que está marcado com **(relato)** veio dos projetos de referência e não foi testado aqui.

## Limpeza

| Situação | Causa | O que fazer |
|---|---|---|
| Fire TV: as imagens da tela inicial somem | `com.amazon.privacypassservice` desativado | Deixar ligado. Achado religando metade da lista por vez, com reinício a cada rodada |
| Fire TV: pacotes religados voltam desativados | O aparelho reiniciou antes de salvar (15 s) | Esperar 30 s e rodar `sync` antes de reiniciar |
| Fire TV: o menu lateral para de responder | Animações em 0,5 ou `com.amazon.ftvspatial` desativado **(relato)** | Animações em 1,0 e o pacote ligado |
| Google TV: o aparelho sai do Wi-Fi ao trocar a tela inicial | A rede salva pertence ao `setupwraith`; some quando ele é desativado **(relato)** | Antes, esquecer a rede e entrar de novo por Configurações. Feito assim, não caiu |
| Mi Box: Netflix e Prime Video voltam a cada boot, mesmo desativados | O `com.droidlogic`, do sistema, religa os dois | `pm uninstall --user 0 <pacote>`; volta com `cmd package install-existing <pacote>` |
| Mi Stick: a Netflix ainda sobe sozinha depois do bloqueio | O sistema a inicia, provavelmente pelo botão Netflix do controle | Aceitar: caiu de 175 para 84 MB |
| Desativar o receptor de boot de um app dá `SecurityException` | O Android não deixa o shell mexer em partes de apps da loja | Usar `cmd appops` (passo 7 do README) |
| `pm trim-caches` não libera nada | Não teve efeito no Fire OS nem no Mi Stick; funcionou na Mi Box | Limpar o cache app por app, em Configurações |
| Desativar não libera espaço | O app continua instalado | `pm clear` e remover as atualizações, se o dono concordar em perder os dados do app |
| Launcher leve não instala | Exige Android 8 (SDK 26) | Manter a tela original. Aconteceu na TV box com Android 7.1 |

**O que mais pesava:** tela inicial do Google TV (~360 MB), protetor de tela Ambiente (~300 MB), Assistente, fileiras de anúncio da Xiaomi (133 MB) e PatchWall (111 MB), atualizador da Xiaomi (76 a 111 MB), Netflix escondida (118 a 175 MB).

**cPlayer:** aparecia em quase todos, instalado por fora da loja. Sobe com o aparelho e fica rodando: na TV, uns 80 MB, mais 90 MB de um navegador embutido. Também pede permissão para instalar outros apps. O dono mandou remover.

**Quando a causa não é óbvia:** guarde a lista atual, religue tudo e reinicie. Se o defeito sumir, ele está na lista: religue por metades até achar. Confira antes de cada reinício quantos pacotes estão desativados (`pm list packages -d`).

## Acesso remoto

Para um aparelho em outra casa, use uma VPN pessoal (Tailscale). **Não abra porta no roteador.** Aqui, regra de porta e DMZ nem funcionaram, porque a operadora usa CGNAT.

**Opção 1, Tailscale no aparelho:** funcionou na TV e na Mi Box. Ele ocupa memória, então saia dele no fim. Para voltar sozinho após reiniciar: `settings put secure always_on_vpn_app com.tailscale.ipn`. Ao terminar: `settings delete secure always_on_vpn_app`.

**Opção 2, celular Android como ponte:** funcionou com todos os outros, sem instalar nada neles.
1. Celular na **mesma rede Wi-Fi** do aparelho, carregando, com o Tailscale ligado.
2. No app: Settings → Subnet routing → adicionar `<IP do aparelho>/32`.
3. No painel do Tailscale: Machines → celular → Edit route settings → aprovar a rota.
4. Conectar pelo IP local do aparelho.
5. Ao terminar, remover a rota do app e do painel.

Cuidados:
- Trocar a rota para outro aparelho corta o anterior no meio do trabalho.
- Mover o celular derrubou uma cópia grande. Perto do roteador, a velocidade foi de 0,5 para 3 MB/s.
- Casa com roteador mesh pode ter duas redes. Se o IP do aparelho for de outra faixa, a rota não o alcança.

**Lendo o teste de porta:** *recusada* = o aparelho respondeu e a porta está fechada; *sem resposta* = o pedido nem chegou.

## Fechar o ADB

| Aparelho | Como fechou |
|---|---|
| TV JVC, Mi Box, TX3 | `settings put global adb_enabled 0`. No TX3, conferido também depois de reiniciar |
| Mi Stick | Desligar a chave geral das Opções do desenvolvedor e reiniciar |
| Fire TV Stick | Pelo controle: Opções do desenvolvedor → Depuração ADB |
| Tablet Fire | `adb_enabled 0` e `adb_wifi_enabled 0` |

Uma TV box genérica pode vir com ADB como root e sem pedir autorização, como o TX3 daqui: qualquer aparelho da rede entra nela.

## Loja de apps no Fire TV

- **Play Store:** não instalamos. O Google Play Services ocuparia de 200 a 300 MB o tempo todo (estimativa).
- **Aurora Store:** baixou Televizo e TiviMate direto do Google Play, e os dois abriram.
- **App que verifica licença pelo Google Play não abre.** Aconteceu com o XCIPTV 7.0: "Check that Google Play is enabled".
- **Cópias:** a busca por "IPTV Smarters" só mostrou apps de outros desenvolvedores. O original não estava mais na loja. Confira o desenvolvedor antes de instalar.

## Imagem e som (TV JVC)

Sugestões gerais, pelo controle, sem ADB. Não foram medidas.

- **Ajustes que voltam sozinhos:** a TV pode estar em modo loja. Troque para "Casa".
- **Imagem:** modo Filme ou Padrão, cor Quente ou Normal, nitidez de 0 a 20%, redução de ruído baixa, contraste dinâmico desligado.
- **Som:** modo Filme ou Padrão, graves um pouco abaixo, realce de voz ligado se houver.
- **Vídeo:** rede de 5 GHz ou cabo. Nenhum ajuste corrige um canal mal comprimido.
