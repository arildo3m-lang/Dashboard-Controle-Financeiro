# Finance.Insight — Painel de Controle Financeiro

Aplicação web de controle e análise financeira pessoal, desenvolvida em HTML, CSS e JavaScript. O **Finance.Insight** reúne registros de receitas, despesas e compras parceladas em cartões de crédito, oferecendo acompanhamento por competência, projeção de compromissos, gestão de vencimentos e relatórios.

O projeto foi estruturado como uma aplicação de página única: o arquivo `index.html` contém a interface, os estilos e a lógica do sistema. Não é necessário instalar dependências ou executar uma etapa de compilação para publicar a aplicação no GitHub Pages.

**Acesso publicado:** [Finance.Insight no GitHub Pages](https://arildo3m-lang.github.io/Dashboard-Controle-Financeiro/)

**Repositório:** [Dashboard-Controle-Financeiro](https://github.com/arildo3m-lang/Dashboard-Controle-Financeiro)

---

## Funcionalidades

### 1. Acesso restrito e autenticação

- Tela inicial de login com e-mail e senha.
- Autenticação realizada pelo Supabase Auth.
- O conteúdo financeiro só é inicializado depois que a autenticação é validada.
- Opção para reenviar o e-mail de confirmação de cadastro.
- Sessão de acesso mantida na aba atual; ao sair, a sessão é encerrada.
- Os dados sincronizados são vinculados ao identificador do usuário autenticado.

### 2. Resumo executivo

- Seleção de ano e mês para consultar uma competência específica.
- Indicadores consolidados de receitas, despesas, resultado financeiro, faturas de cartão e compromissos parcelados.
- Indicadores de cobertura das despesas e projeção de utilização do limite.
- Gráficos de acompanhamento e diagnóstico automático do período.
- A competência selecionada no resumo é sincronizada com os seletores de **Controle de Pagamentos por Grupo** e **Gestão de Vencimentos**.

### 3. Importação e controle de registros

- Importação de planilhas nos formatos `.xlsx`, `.xls` e `.csv`.
- Inclusão, edição e exclusão de receitas, despesas e compras realizadas no cartão.
- Cadastro de novas competências e informação do saldo inicial.
- Registro de data, descrição, grupo de despesa, vencimento, valor e situação.
- Pesquisa, filtros por categoria, tipo, situação e faixa de valor, além de paginação.
- Preservação do histórico e tratamento do saldo da competência anterior, inclusive quando negativo.

### 4. Compras parceladas e cartões de crédito

- Cadastro, edição, arquivamento e exclusão de cartões e bandeiras.
- Cartões iniciais previstos no catálogo: Itaú/Visa e Banco do Brasil/Elo; o catálogo pode ser ajustado na aplicação.
- Registro de compras com valor total e quantidade de parcelas.
- Cálculo do valor da parcela e distribuição das parcelas nas competências seguintes.
- Acompanhamento de parcelas futuras e saldo parcelado.
- Cadastro mensal do fechamento e do vencimento da fatura de cada cartão.
- Direcionamento das compras para a fatura correspondente conforme a data de compra e o fechamento cadastrado.
- Conferência entre o valor da fatura informado e a soma das parcelas identificadas.

### 5. Controle de Pagamentos por Grupo

- Consolidação das despesas por grupo e apresentação individual das faturas dos cartões.
- Acompanhamento dos valores, vencimentos e situação de pagamento.
- Situação de pagamento independente para cada cartão/fatura.
- Classificação de cada grupo de despesa como **Ordinária** ou **Extraordinária**.
- Grupos classificados como Ordinários são projetados nas competências posteriores.
- Quando não existe lançamento real em uma competência futura, a projeção utiliza como referência o último valor lançado para aquele grupo.
- Quando existe lançamento real, ele é preservado e passa a ser a nova referência para as projeções seguintes.
- A classificação manual como Extraordinária interrompe a projeção recorrente a partir daquela competência.
- A situação de pagamento pode ser conciliada com a informação registrada na observação dos lançamentos.

### 6. Gestão de Vencimentos e cronograma

- Cadastro e manutenção de datas de vencimento por grupo de despesa.
- Identificação de pendências que ainda não possuem data definida.
- Cronograma de entradas e pagamentos organizado por data.
- Cálculo do saldo após cada movimento, considerando entradas e pagamentos.
- Visualização do saldo inicial e do resultado estimado após o último vencimento da competência.

### 7. Explorador de dados e análises

- Consulta de receitas e despesas em uma tabela pesquisável e filtrável.
- Visualização das compras parceladas separadas por cartão.
- Ranking dos grupos com maior volume de despesas.
- Gráficos e diagnóstico automático para apoiar a análise do período.

### 8. Exportação, backup e sincronização

- Exportação de relatórios em Excel (`.xlsx`) e PDF.
- Download e carregamento de backup em JSON.
- Opção de vincular um arquivo JSON no computador para gravar cópias locais, quando o navegador oferece suporte à API de acesso a arquivos.
- Sincronização dos dados entre computador, tablet e celular por meio do Supabase.
- Salvamento automático das alterações na nuvem e verificação periódica de atualizações feitas em outros dispositivos.
- Tratamento de conflitos para evitar que uma versão local sobrescreva silenciosamente uma versão mais recente da nuvem.

### 9. Interface

- Layout responsivo para computadores, tablets e celulares.
- Menu de navegação entre os módulos.
- Tema claro e escuro.
- Tabelas com rolagem horizontal independente e colunas principais fixas em telas menores.

---

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| HTML5 | Estrutura da aplicação |
| CSS3 | Estilização, responsividade e temas |
| JavaScript | Regras de negócio, cálculos, filtros e interação |
| Tailwind CSS (CDN) | Utilitários de layout e estilo |
| SheetJS / XLSX | Leitura de planilhas e exportação para Excel |
| Chart.js | Gráficos do painel |
| jsPDF | Geração de relatórios em PDF |
| jsPDF-AutoTable | Tabelas nos relatórios PDF |
| Supabase Auth | Autenticação de usuários |
| Supabase REST / PostgreSQL | Armazenamento e sincronização dos dados |
| GitHub Pages | Hospedagem da aplicação estática |

As bibliotecas de interface e relatórios são carregadas por CDN. Portanto, é necessária conexão com a internet para carregar essas bibliotecas e utilizar a autenticação/sincronização em nuvem.

---

## Estrutura do projeto

```text
Dashboard-Controle-Financeiro/
├── index.html     # Aplicação completa: interface, estilos e JavaScript
└── README.md      # Documentação do projeto
```

O sistema utiliza armazenamento do navegador para configurações e dados locais de apoio. Os dados financeiros sincronizados entre dispositivos são armazenados na tabela `public.finance_insight_sync` do Supabase.

**Arquivos privados de backup ou migração não devem ser adicionados ao repositório público.**

---

## Configuração do Supabase

O Finance.Insight usa uma tabela para manter uma cópia JSON dos dados associados ao usuário autenticado. A tabela possui uma linha por usuário.

### 1. Criar a tabela e habilitar RLS

No painel do Supabase, abra **SQL Editor**, crie uma nova consulta e execute:

```sql
create table if not exists public.finance_insight_sync (
  user_id uuid primary key references auth.users(id) on delete cascade,
  payload jsonb not null,
  updated_at timestamptz not null default now()
);

alter table public.finance_insight_sync enable row level security;

grant select, insert, update
on public.finance_insight_sync
 to authenticated;

drop policy if exists "Read own Finance Insight data"
on public.finance_insight_sync;

create policy "Read own Finance Insight data"
on public.finance_insight_sync
for select to authenticated
using ((select auth.uid()) = user_id);

drop policy if exists "Insert own Finance Insight data"
on public.finance_insight_sync;

create policy "Insert own Finance Insight data"
on public.finance_insight_sync
for insert to authenticated
with check ((select auth.uid()) = user_id);

drop policy if exists "Update own Finance Insight data"
on public.finance_insight_sync;

create policy "Update own Finance Insight data"
on public.finance_insight_sync
for update to authenticated
using ((select auth.uid()) = user_id)
with check ((select auth.uid()) = user_id);
```

As políticas RLS restringem a leitura e a gravação à linha cujo `user_id` corresponde ao usuário autenticado. Não desative o RLS dessa tabela.

### 2. Configurar autenticação e URLs

No Supabase, em **Authentication → URL Configuration**, configure o endereço publicado como URL principal e como endereço permitido de redirecionamento:

```text
https://arildo3m-lang.github.io/Dashboard-Controle-Financeiro/
```

Confirme também as opções de confirmação de e-mail em **Authentication**. O usuário deve confirmar o endereço antes de entrar quando a confirmação estiver habilitada.

### 3. Criar o usuário

Crie a conta de acesso no Supabase Auth e confirme o e-mail, se solicitado. Utilize o mesmo usuário em todos os dispositivos que devem acessar o mesmo conjunto de dados.

Caso o cadastro público não seja necessário, desative a permissão de novos cadastros depois de criar e confirmar a conta autorizada. Isso evita que visitantes criem contas sem necessidade.

### 4. Configurar o dashboard

A aplicação utiliza:

- URL do projeto Supabase;
- chave **publishable** (ou chave pública `anon`, em projetos que ainda usam esse formato);
- e-mail e senha cadastrados no Supabase Auth.

A URL e a chave pública podem ser utilizadas no front-end, desde que as políticas RLS estejam corretamente configuradas. **Nunca utilize ou publique uma chave `service_role`, chave secreta, senha do banco PostgreSQL ou token administrativo no `index.html`.**

### 5. Primeiro acesso e migração dos dados

Quando a conta autenticada ainda não possuir dados na nuvem, a aplicação poderá solicitar a importação do arquivo privado de migração fornecido com a versão de atualização. Esse arquivo deve ser selecionado diretamente na tela de acesso e **não deve ser enviado ao GitHub**.

Depois que os dados estiverem na nuvem, entre com a mesma conta nos demais dispositivos. Utilize as opções de sincronização disponíveis no painel para enviar ou baixar a versão correta quando necessário.

---

## Publicação no GitHub Pages

1. Faça o upload de `index.html` e `README.md` na raiz do repositório.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione a publicação a partir de uma branch.
4. Escolha a branch principal (por exemplo, `main`) e a pasta `/ (root)`.
5. Salve e aguarde a publicação do GitHub Pages.
6. Acesse: [https://arildo3m-lang.github.io/Dashboard-Controle-Financeiro/](https://arildo3m-lang.github.io/Dashboard-Controle-Financeiro/).

Como o projeto é estático e não utiliza processo de build, o `index.html` deve permanecer na raiz da pasta publicada.

---

## Segurança e privacidade

- O login da interface é validado pelo Supabase Auth; a tela de login, isoladamente, não substitui as políticas de acesso ao banco.
- Mantenha o RLS habilitado na tabela `finance_insight_sync` e preserve as políticas por `auth.uid()`.
- Use somente chave pública (`publishable` ou `anon`) no navegador. Chaves secretas e `service_role` nunca devem ser publicadas.
- Não inclua no repositório planilhas pessoais, backups JSON, arquivos privados de migração, senhas, tokens ou dados financeiros.
- O GitHub Pages hospeda arquivos estáticos. Qualquer arquivo colocado no repositório público poderá ser acessado por visitantes; o controle dos dados financeiros deve ocorrer no Supabase.
- A sincronização em nuvem requer conexão com a internet. O backup JSON local é uma cópia adicional e não substitui a sincronização nem as políticas RLS.
- Revise o histórico do Git caso alguma versão antiga do repositório tenha contido dados pessoais ou credenciais. Apagar um arquivo em um commit posterior não remove automaticamente o conteúdo dos commits anteriores.

---

## Uso recomendado

1. Acesse o endereço do Finance.Insight e entre com a conta autorizada.
2. Selecione ano e mês no Resumo Executivo para definir a competência de análise.
3. Importe uma planilha ou cadastre os lançamentos diretamente.
4. Configure cartões, bandeiras, fechamentos e vencimentos antes de registrar compras no cartão.
5. Classifique os grupos recorrentes como Ordinários no Controle de Pagamentos por Grupo.
6. Confira o cronograma e as pendências na Gestão de Vencimentos.
7. Verifique a sincronização antes de trocar de dispositivo e mantenha backups periódicos.

---

## Observações

O Finance.Insight é uma ferramenta pessoal de organização e acompanhamento financeiro. Os indicadores e projeções dependem da qualidade e da atualização dos lançamentos, vencimentos, cartões e saldos informados pelo usuário. Confira os valores com os extratos bancários e as faturas oficiais.

O projeto não é uma instituição financeira, não realiza transações bancárias e não substitui extratos, faturas ou registros oficiais.
