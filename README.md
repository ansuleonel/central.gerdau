# Central de Ferramentas | Gerdau

Aplicação web em um único arquivo HTML que reúne consultas, geradores de texto e utilitários do dia a dia em uma só tela.

**Versão:** 11.66

## Funcionalidades

| Área | Ferramenta | O que faz |
|---|---|---|
| Consultas | Consulta de Bancos | Busca instituições por nome, código COMPE ou código SSG |
| Consultas | Consulta de Materiais | Pesquisa materiais por código SAP, descrição e siglas |
| Geradores | Gerador de Coleta | Monta o texto de solicitação de coleta |
| Geradores | Gerador de NFA | Gera o texto da solicitação de Nota de Apanha |
| Geradores | Gerador de Adiantamento | Gera os dados de solicitação de adiantamento |
| Operacional | Chamados com NFs | Preenche o desdobramento de várias notas fiscais e gera um Excel (.xlsx) |
| Utilitários | Quebra de Linha | Organiza códigos em um por linha para consulta no SAP |
| Utilitários | Bloco de Notas | Mural de notas com fixar, minimizar e lixeira |
| Utilitários | Calculadora | Operações básicas e porcentagens |

Também inclui tema claro/escuro, layout compacto, menu recolhível, dock flutuante de notas (`Alt+D`) e aviso de backup.

## Como usar

1. Baixe o arquivo `Central_de_Ferramentas_Gerdau.html`.
2. Abra no navegador (Chrome ou Edge recomendados).

Não é necessário instalar nada nem ter um servidor.

## Dados e backup

Os dados ficam salvos no `localStorage` do navegador, no próprio computador. Limpar os dados do navegador, trocar de máquina ou de navegador faz com que eles não apareçam.

- Exporte um backup com frequência (a Central avisa quando a última exportação tem mais de 7 dias).
- A Consulta de Bancos permite exportar CSV e JSON e importar Excel e JSON.
- A Consulta de Materiais permite exportar CSV e importar JSON.

## Tecnologias

