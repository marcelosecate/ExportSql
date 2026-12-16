# ExportSql

Consultas SQL dentro do TOTVS Protheus, com exportação para **Excel (.xlsx)**, **.sdb do Protheus** (SQLite, o mesmo formato do APSDU) ou **CSV**, e visualização na tela.

**Site:** https://marcelosecate.github.io/ExportSql/

![Tela principal do ExportSql](docs/img/tela-principal.png)

## Download

- Patch: [download/exportsql_v1_11.ptm](https://github.com/marcelosecate/ExportSql/raw/main/download/exportsql_v1_11.ptm)
- Instalação e uso: [LEIA-ME.txt](LEIA-ME.txt)

Testado no Protheus 12.1.2510 (AppServer 7.00.240223P) com SQL Server, pelo SmartClient webapp.

## Recursos

- Uma ou várias consultas (arquivo .sql ou query colada), um arquivo por consulta; com várias, dá para escolher quais rodam.
- Excel: .xlsx com a query documentada numa aba.
- .sdb: o arquivo local do Protheus (o mesmo do APSDU), com tipos e tamanhos de cada campo, para filtrar registros por SQL numa base e importar em outra; um .txt ao lado guarda a query executada.
- CSV: separador ponto e vírgula, vírgula decimal e UTF-8 (abre direto no Excel em português), sem limite de linhas; um .txt ao lado guarda a query executada.
- Visualização do resultado na tela, em grade com as linhas numeradas, até 10.000 linhas, com os botões Copiar (texto alinhado em colunas) e Copiar p/ Excel.
- Queries salvas com nome (salvar, renomear e excluir), para usar de novo.
- Editor com cores no estilo do SQL Server Management Studio e botão Formatar.
- Conversão de query para código AdvPL (String, BeginSql ou FWExecStatement) e o caminho inverso.
- Somente consultas: comandos de alteração são bloqueados.
- Campos memo lidos inteiros pelo R_E_C_N_O_ da tabela (no .sdb, como campo memo); sem ele, aviso e sugestão de CAST por banco para copiar.
- Datas e números tipados pelo dicionário (SX3) e ajuste automático de nomes de tabela entre empresas.
- Acesso com usuário e senha do Protheus, restrito ao grupo Administradores, com auditoria de cada execução.
- Usuário, empresa, filial e opções da tela lembrados para cada ambiente (a senha nunca é gravada).
- Abre como programa inicial ou pelo menu do Protheus, com o login da sessão.
- Botão "Mais recente" para pegar o .sql alterado por último na pasta; a pasta de destino em branco recebe a pasta do .sql.

## Como usar

1. Faça backup do RPO e aplique o patch `exportsql_v1_11.ptm`.
2. No SmartClient ou no webapp, informe o programa inicial `U_SPILR01`, ou cadastre `U_SPILR01` no menu do Protheus pelo Configurador (aberta pelo menu, usa o login da sessão).
3. Entre com empresa, filial e um usuário do grupo Administradores.

Detalhes, segurança e limitações conhecidas no [LEIA-ME.txt](LEIA-ME.txt).

## Novidades da v1.11

- Campos memo: o Protheus não devolve memo numa consulta SQL. Com o R_E_C_N_O_ da tabela no resultado (SELECT * de uma tabela, ou `Z06.R_E_C_N_O_ AS Z06_RECNO` em JOIN), a rotina lê cada memo inteiro pelo Protheus, em todos os formatos; no .sdb entra como campo memo.
- Aviso dos campos memo que ficaram de fora e botão "Campos memo", com a linha do R_E_C_N_O_ e o CAST para SQL Server, Oracle ou PostgreSQL, para copiar e colar na query.

## Novidades da v1.10

- Novo formato CSV (.csv): separador ponto e vírgula, vírgula decimal, UTF-8, sem limite de linhas, com a query num .txt ao lado.
- Grade da tela (Visualizar e Auditoria) com os botões "Copiar" (texto alinhado em colunas, `COLUNA | COLUNA`) e "Copiar p/ Excel" (separado por tabulação).

## Novidades da v1.9

- Grade da tela (Visualizar e Auditoria) com a 1ª coluna "#" numerando as linhas, como no SQL Server Management Studio.

## Novidades da v1.8

- Botão "Mais recente": preenche o arquivo .sql com o alterado por último na pasta do arquivo atual.
- Ao informar o arquivo .sql (digitado, Abrir..., Mais recente ou histórico), a pasta de destino em branco recebe a pasta do arquivo.

## Novidades da v1.7

- A rotina pode ser aberta pelo menu do Protheus: usa a empresa, a filial e o usuário da sessão, sem pedir login, e ao fechar não desmonta o ambiente do menu. Continua restrita ao grupo Administradores.
- Nova opção "Escolher a consulta ao executar": com várias consultas no arquivo ou na query colada, abre a lista para marcar quais rodam.

## Novidades da v1.6

- Histórico por ambiente: o combo de empresa/filial mostra também o usuário e só os itens do ambiente atual. Empresas com a mesma empresa e filial não se misturam mais.
- Login e opções guardados pelo nome do ambiente, sem IP e porta: nos servidores em que a porta muda a cada conexão, eles não se perdem mais.
- Os dados guardados nas versões anteriores passam para o novo formato no primeiro uso. Os itens antigos do combo saem da lista.

## Novidades da v1.5.1

- Correção: campos numéricos que não estão no dicionário (SX3), como X3_TAMANHO e X3_DECIMAL das próprias tabelas do dicionário, saem com o tamanho e as casas decimais da tabela de origem (antes vinham com 8 casas decimais no .sdb).

## Novidades da v1.5

- Tela em duas seções (Ambiente e Consultas): a pasta de destino e o botão Auditoria passaram para Consultas, no lugar da pasta de origem (o arquivo .sql já guarda o caminho completo).

## Novidades da v1.4

- Opções da tela (formato, o que executar, visualizar, ajuste de tabelas, linha AdvPL e seção aberta) lembradas para cada servidor e ambiente.
- Resumo da execução com a opção "Abrir a pasta de destino ao fechar", que fica gravada.

## Novidades da v1.2

- Queries salvas com nome na linha da query colada.
- Tela em três seções (Ambiente, Consultas e Saída), com botão Conectar; as opções da execução (o que executar, formato, visualizar e ajuste de tabelas) ficam em Consultas.
- Usuário, empresa e filial lembrados para cada servidor e ambiente.
- Botão Copiar no resumo da execução.
- Formatar: colunas simples na linha do SELECT, ON na linha do JOIN e subqueries (EXISTS/NOT EXISTS) formatadas.
- Grade de resultado com números alinhados à direita e demais tipos à esquerda.
- Barras de rolagem na query colada e correção no combo de queries salvas.

## Licença

Gratuito, sob a [licença MIT](LICENSE): fornecido como está, sem garantia.

Protheus e TOTVS são marcas da TOTVS S.A. Este projeto não é afiliado à TOTVS.

## Autor

Marcelo Spilares Secate · SpilSoft
marcelo.spilares@gmail.com · WhatsApp (41) 9.9191-1341
