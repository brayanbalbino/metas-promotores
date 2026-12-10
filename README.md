# Metas e Vendas Equipe George

Sistema web para acompanhar as metas e as vendas semanais de promotores,
com controle de Floorshare (aparelhos expostos por marca) e da meta de
participação Samsung na exposição.

## Visões

### Promotor

- Lança as vendas da semana (semana de domingo a sábado): modelos Samsung
  vendidos e vendas da concorrência.
- Preenche o Floorshare da semana: quantidade de aparelhos expostos por
  marca (Samsung, Motorola, OPPO, JOVI e APPLE), com os percentuais
  calculados na hora.
- Vê o andamento da meta da sua loja e recebe lembrete quando ainda não
  lançou as vendas da semana anterior ou da semana atual.
- Vê a meta Samsung de Floorshare vigente para a sua loja e se ela foi
  atingida.

### Líder (administrador)

- Dashboard com o total do shopping, vendas por semana, Samsung x
  concorrência, top modelos, situação de cada loja e ranking de promotores.
- Aba **Pendências**: na semana selecionada, quem ainda não lançou vendas,
  quem ainda não preencheu o Floorshare (promotor e loja) e o ranking da
  meta Samsung de Floorshare, ordenado pelo percentual Samsung, mostrando
  o percentual atual, a meta vigente e se atingiu ou quantos pontos
  percentuais faltam. Quem não preencheu aparece no fim do ranking, marcado
  como sem preenchimento.
- Cadastro de lojas e metas mensais, promotores e administradores.
- Correção de lançamentos de qualquer promotor/semana e lista de modelos
  Samsung exibida aos promotores.
- Exportação em Excel, impressão em PDF e **backup em JSON** (botão
  "Backup JSON", só para o líder logado): baixa um arquivo datado com os
  dados acessíveis no app — lojas e metas, usuários, vendas semanais,
  Floorshare e configurações. Senhas e contas do Firebase Auth não fazem
  parte do backup.

## Floorshare e meta Samsung

O Floorshare é salvo no mesmo documento semanal das vendas de cada
promotor. A meta de participação Samsung na exposição segue esta
precedência:

1. **Meta da loja**, definida pelo líder para aquela loja;
2. **Meta geral**, definida pelo líder para todas as lojas;
3. **Padrão de 51%**, usado enquanto nenhuma meta foi definida.

Um documento semanal só com Floorshare não conta como lançamento de
vendas nas pendências e nos lembretes.

## Tecnologias

- HTML e JavaScript em um único arquivo (`index.html`), sem build.
- Firebase Authentication para o login de promotores e administradores.
- Cloud Firestore para lojas, usuários, vendas semanais/Floorshare e
  configurações, com atualização em tempo real.

## Deploy

A publicação é automática a partir do Git: ao enviar alterações para a
branch `main`, a versão nova entra no ar sem etapa manual de build.

## Autor

Desenvolvido por **Brayan Balbino** — https://github.com/brayanbalbino
