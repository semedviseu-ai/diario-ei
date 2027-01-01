# Diário de Classe – Educação Infantil (SEMED Viseu/PA) · versão 1.4.0

**Novidades da 1.4.0**
* A impressão volta a ter as 9 páginas de textos do diário oficial (hino, apresentação, orientações, especificidades, campos de experiência, objetivos de aprendizagem e síntese), na mesma ordem: capa → textos → lista → frequência → registro → relatórios. Ficam na pasta `paginas/` (vetoriais, impressão nítida).
* Registro das experiências em fluxo contínuo: os meses seguem um depois do outro, só com as linhas escritas.

**Novidades da 1.3.0**
* O aparelho envia todas as suas turmas numa chamada só, espera o professor parar de mexer (~1 min) antes de enviar e espalha os horários entre aparelhos (menos fila na central no pico da manhã).
* A central guarda a posição das linhas de cada turma (não varre mais as 14 mil linhas de ALUNOS a cada envio).
* "Criar turma manualmente" saiu da tela inicial (turma só no aparelho, sem monitoramento). Para usar: digite MANUAL no campo do código.

**Novidades da 1.2.0**
* **Vários aparelhos:** o professor pode usar a mesma turma no celular e no computador (mesmo código nos dois). Cada marcação vai com data e hora; a central junta tudo e, quando os dois mexem no mesmo dia/criança, vale a mais recente.
* **Várias turmas:** toque no nome da turma no topo → "Minhas turmas" → adicionar o código da outra turma (contraturno). O app sincroniza todas as turmas do aparelho.
* O diário completo de cada turma fica no Drive, pasta "DIÁRIO EI - CÓPIAS DAS TURMAS", arquivo `turma_<id>.json` (continua o mesmo se a turma ganhar código novo).

App instalável (PWA) para o professor preencher o diário no celular ou no PC, com ou sem internet.
Os dados ficam guardados no aparelho e, quando a central estiver ligada, são enviados ao Monitoramento 2027.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O app inteiro (telas, regras, impressão, brasão embutido) |
| `sw.js` | Guarda o app no aparelho para funcionar offline |
| `manifest.webmanifest` | Nome, ícone e cores para "instalar" o app |
| `icons/` | Ícones do app |
| `paginas/` | As 9 páginas de textos do diário oficial (impressão) |

**Atenção:** os arquivos `.gs` da pasta "2 - APPS SCRIPT" **nunca** vão para o GitHub, porque têm a senha mestra e os IDs das planilhas. No GitHub vão só os arquivos da pasta "1 - SUBIR NO GITHUB".

## Testar agora no PC (sem publicar)

Abra `index.html` no Chrome ou Edge e toque em **Experimentar com uma turma de demonstração**.
Tudo funciona, inclusive a impressão. Só a instalação como app e o modo offline exigem que ele esteja publicado (https).

## Publicar no GitHub Pages (uma vez)

1. Crie uma conta em github.com com o e-mail institucional da SEMED.
2. Clique em **New repository** → nome `diario-ei` → **Public** → **Create repository**.
3. Na página do repositório: **Add file → Upload files** → arraste `index.html`, `sw.js`, `manifest.webmanifest` e a pasta `icons` → **Commit changes**.
4. **Settings → Pages** → em *Branch* escolha `main` e `/ (root)` → **Save**.
5. Em 1 a 2 minutos o endereço aparece no topo dessa página, no formato `https://CONTA.github.io/diario-ei/`.

No celular, o professor abre esse endereço no Chrome e toca em **Adicionar à tela inicial / Instalar app**.

## Publicar uma versão nova

1. Mude `VERSAO` em `CONFIG` (index.html) e em `sw.js` (ex.: `1.1.1` / `diario-ei-v1.1.1`).
2. Envie os arquivos de novo pelo **Upload files**.
3. Os aparelhos mostram a faixa "Nova versão do diário disponível – Atualizar".

## Ligar à central do Monitoramento 2027 (já pronto na versão 1.1.0)

A URL da central já está no `index.html` (`URL_CENTRAL`). Na central:

1. Abra o Apps Script da planilha CENTRAL MONITORAMENTO 2027.
2. Substitua o código principal pelo arquivo `Codigo_Central_v2.21.gs` (mudam só 4 trechos: versão 2.21, 3 ações novas no `rotear`, 2 itens no menu e a função `planos` no fim do `nucleo_`).
3. Clique em **+** ao lado de *Arquivos* → **Script** → nome `DiarioEI` → cole o arquivo `DiarioEI.gs`. Salve.
4. **Implantar → Gerenciar implantações → lápis → Versão: Nova versão → Implantar.** A URL /exec continua a mesma.
5. Recarregue a planilha (F5). No menu **Monitoramento 2027**:
   * **Diário EI: preparar o calendário letivo**: cria a aba DIARIO_CALENDARIO. Ajuste as datas do ano letivo, dos 4 bimestres e dos dias SEM AULA.
   * **Diário EI: gerar códigos das turmas de Educação Infantil**: cria a aba DIARIO_EI com um código `EI-XXXXXX` por turma.
