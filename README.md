# Painel CAGED × Sistema CONFEA/CREA

| Item | Valor |
|---|---|
| Painel | https://cnfpresiddata.github.io/cagedcnfcr/ |
| Administração do Confea Valoriza | https://cnfpresiddata.github.io/cagedcnfcr/adm/ |
| Números do Confea Valoriza (página pública) | https://cnfpresiddata.github.io/cagedcnfcr/valoriza/ |
| Banco | Supabase `rmjlqngrfgorhcwaarou` (banco único CONFEA), schema `caged` |
| Desenvolvido por | Alexandre Borsato e Bruno Lima |

## Como funciona

O painel não leva mais os dados dentro do HTML (eram 17,8 MB). Ele abre, lê a versão publicada no Supabase e monta o mesmo objeto de dados que o pipeline Python montava. Os cubos ficam guardados no navegador (IndexedDB) até sair uma versão nova.

```mermaid
flowchart LR
  A[ExtracaoHtml14.py<br/>AtualizarPainelCaged.bat] -->|inspeciona, grava, confere, publica| B[(caged.cubos<br/>caged.blocos)]
  F[/adm: planilha do Confea Valoriza/] -->|conferência e gravação por lote| C[(caged.valoriza_processos)]
  C --> L[(auditoria.eventos<br/>caged.valoriza_lotes)]
  B --> P[index.html]
  C --> P
```

## Banco (schema `caged`)

| Tabela | Conteúdo |
|---|---|
| `execucoes` | Cada carga do pipeline. Só uma fica com status `publicada`. |
| `cubos` | Cubos do painel em formato colunar: uma linha por coluna, array do menor tipo inteiro que cabe (`i2`, `i4`, `i8`) ou `f8`. Chave: execução, cubo e coluna. |
| `blocos` | Dicionários (`dims`), metadados, malha das UFs e a ordem das chaves, em `json` comprimido. |
| `valoriza_processos` | Base do Confea Valoriza. Uma linha por processo; a coluna Nº da planilha é a chave. |
| `valoriza_lotes` | Cada gravação na base: importação, inclusão, alteração, remoção ou reversão. |
| `valoriza_resumo` | Uma linha: total de denúncias recebidas e data inicial, informados pela equipe. Leitura pública só do total, da data inicial e da data de atualização. |
| `historico` (view) | Eventos legíveis de `auditoria.eventos` do projeto `caged`. |

Regras de integridade:

- a publicação troca a versão no ar numa só transação e apaga os dados da versão anterior;
- antes de gravar, o pipeline confere chave sem repetição, índices dentro dos dicionários e totais iguais entre os cubos; depois de gravar, compara no banco tamanho, soma, mínimo e máximo de cada coluna;
- a base do Valoriza só muda pelas funções `valoriza_importar`, `valoriza_salvar`, `valoriza_excluir`, `valoriza_denuncias_salvar` e `valoriza_reverter`; cada uma abre um lote, e os gatilhos registram cada linha com o lote;
- um lote só é desfeito se nenhum processo dele mudou depois; senão a função diz qual lote desfazer antes.

## Leitura da planilha (`valoriza.js`)

Porte fiel de `integrar_valoriza()` do pipeline Python: salário por vaga, jornada, cargo, município do IBGE (com o mesmo `difflib`), situação, tribunal e piso da Lei 4.950-A/66. Conferido contra o Python na planilha real (472 vagas, 28 apontamentos) e em 6.000 linhas sorteadas: resultado igual em todos os campos.

## Atualizar os dados do CAGED

Na máquina do Bruno, na pasta dos scripts do Kleber (fora deste repositório, porque usa credenciais e consultas internas):

1. Rode `AtualizarPainelCaged.bat`.
2. Responda se quer buscar no MTE os meses novos do CAGED.
3. Conecte a VPN do CREA-SP quando o script pedir e digite S (ou P para pular; o painel mantém os números do CREA-SP já publicados).
4. Troque para a VPN do CONFEA quando o script pedir e digite S (ou P; o SIC usa o extrato em disco).
5. Desconecte a VPN se ela bloquear a internet e pressione ENTER para gravar.

Opções do script: `--manter-caged`, `--ensaio` (grava, confere e descarta), `--nao-publicar`, `--html-local`, `--diagnostico`.

## Administração (`/adm`)

