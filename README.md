# Central de Ferramentas | Gerdau

Aplicação web em um único arquivo HTML que reúne consultas, geradores de texto e utilitários para o dia a dia. Roda localmente no navegador, sem instalação e sem servidor.

**Versão atual:** 11.75 (31/12/2026)
**Desenvolvedor:** Anderson Anacleto

## Como usar

1. Baixe o arquivo `Central_de_Ferramentas_Gerdau.html`.
2. Abra-o em um navegador atualizado.
3. Escolha a ferramenta nos cartões do Início ou no menu lateral.

## Ferramentas

### Consultas

- **Consulta de Bancos:** pesquisa por COMPE, instituição ou SSG, com cadastro, edição, exclusão, importação e exportação da base.
- **Consulta de Materiais:** pesquisa por código SAP, descrição ou sigla, com filtro entre usinas e depósitos, cópia rápida, edição, exportação em CSV e importação em JSON.

### Geradores

- **Gerador de Coleta:** monta o texto da solicitação com fornecedor, endereço, data, destino, material e veículos.
- **Gerador de NFA:** gera e copia o texto da solicitação, com rascunho salvo no navegador.
- **Gerador de Adiantamento:** valida os campos obrigatórios, a moeda, as datas e o valor antes de gerar o texto.

### Operacional

- **Chamados com NFs:** desdobramento de várias notas fiscais, com ou sem vinculação de adiantamento, conciliação de valores, rascunho e geração de planilha Excel.

### Utilitários

- **Quebra de Linha:** organiza códigos em um por linha para consulta de tickets no SAP, com opção de remover duplicados.
- **Bloco de Notas:** notas em cartões com formatação, cores, fixação, busca, notas flutuantes (até 4), dock e salvamento automático.
- **Calculadora:** painel flutuante e arrastável, com cópia do resultado.

## Recursos gerais

- Pesquisa global de bancos, materiais e ferramentas.
- Temas claro, escuro e automático.
- Layout compacto e menu recolhível.
- Escolha da ferramenta inicial.
- Ajuda em cada módulo.
- Abertura da Central em janela separada.
- Histórico de versões em **Configurações > Sobre a Central**, com download em TXT ou DOC.

## Dados e backup

Os dados são gravados no próprio navegador. Eles não são sincronizados entre computadores e podem ser perdidos se os dados de navegação forem apagados.

- Exporte os dados em JSON regularmente, em especial Bancos, Materiais e Bloco de Notas.
- Faça um backup antes de importar ou restaurar um arquivo e confira os registros depois.
- O JSON não substitui o HTML: guarde também uma cópia do arquivo da aplicação.

## Atalhos do Bloco de Notas

| Atalho | Ação |
|---|---|
| `Ctrl+Enter` ou `Ctrl+Alt+N` | Nova nota |
| `Ctrl+B`, `Ctrl+I`, `Ctrl+U` | Negrito, itálico, sublinhado |
| `Ctrl+S` | Salvar na hora |

## Tecnologia

HTML, CSS e JavaScript em um único arquivo.

## Aviso

Ferramenta de apoio ao trabalho. Confira sempre códigos, valores e textos gerados antes de usá-los.