6. Entregue a cada professor o código da turma dele.

Na primeira execução, o Google vai pedir autorização nova, porque o diário guarda uma cópia de cada turma no Drive, na pasta "DIÁRIO EI - CÓPIAS DAS TURMAS".

### Regra "prevalece o gestor"
* O app envia **presenças, faltas e aulas dadas por bimestre**.
* A central grava em ALUNOS/TURMAS só se o campo estiver vazio ou ainda tiver o valor que o próprio diário gravou antes.
* Se o gestor lançou ou corrigiu o bimestre (pelo HTML da escola ou pela planilha de 2026), a central não mexe e o app mostra o aviso ao professor.
* As colunas de leitura (situação, frequência %, alertas) são recalculadas com as mesmas regras do HTML. Por isso o Painel da Rede e o Looker já enxergam os dados.
* Registros diários, relatórios e a frequência dia a dia ficam no diário mestre da turma no Drive (`turma_<id>.json`). O link fica na coluna `copia_drive` da aba DIARIO_EI.

### Trocar o código de uma turma
Na aba DIARIO_EI, mude `ativo` para **NÃO** e rode de novo o menu "gerar códigos". A turma ganha um código novo e o antigo para de funcionar.

## Onde ficam os dados

* No aparelho (armazenamento do navegador), por turma. O botão **Baixar backup** gera um arquivo `.json`.
* Na central (Drive da SEMED), depois de sincronizar.
* O GitHub guarda **apenas o programa**, nunca dados de crianças.

- 1.8.0: abre também as turmas do Diário do 4º e 5º ano no mesmo aparelho.
- 1.9.0: envio automático mais espaçado (cerca de 10 min, e 1 a 2 min depois de mexer), para a central aguentar a rede toda (central v2.26, com fila).
- 1.10.0: botão Instalar o diário neste aparelho (tela inicial e aba Turma) e link para a página inicial dos diários (todas as etapas).
- 1.11.0: abre também as turmas do Diário do 6º ao 9º ano (códigos 69-).
- 1.7.1: o professor informa a situação da criança (T, D ou F; R = regular) com a data; vai para o monitoramento (vale a do gestor).
- 1.6.0: brasão em vetor sem fundo branco (ícones, topo e capa impressa); acesso às turmas do Ciclo no mesmo aparelho.
- 1.5.0: chamada com P, A e AJ (ausência justificada, conta como presença).
- 1.12.0: vale sempre o último lançamento (do diário ou do gestor no monitoramento). Os avisos do app explicam isso.
- 1.12.1: o link do WhatsApp entra direto na turma também no 1º acesso (antes a página recarregava e pedia o código).
- 1.12.2: reconhece também os códigos do diário da EJA (EJ-…).
- 1.12.3: reconhece também os códigos do diário da EJA 3ª e 4ª etapa (E3-…).
- 1.12.4: proteção contra clique repetido (o botão fica travado até a central responder; pedido igual não vai duas vezes; prazo máximo de 3 minutos). Não desfazer.
- 1.13.0: o INEP da escola já vem preenchido (lista `INEPS`, a mesma do Monitoramento) e o(a) diretor(a) vem da central (arquivo EscolaDiario.gs do Apps Script). O que vem pronto fica travado. Não desfazer.
- 1.14.0: topo no mesmo desenho dos outros sistemas da SEMED. No celular, a parte do logo sobe ao rolar e o nome da turma fica preso. Não desfazer.
- 1.15.0: revisão geral. Data ou hora errada do aparelho não faz perder lançamento; o diário ocupa cerca de um quarto do espaço no aparelho; duas janelas abertas não apagam uma o que a outra fez; quando a central está ocupada, avisa e tenta de novo sozinho. Não desfazer.
- 1.16.0: no celular, a frequência do mês cabe na largura da tela (uma tira por estudante, `tiraMes`; toque no estudante abre o mês dele, `verMes`); no computador continua a grade. Os botões de mês, componente e bimestre quebram a linha em vez de rolar. O Monitoramento passou a se chamar Escola em Dia. A folha impressa não mudou. Não desfazer.
- 1.17.1: ícone novo do sistema, da série "Ícones dos sistemas da SEMED" (pedido do Robson, 01/01/2027). Não desfazer.
