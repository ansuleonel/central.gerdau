# Central de Ferramentas | Gerdau

Central 11.85 · Programa para Windows 1.3.4 · 31/12/2026

## Notas na área de trabalho do Windows (1.2.0)
A barra e as notas externas usam o próprio Bloco de Notas da Central.
- Barra recolhida com contador, microfone, `+`, acesso rápido (copiar e lixeira) e expansão.
- Notas com fixar, expandir, minimizar, excluir, formatação, microfone, cores e lembrete.
- O ícone de casa abre a Central e o de energia encerra. A barra e as notas seguem o tema da Central. Fechar a janela da Central apenas a esconde.
- Arraste a barra pelos pontos e a nota pelo topo; redimensione por qualquer borda ou canto. No Windows 10 as notas têm cantos retos.

A validar no Windows: recorte e arraste da barra, microfone, diálogos e lembretes (podem se repetir entre janelas).

## Versão instalável para Windows
A Central agora pode ser instalada como programa no Windows 64 bits.
A janela e a integração com o Windows são feitas em Rust; as ferramentas continuam
sendo o HTML/JavaScript da Central, exibido pelo Microsoft Edge WebView2.

- Instalação por usuário, sem administrador, com atalhos e desinstalador.
- Uma instância por vez.
- Links externos abrem no navegador padrão.

### Como instalar ou atualizar
1. Faça um backup dos dados pela própria Central.
2. Feche o programa e execute `Instalar_Central_Gerdau_1.3.4.exe`.
3. Se vinha usando no navegador, importe o backup: os dados não migram sozinhos.

Requer o WebView2 Runtime (já presente no Windows 11 e na maioria dos Windows 10).
O instalador não tem assinatura digital e pode ser bloqueado pelo SmartScreen ou
pela política da empresa; nesse caso, procure a TI.

Dados do usuário: `%LOCALAPPDATA%\CentralFerramentasGerdau`

### A validar no Windows
O programa ainda não foi testado em Windows durante a geração. Confira instalação,
salvamento de notas, backup, downloads, copiar/arrastar e o ditado por microfone
(que pode não funcionar no WebView2).

## Histórico
- **11.85 / 1.3.4:** campo de escrita sem contorno azul.
- **11.84 / 1.3.3:** cada nota aparece em um só lugar: aberta na área de trabalho, fica oculta no mural da Central.
- **11.83 / 1.3.2:** abertura, exclusão e posição das notas; barra estável.
- **11.82 / 1.3.1:** correção da faixa abaixo da barra minimizada.
- **11.81 / 1.3.0:** barra horizontal (até 5 notas e “+N”) e minimizar a barra. O traço minimiza; clique no botão pequeno para restaurar.
- **11.80 / 1.2.2:** arraste, redimensionamento pelas bordas e suavização.
- **11.79 / 1.2.1:** tema escuro, bordas e botões das janelas externas corrigidos.
- **11.78 / 1.2.0:** barra e notas externas iguais às originais.
- **11.77 / 1.1.0:** barra e notas flutuantes na área de trabalho.
- **11.76 / 1.0.2:** versão instalável documentada nas notas da Central e neste README.
- **1.0.1:** ícones da barra de notas visíveis no tema escuro.
- **1.0.0:** primeira versão instalável.

## Para desenvolvedores: gerar o instalador (no Windows)
1. Instale o Rust (rustup), o MinGW-w64 (com `windres`) e o NSIS.
2. `rustup target add x86_64-pc-windows-gnu`
3. Edite `assets/central.html`. Registre a mudança em "Sobre a Central" (bloco
   `aboutReleases`), atualize o número da versão no HTML e neste README.
4. Atualize a versão em `Cargo.toml` e `VER` em `installer\installer.nsi`.
5. `cargo build --release --target x86_64-pc-windows-gnu`
6. Copie `WebView2Loader.dll` (em `target\...\build\webview2-com-sys-*\out\x64`)
   para `target\x86_64-pc-windows-gnu\release`.
7. `makensis installer\installer.nsi`