- **Processos**: busca, filtros, inclusão, alteração e remoção; a "Leitura do sistema" mostra as vagas, o piso e os apontamentos enquanto a pessoa digita.
- **Importar planilha**: envia o .xlsx como está; o sistema mostra novos, alterados (campo a campo), sem alteração e fora da planilha, e só grava depois da confirmação. O arquivo original fica guardado (bucket `caged`, nome pelo SHA-256).
- **Denúncias recebidas**: total informado pela equipe, com a data inicial. O botão Alterar do cartão muda o número sem reenviar a planilha. A planilha também pode trazer o total numa linha acima do cabeçalho, como `Denúncias recebidas (desde 14/10/2025): 902`; o cabeçalho é achado nas 20 primeiras linhas. Se o número da planilha for diferente do da plataforma, a pessoa escolhe qual usar antes de aplicar. Sem a linha, o número da plataforma não muda. Toda troca abre lote e pode ser desfeita.
- **Copiar mensagem**: copia 2 linhas com os números do Brasil e o link da página pública (`Valoriza.mensagem()`). O mesmo botão existe na página pública.
- **Histórico**: todos os lotes, com detalhes, download da planilha enviada e botão para desfazer.
- **Editor**: abre numa janela no centro da tela. Fecha com clique fora, Esc ou Fechar; clicar dentro e soltar fora não fecha.
- **Estado e município**: escolha numa lista com busca, a partir da lista oficial do IBGE gravada no banco (27 UFs, 5.571 municípios). Não aceita texto livre. Digitar o município primeiro preenche o estado. Processo antigo com nome fora do IBGE mostra o nome antigo e a sugestão oficial.
- **Ajuda**: botão "?" em cada tela, em cada cartão de número e em cada bloco do editor, com exemplos reais da base.
- **Início**: botão fixo no topo; volta à lista de processos com rolagem suave.

## Números do Confea Valoriza (`/valoriza`)

Página pública, sem login, para enviar a quem pede os números (chefia e comunicação). Lê a base `caged.valoriza_processos` a cada abertura, então mostra sempre o que está gravado.

- Cartões: denúncias recebidas (total do Brasil, informado pela equipe, lido de `caged.valoriza_resumo`; some quando não há número), ações judiciais postuladas, liminares deferidas, média dos salários abaixo do piso e processos. Data de referência inicial: 14/10/2025.
- Tabela por estado (clique filtra a página) e lista dos processos com busca.
- Os números saem de `Valoriza.indicadores()` em `valoriza.js`, a mesma função dos cartões do /adm:
  - ações judiciais postuladas: processos com situação "Ação Judicial Postulada" (definição do Fernando em 11/12/2026); um processo com duas ações conta 1;
  - liminares deferidas: processos com "liminar deferida" no desdobramento, inclusive as cassadas ou revogadas depois (mostradas à parte);
  - média dos salários abaixo do piso: média do salário das vagas abaixo do piso da Lei 4.950-A, com o piso médio e a diferença média.
- No /adm, o cartão "Abaixo do piso" saiu (todas as vagas da base estão abaixo do piso) e deram lugar a esses três cartões.

## Interface do painel

- Tudo o que abre por clique (filtros de UF, município e famílias, botão "i", ajuda "?") aparece numa janela no centro, com as mesmas regras de fechamento do /adm.
- Botão "Início" fixo no topo e botão "?" em cada folha, com os números do recorte atual.
- Conferido sem sobreposição: 12 folhas, 2 modos, 10 tamanhos de tela (320 a 2560 px).

## Histórico de versões

| Data | Versão | Autor | Mudança |
|---|---|---|---|
| 22/11/2026 | 3.4.0 | Bruno-LSO | Dados no Supabase; administração do Confea Valoriza em /adm; pipeline grava no banco. |
| 22/11/2026 | 3.5.0 | Bruno-LSO | Janelas centrais; estado e município do IBGE com busca; ajuda "?" com exemplos; botão Início; layout sem sobreposição; crédito a Alexandre Borsato e Bruno Lima. |
| 08/12/2026 | 3.6.0 | Bruno-LSO | Pedido do Fernando: cartões de ações judiciais postuladas, liminares deferidas e média dos salários abaixo do piso no /adm, no lugar de Abaixo do piso; data de referência 14/10/2025; página pública /valoriza com os números sempre lidos da base. |
| 11/12/2026 | 3.7.0 | Bruno-LSO | Pedido do Fernando: total de denúncias recebidas no /adm e na página pública; planilha com o total acima do cabeçalho; escolha entre o número da planilha e o da plataforma; botão Alterar; botão Copiar mensagem. |
| 11/12/2026 | 3.7.1 | Bruno-LSO | Definição do Fernando: ações judiciais postuladas conta processos com ação, não números de ação distintos. Cabeçalho da página pública: Números do Programa. |
