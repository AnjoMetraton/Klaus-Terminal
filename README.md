# Klaus Terminal

Terminal completo para Android, com ambiente Linux rodando direto no aparelho — tudo em um único APK.

## Funcionalidades

- **Terminal Linux no Android** — shell completo, sessões, teclas extras e execução de ferramentas do dia a dia
- **Navegador interno** — com automação headless via `oc-browser`: o modelo/agente navega, lê páginas, clica, digita e tira screenshot **sem trocar a sua tela**
- **X11 integrado** — Termux:X11 embutido no mesmo APK, sem app separado
- **Root e Shizuku opcionais** — suporte a KernelSU/APatch/Magisk e Shizuku quando disponíveis; funciona normalmente **sem root e sem Shizuku**
- **Comandos `termux-*` integrados** — bateria, clipboard, Wi-Fi, sensores, lanterna, notificações, localização e mais, sem precisar do app Termux:API
- **Temas** — OLED, Neon, Midnight, Sakura e Floresta recolorindo barra superior, FAB, teclas extras e configurações
- **Personalização** — imagem de fundo opcional (instalação limpa começa sem fundo), fontes JetBrains Mono, Hack e Droid Sans Mono
- **Painel de configurações** — permissões, armazenamento, otimização de bateria, microfone/câmera e localização em um só lugar
- **Interface em português (pt-BR)** e tela inicial única com ícone e carregamento animado

## Instalação

1. Baixe o APK em **Releases** e instale no aparelho (Android arm64, 64-bit).
2. Abra o Klaus Terminal.
3. Na primeira abertura, rode **klaus-install** e **espere a instalação finalizar** — é só isso.

Depois é só abrir o terminal e usar. Para reinstalar ou atualizar a base depois, rode `klaus-install` novamente no terminal e aguarde concluir.


## OpenCode

Para usar o OpenCode no terminal, execute:

```sh
opencode
```

Para ativar o modo Klaus na sessão, use o comando `/klausmode (sua mensagem na frente)`.