- HTML, CSS e JavaScript puro
- [JSZip](https://github.com/Stuk/jszip), incorporado ao arquivo, para leitura e geração de planilhas

## Notas de versão

### v11.66 – 30/12/2026

Notas: botão de microfone para ditar em português na nota e na barra de notas. Requer navegador compatível; o áudio pode ser processado online.

### v11.65 – 30/12/2026

- Início: novo painel com rascunho de nota fiscal, últimas notas e atalhos; cartões de módulos e indicadores removidos; destaque para backup pendente.
- Menu lateral: busca, setas e alinhamento ajustados; atalhos de teclado (/, Enter e Esc); favoritos removidos.
- Quebra de Linha: botão Copiar resultado, aviso de itens inválidos, remoção de duplicados, contador e opção de desfazer a limpeza.
- Abrir em janela: nova tela no padrão da Central, com o botão Ir para a janela.
- Notas flutuantes: ajuste para manter a barra dentro da tela.

### v11.64 – 30/12/2026

Reorganização da seção Sobre a Central e padronização do histórico de versões.

<details>
<summary>Versões anteriores</summary>

### v11.63 – 30/12/2026

Refinamento do painel lateral: favoritos, pesquisa, categorias e acessibilidade.

### v11.62 – 30/12/2026

Painel lateral categorizado, favoritos, pesquisa local, preferências persistentes e configurações fixas.

### v11.60 – 30/12/2026

Inclusão da ferramenta Quebra de Linha para códigos SAP.

### v11.59 – 30/12/2026

Inicializacao limpa dos geradores e restauracao manual de rascunhos.

### v11.58 – 30/12/2026

Correcao da sobreposicao e posicionamento da previa e edicao rapida de notas agrupadas.

### v11.57 – 30/12/2026

Dock compacta com identidade visual azul, contador em cápsula, controles ampliados e efeitos suaves.

### v11.56 – 30/12/2026

Corrigida a ancoragem dos menus de grupo e prévias à dock, com abertura abaixo ou acima do item conforme espaço disponível.

### v11.55 – 30/12/2026

Dock: cópia direta, prévia colorida, criação compacta, encaixe nas bordas, controle coletivo, Alt+D e recolhimento opcional.

### v11.54 – 29/12/2026

Dock global corrigida para permanecer flutuante e centralizada ao expandir; posição manual continua persistente e é recalculada após redimensionamento.

### v11.53 – 29/12/2026

Pesquisa global integrada à abertura flutuante da Calculadora, sem tentar navegar para uma tela interna oculta.

### v11.52 – 29/12/2026

Corrigida a validação do backup do Bloco de Notas para aceitar e verificar as dimensões salvas da prévia redimensionável.

### v11.51 – 29/12/2026

Correção da barra de rolagem que aparecia no menu lateral recolhido em telas baixas.

### v11.50 – 29/12/2026

Painéis de grupo e de notas excedentes (+N) redesenhados: mais compactos, sem divisórias entre as notas e com ações menores.

### v11.49 – 29/12/2026

**Dock**

- Lixeira no lugar do X, visível ao passar o mouse, com opção Desfazer no lugar da confirmação.
- Alça de arraste com seis pontos e seta de recolher no fim da barra.
- Dock recolhida mais compacta, com o total de notas e expansão por clique.
- Prévia da nota ao repousar o mouse, pelo teclado ou por toque longo.
- Edição rápida na prévia, com ícones de cancelar e salvar e área redimensionável, cujo tamanho é lembrado.
- Até 7 notas soltas visíveis; a partir da oitava, botão +N com busca.
- Botão + para criar nota, notas fixadas primeiro e indicadores de fixação e lembrete.
- Posição ajustada em telas estreitas para não cobrir o menu inferior.**Bloco de Notas**
- Título editado direto na nota; o botão de salvar não pede mais o título.
- Lembretes com data e hora, exibidos enquanto a Central está aberta.
- Busca que ignora acentos e opção Desfazer no botão Recolher.
- Topo mais compacto; a dica de uso passou para a Ajuda.
- Sincronização das notas entre janelas e abas, para uma não sobrescrever a outra.
- Backup com notas, lixeira e grupos.

### v11.48 – 29/12/2026

Dock adaptativa e painel de grupos com espaçamento, contraste e controles revisados.

### v11.47 – 29/12/2026

Correção do contraste e tema escuro da Dock Global.

### v11.46 – 29/12/2026

Dock recolhida com largura mínima de 170 px e espaçamento lateral ampliado.

### v11.45 – 29/12/2026

Aumento de 7 px na largura da dock recolhida, com espaçamento lateral simétrico.

### v11.44 – 29/12/2026

Dock flutuante com largura adaptável à largura total da tela, distribuição horizontal flexível das notas e preservação do formato recolhido.

### v11.43 – 29/12/2026

Controle compacto de recolher e expandir a dock com ícones SVG inspirados na calculadora, acessibilidade e formato recolhido mais discreto.

### v11.42 – 29/12/2026

Dock global mais larga e móvel por alça de três pontos, com posição persistente, limites de tela e abertura adaptativa dos grupos.

### v11.41 – 29/12/2026

Dock global com acesso às notas minimizadas em todos os módulos, abertura flutuante, contador e preferências.

### v11.40 – 29/12/2026

Reformulação visual do painel de grupos das notas minimizadas, com contador, largura responsiva, cabeçalho fixo e ações padronizadas.

### v11.39 – 29/12/2026

Remoção do Gerador de Respostas a pedido do usuário, com retorno à estrutura da v11.37. Nenhuma exclusão de dados locais.

### v11.38 – 29/12/2026

Inclusão experimental do Gerador de Respostas, removido na versão seguinte.

### v11.37 – 29/12/2026

Ajuste de espaçamento e alinhamento dos botões Ajuda e Expandir no Bloco de Notas.

### v11.36 – 29/12/2026

Padronização visual dos botões de ajuda e correção dos metadados de versão.

### v11.35 – 29/12/2026

Ajuda dos dez módulos revisada e acesso padronizado.

### v11.34 – 29/12/2026

Revisão dos nove campos: inclusão de Centro, retirada do tipo de documento e atualização dos nomes.

### v11.33 – 29/12/2026

Inclusão do campo Valor com validação.

### v11.32 – 29/12/2026

Substituição de Referência por Data de crédito/vencimento.

### v11.31 – 29/12/2026

Inclusão do Gerador de Adiantamento offline.

### v11.30 – 28/12/2026

Centralização do cabeçalho e dos códigos COMPE na Consulta de Bancos.

### v11.29 – 28/12/2026

Otimização de ordenação de materiais com Intl.Collator reutilizável e atualização agrupada das tabelas de materiais e NF.

### v11.28 – 28/12/2026

Diagnóstico local de erros em memória, registro de falhas de armazenamento, restauração, importação e exportação, sem dados operacionais.

### v11.27 – 28/12/2026

Consolidação de componentes reutilizáveis: criação de elementos, botões de materiais e NF, pesquisa global, indicadores e calculadora.

### v11.26 – 28/12/2026

Centralização de acesso ao armazenamento principal, gravação JSON verificada, restauração com rollback dos registros afetados e validação de rascunhos no backup.

### v11.25 – 28/12/2026

Serviço compartilhado de eventos, temporizadores e agrupamento de notificações; aplicado à pesquisa, painel inicial, conferência de NFs, filtros, tema e rascunho NFA.

### v11.24 – 28/12/2026

Modularização inicial do JavaScript: núcleo, materiais, formulário NF, exportação XLSX e inicialização separados; serviços compartilhados de formatação e acesso ao DOM, mantendo os contratos existentes.

### v11.23 – 28/12/2026

Revisão transversal do CSS, eliminando regras estáticas equivalentes entre folhas e agrupando seletores adjacentes com declarações idênticas e preservando regras condicionais, estilos dinâmicos e comportamento visual.

### v11.22 – 28/12/2026

Consolidação das folhas CSS estáticas adjacentes, com seções identificadas e preservação da ordem da cascata e dos estilos dinâmicos.

### v11.21 – 28/12/2026

Consolidação das bases iniciais duplicadas, serviços de gravação e verificação de armazenamento, fábrica compartilhada de botões e redução de eventos redundantes do tema.

### v11.20 – 28/12/2026

Primeira fase de refatoração: inventário técnico, organização do HTML, serviços compartilhados de configuração e leitura de dados, revisão de CSS e atualização do painel inicial.

### v11.19 – 28/12/2026

Auditoria de integridade, remoção de regras CSS repetidas e código inutilizado, atualização eficiente do painel inicial e correções de memória e histórico da calculadora.

### v11.18 – 28/12/2026

Padronização tipográfica global com Segoe UI, incluindo módulos incorporados, formulários, menus, calculadora e Bloco de Notas, com fontes locais de reserva para funcionamento offline.

### v11.17 – 28/12/2026

corrigida a data de controle e reorganizado o histórico de versões na seção Sobre, preservando os registros anteriores.

### v11.16 – 28/12/2026

controle de versão centralizado e sincronizado no rodapé, Sobre e diagnóstico.

### v11.15 – 28/12/2026

botão Expandir/Restaurar no Mural de Notas.

### v11.14 – 28/12/2026

removida a soma de listas da calculadora, mantendo apenas o histórico na lateral.

### v11.13 – 28/12/2026

melhorias na calculadora, controle de teclado, posicionamento e soma de listas.

### v11.12 – 23/12/2026

corrigido contador de bancos e leitura da base incorporada na tela inicial.

### v11.11 – 23/12/2026

base de Consulta de Bancos ampliada para 29 instituições a partir do CSV fornecido, preservando cadastros locais.

### v11.10 – 22/12/2026

exibição de decimais preserva vírgula e zeros durante a digitação (1,00 e 0,111).

### v11.9 – 22/12/2026

calculadora flutuante com porcentagem contextual, precisão decimal, histórico, CE, posição persistida e teclado aprimorado.

### v11.8 – 21/12/2026

corrigida a verificação de versão do diagnóstico local.

### v11.7 – 21/12/2026

Ajuda do Bloco de Notas com notas flutuantes e janela separada.

### v11.6 – 21/12/2026

botão para abrir a Central em janela separada.

### v11.5 – 21/12/2026

até 4 notas flutuantes em qualquer módulo, integradas ao Bloco de Notas.

### v11.4 – 21/12/2026

calculadora flutuante, arrastável, com acesso sem sair dos módulos.

### v11.3 – 21/12/2026

ícone SVG da Calculadora padronizado no menu, acesso rápido e cabeçalho.

### v11.2 – 21/12/2026

calculadora offline com operações básicas, porcentagem, teclado e cópia de resultado.

### v11.1 – 20/12/2026

ocultação estrutural dos controles do Bloco de Notas; cabeçalho, formatação, cores e salvar usam display:none fora do hover real em desktop e aparecem ao passar o ponteiro; acesso por toque preservado.

### v11.0 – 20/12/2026

corrigido foco persistente do editor; em desktop os controles recolhem assim que o ponteiro sai da nota, mesmo com o campo de texto ainda focado; em telas touch continuam acessíveis.

### v10.9 – 20/12/2026

cabeçalho, formatação, paleta de cores e ações de salvamento ocultos em repouso; todos reaparecem ao passar o mouse ou focar/interagir com a nota, mantendo acesso por toque em telas sem hover.

### v10.8 – 20/12/2026

barra de formatação redesenhada com marcas tipográficas B, I e U consistentes; removidos os desenhos SVG anteriores.

### v10.7 – 20/12/2026

corrigido o foco do cabeçalho e da barra de formatação dentro do iframe do Bloco de Notas; cabeçalho recolhido até hover/foco e ícones SVG com dimensões e traços padronizados.

### v10.6 – 20/12/2026

cabeçalho das notas oculto por padrão e revelado ao passar o mouse ou focar a nota; barra de formatação compacta com ícones SVG padronizados.

### v10.5 – 20/12/2026

botão Limpar filtros adicionado à Consulta de Materiais, padronizado com a Consulta de Bancos (limpa pesquisa, campo, ordenação e tipo de centro).

### v10.4 – 20/12/2026

a pesquisa global de bancos agora abre a Consulta de Bancos já filtrada pelo banco escolhido (antes a lista completa aparecia); a comunicação entre a tela principal e os módulos embutidos (filtro, tema e altura) passou a funcionar tanto ao abrir o arquivo localmente quanto hospedado em site.

### v10.3 – 20/12/2026

removido o trecho de código que aparecia no fim do Bloco de Notas quando a dock ficava vazia após excluir notas minimizadas.

### v10.2 – 20/12/2026

caixas nativas do navegador (confirmações, avisos e campos de nome/título) substituídas por diálogos da própria Central, com tema claro/escuro, layout mobile e destaque em vermelho para ações de exclusão, em todos os módulos; versão do rodapé, das Configurações e do diagnóstico unificada.

### v10.1 – 20/12/2026

corrigido o tamanho dos botões do Gerador de Coleta na versão mobile (Gerar, Gerar e Copiar, Limpar e Restaurar rascunho).

### v10.0 – 20/12/2026

padronização única dos ícones SVG e do espaçamento dos menus Dados em todos os módulos, inclusive Bancos, Materiais e Bloco de Notas.

### v9.9 – 20/12/2026

padronizados ícones SVG, tamanho, alinhamento e espaçamento dos itens dos menus Dados em todos os módulos, incluindo o Bloco de Notas.

### v9.8 – 20/12/2026

menus Dados alinhados à direita como no Bloco de Notas, com camadas superiores e sem recorte nos cartões; ajuste aplicado também à Consulta de Bancos.

### v9.7 – 20/12/2026

restaurados os ícones do texto de Coleta como símbolos Unicode, visíveis ao copiar e encaminhar no chamado.

### v9.6 – 20/12/2026

corrigida a geração do texto de Coleta para remover códigos SVG do resultado e manter a saída limpa para copiar.

### v9.4 – 20/12/2026

barra do Bloco de Notas reorganizada (busca, menu Dados em popover e Nova nota alinhados); botão Confirmar e cabeçalho da lixeira alinhados ao visual da Central, sem azul no hover.

### v9.3 – 20/12/2026

Layout compacto passou a valer em toda a Central (cabeçalhos, cards, botões, formulários, tabelas e menu) e nos módulos de Bancos e Coleta.

### v9.2 – 20/12/2026

Consulta de Bancos sem faixa em branco no modo escuro e com altura ajustada ao conteúdo.

### v9.1 – 20/12/2026

notas, lixeira e dock com o visual e as fontes da Central; botão Confirmar da lixeira ajustado; favoritos removidos; aviso de backup sempre visível; versão exibida no rodapé.

### v9.0

novo visual (menu escuro, cabeçalhos claros, cores e tipografia unificadas em todos os módulos e diálogos).

</details>

## Autor

Anderson Anacleto

## Aviso

Ferramenta de apoio para uso interno. Confira os textos, valores e planilhas gerados antes de enviar. O nome e a marca Gerdau pertencem à sua titular.
