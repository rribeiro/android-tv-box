# Instruções para IA

Você vai limpar ou acelerar um aparelho Android TV, Google TV, Fire TV ou tablet Fire que é de uso diário de uma família. Responda em português.

## Antes de começar

1. Leia o [README.md](README.md) (procedimento) e o [LICOES.md](LICOES.md) (erros já cometidos).
2. Leia o `PROMPT.md` e o `AGENTS.md` do [cleanyourtv](https://github.com/gathin23/cleanyourtv) na versão indicada no README. Use as ferramentas dele, não escreva outras. Para tablet Fire, veja também o [Fire-Tools](https://github.com/mrhaydendp/Fire-Tools).
3. Leia o cabeçalho da lista do aparelho em `aparelhos/`.

## Regras

- **Primeiro só leitura.** Conecte, leia modelo, memória, espaço, processos e pacotes. Apresente diagnóstico e plano. Mude só depois da aprovação do dono.
- **Confirme o modelo e o build** antes de aplicar uma lista. Nome comercial engana: o "TX3 Mini" daqui tem outro chip.
- **Desative, não desinstale.** `pm disable-user --user 0`. Desinstalar, apagar dados ou arquivos só para itens que o dono citou pelo nome.
- **Pergunte o que a casa usa:** streaming, microfone, transmitir do celular, acessibilidade, pendrive.
- **Um lote por vez,** com captura de tela, rede e controle conferidos entre eles.
- **Nunca digite senhas** (Wi-Fi, IPTV, contas). Preencha o resto, pare no campo da senha e peça ao dono. Aceitar termos de uso também é dele.
- **Nunca exponha a porta 5555 na internet** nem peça regra no roteador para isso.
- **Não baixe nem grave firmware** de fórum. Explique e deixe a gravação com o dono.
- **App desconhecido instalado por fora da loja:** mostre o que ele faz (inicia com o aparelho, instala apps, acessa a internet) e pergunte.
- **Meça antes e depois,** com 5 minutos de ligado nas duas vezes. Diga o que não foi medido ou testado.
- **Só diga que o ADB está fechado** quando a porta recusar a conexão. "Sem resposta" não prova nada.

## Ordem do trabalho

Conectar → ler → propor → aprovar → lotes 1 a 3 → launcher leve → protetor de tela → lotes finais → bloquear o que sobe sozinho → reiniciar → medir → fechar o ADB → registrar.

## Ao terminar

- Crie ou atualize a lista em `aparelhos/`, com as medições e os cuidados no cabeçalho.
- Acrescente ao `LICOES.md` só o que for novo e tiver sido comprovado. Separe o que você testou do que leu em algum lugar.
- Não grave senhas, login de IPTV, IPs, nome de Wi-Fi, MACs, números de série nem nomes de pessoas.
- Commit em português, só quando o dono pedir, sem linha de coautoria.
