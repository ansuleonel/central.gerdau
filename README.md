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

## Autor

Anderson Anacleto

## Aviso

Ferramenta de apoio para uso interno. Confira os textos, valores e planilhas gerados antes de enviar. O nome e a marca Gerdau pertencem à sua titular.
