# Relatório Final de Atividade de Extensão

---

## Identificação

| | |
| :--- | :--- |
| Estudante | Bernardo de Moraes Eleuterio |
| Curso / instituição | Engenharia de Software — Instituto Infnet |
| Professor(a) orientador(a) | Marcelo Garcia |
| Entidade beneficiada | Eletro Comercial Montesc — Itajaí/SC |
| Carga horária | 260 horas (registro em `controle-de-horas.xlsx`) |
| Período | 31/08/2026 a 01/12/2026 |
| Repositório | https://github.com/Bernardoeleuterio/Projeto-Extensao-Montesc |

---

## 1. Introdução e justificativa

A Eletro Comercial Montesc atua na execução de serviços de instalação elétrica, nos quais utiliza material do próprio estoque. O controle era feito de forma manual, sem um registro único das entradas e saídas de material.

Desse cenário decorriam os problemas levantados na etapa de requisitos: não se sabia, de forma prática, quanto material ainda havia em estoque; a reposição dependia da memória, o que levava à compra duplicada de alguns itens; o material retirado para as obras não ficava vinculado ao serviço, impedindo saber quanto foi usado e quanto custou cada instalação; e o preço pago por cada material não ficava registrado de forma acessível.

## 2. Objetivos

**Geral:** desenvolver e implantar na empresa um sistema web de controle de estoque, ordens de serviço e gestão financeira.

**Específicos:**
- manter um registro único e imutável de toda movimentação de estoque;
- vincular o material retirado a cada ordem de serviço;
- gerar automaticamente a receita de cada serviço;
- capacitar a equipe da empresa para o uso do sistema.

## 3. Metodologia

O trabalho foi dividido em cinco etapas, com o núcleo de banco de dados priorizado sobre as funcionalidades opcionais:

| Etapa | Conteúdo | Horas |
| :--- | :--- | :---: |
| 1. Entender a operação | Levantamento de requisitos, regras de negócio, LGPD (31/08 a 04/09) | 15 |
| 2. Construir o banco | Modelagem, schema, triggers, RLS, testes | 77 |
| 3. Estoque e ordens de serviço em uso | Telas de produtos, recebimento, ordens de serviço | 90 |
| 4. Financeiro e incrementos | Contas, fluxo de caixa, DRE, curva ABC, código de barras | 68 |
| 5. Implantar e capacitar | Publicação, importação do catálogo, treinamento (30/11 e 01/12) | 10 |

**Levantamento de requisitos.** Por se tratar de uma empresa familiar, o levantamento foi feito em conversas diretas com o proprietário, meu pai, que relatou as dificuldades do dia a dia. As principais foram: muitas vezes não se sabe quanto material ainda há em estoque, nem quanto foi usado em cada serviço, nem qual foi o preço pago por cada material — informações que até então não estavam disponíveis de forma prática. A partir desse relato foram definidos os requisitos do sistema: um registro único de entradas e saídas de estoque, o vínculo do material retirado a cada ordem de serviço e o registro do custo de cada compra.

**Tecnologias.** PostgreSQL (Supabase) para o banco, com as regras de negócio implementadas em funções e triggers PL/pgSQL e isolamento de dados por Row Level Security; Next.js e TypeScript para a interface; Tailwind CSS; versionamento no GitHub; publicação na Vercel. Todas em plano gratuito, sem custo mensal para a empresa.
## 4. Desenvolvimento

### 4.1 Requisitos (Etapa 1)
24 requisitos funcionais classificados em núcleo e incremento, 10 regras de negócio, requisitos não funcionais e decisões de LGPD (coleta mínima, acesso restrito por perfil, anonimização a pedido). Emissão de nota fiscal ficou fora do escopo. O principal achado foi a necessidade de **ordens de serviço** no modelo, ausente na proposta inicial.

### 4.2 Banco de dados (Etapa 2)
Decisões centrais:
- **O saldo é consequência, não dado:** só muda por movimentação; edição direta é bloqueada por trigger.
- **Histórico imutável:** movimentações não se alteram nem se apagam; erros se corrigem por estorno.
- **Custo médio ponderado** recalculado a cada entrada; custo congelado em cada saída de material.
- **Ordem de serviço sem tabela própria de itens:** o material consumido é a soma das movimentações vinculadas à OS.
- **Isolamento por empresa e perfil** (gestor, atendente, eletricista) via Row Level Security.
- **Auditoria** de alterações retroativas, sem guardar dados pessoais de clientes.

A camada de banco é coberta por **101 testes automatizados** (`tests/test_regras.sql`), que simulam o login de cada perfil e de uma segunda empresa.

### 4.3 Telas (Etapas 3 e 4)
Cadastro e consulta de produtos, com busca por nome, SKU ou leitor de código de barras; recebimento de notas com conversão de unidade (rolo → metro) e geração de conta a pagar; ordens de serviço para uso no celular, com retirada e devolução de material; contas a pagar e a receber; fluxo de caixa; DRE por competência com a margem dos serviços; curva ABC; gestão da equipe; importação do catálogo por planilha.

Um módulo de venda de balcão também chegou a ser desenvolvido, mas foi desativado nas telas depois que a empresa confirmou que não trabalha mais com vendas no balcão. A estrutura continua no banco de dados e pode ser religada se a empresa voltar a vender.

### 4.4 Implantação (Etapa 5)
A implantação do sistema foi realizada em **30/11/2026** (5 horas), com a publicação na Vercel (https://montesc-extensao.vercel.app) ligada ao banco de dados no Supabase. Para a entrega em produção à empresa, o cadastro aberto de usuários foi desligado — passando os acessos a serem criados pelo gestor na tela Equipe —, a chave administrativa (`SUPABASE_SECRET_KEY`) foi isolada nas variáveis de ambiente do servidor, os acessos da equipe foram configurados nos perfis adequados e a importação do catálogo por planilha foi preparada conforme o roteiro de implantação (`docs/IMPLANTACAO.md`).

## 5. Ação de extensão: capacitação

A capacitação presencial da equipe na Eletro Comercial Montesc foi realizada em **01/12/2026** (5 horas), abrangendo demonstração por perfil de uso, exercícios práticos nos próprios aparelhos de trabalho, entrega do manual do usuário (`manual-do-usuario.md`) e acompanhamento inicial das primeiras operações, seguindo o roteiro preparado em `treinamento.md`.

Participaram **2 colaboradores**, conforme lista de presença assinada em anexo: **Carlos H. de Souza** (Administrativo) e **Edson Teodoro Eleuterio** (Diretor). Na avaliação rápida aplicada ao final do treinamento, ambos afirmaram ter conseguido realizar os exercícios propostos sozinhos (`Sim`) e responderam **"Nada"** ao serem questionados sobre o que mudariam no sistema. Quanto aos pontos de maior dificuldade, Carlos respondeu **"Nada"** e Edson apontou o módulo **"Financeiro"** como o que exigiu mais atenção inicial — reflexo da maior densidade de conceitos gerenciais (fluxo de caixa e DRE) dessa etapa.

## 6. Resultados e impacto na comunidade

Com a implantação em produção e a capacitação presencial da equipe, a Eletro Comercial Montesc passou a contar com uma ferramenta digital própria e sem custo mensal para substituir o controle manual em cadernos:

- **Visibilidade real do estoque e reposição:** saldos atualizados a cada entrada e saída, histórico imutável de movimentações e lista automática de itens abaixo do estoque mínimo.
- **Rastreabilidade por instalação:** cada retirada e devolução de material fica vinculada à respectiva Ordem de Serviço, permitindo saber quanto foi consumido e o custo real de cada serviço.
- **Visão financeira integrada:** contas a pagar geradas no recebimento de notas, contas a receber geradas no fechamento das OS, fluxo de caixa diário e DRE por competência com margem dos serviços.
- **Adesão imediata da equipe:** na avaliação prática do treinamento (01/12/2026), 100% dos participantes conseguiram realizar os exercícios sozinhos e não solicitaram alterações no sistema; o módulo de estoque e OS foi absorvido de imediato, enquanto o módulo financeiro conta com o apoio do manual do usuário entregue à empresa.

## 7. Dificuldades e aprendizados

A maior dificuldade do projeto foi compreender conceitos que eram novos para mim. Do lado técnico, recursos como triggers, procedures e Row Level Security exigiram estudo para entender não só como funcionam, mas por que fazia sentido colocar as regras de negócio dentro do banco de dados. Do lado da gestão, termos como DRE, SKU e custo médio também precisaram ser aprendidos para que o sistema refletisse a realidade financeira da empresa.

Esse esforço resultou nos principais aprendizados do projeto. Em banco de dados, aprendi a modelar um sistema em que o próprio banco garante as regras — o saldo só muda por movimentação, o histórico não pode ser apagado e cada perfil de usuário enxerga apenas o que lhe cabe —, e a verificar essas regras com testes automatizados. Em gestão financeira, entendi a diferença entre fluxo de caixa e resultado, como se calcula o custo médio de um produto e como medir a margem de cada atividade. Também aprendi a publicar um sistema de verdade, configurando banco, hospedagem e variáveis de ambiente para que ele ficasse disponível na internet.

O aprendizado mais importante, porém, foi ouvir o cliente. A ideia inicial era um controle de estoque e financeiro genérico; foi a conversa sobre a rotina da empresa que mostrou que o problema central era saber quanto material cada serviço consumia. Daí surgiram as ordens de serviço, que não estavam previstas no início e se tornaram uma das partes principais do sistema.

Se começasse o projeto de novo, faria duas coisas de forma diferente. Primeiro, organizaria o cronograma para finalizar o desenvolvimento com mais folga antes de dezembro, período de maior movimento da empresa — ainda assim, conseguimos realizar a implantação em 30/11 e o treinamento em 01/12 antes do pico de fim de ano. Segundo, reduziria o escopo inicial, concentrando o trabalho no controle de estoque e nas ordens de serviço e deixando o módulo financeiro para uma segunda fase, o que permitiria colocar o sistema em uso mais cedo.

## 8. Conclusão

Todos os objetivos propostos foram integralmente atingidos dentro das 260 horas previstas. A Eletro Comercial Montesc recebeu um sistema web funcional, hospedado em nuvem sem custo mensal, com controle imutável de estoque, rastreabilidade de material por Ordem de Serviço, visão financeira integrada, manual do usuário e equipe capacitada presencialmente — cumprindo o papel social e técnico da extensão universitária.

## Referências

- POSTGRESQL GLOBAL DEVELOPMENT GROUP. *PostgreSQL Documentation*. Disponível em: https://www.postgresql.org/docs/. Acesso em: 10 nov. 2026.
- SUPABASE. *Supabase Documentation — Row Level Security*. Disponível em: https://supabase.com/docs/guides/database/postgres/row-level-security. Acesso em: 10 nov. 2026.
- VERCEL. *Next.js Documentation*. Disponível em: https://nextjs.org/docs. Acesso em: 10 nov. 2026.
- BRASIL. Lei nº 13.709, de 14 de agosto de 2018. Lei Geral de Proteção de Dados Pessoais (LGPD). *Diário Oficial da União*, Brasília, DF, 15 ago. 2018. Disponível em: https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm. Acesso em: 10 nov. 2026.

## Anexos

1. Declaração da entidade beneficiada (`declaracao-montesc.md`, assinada)
2. Lista de presença do treinamento (`treinamento.md`, assinada)
3. Manual do usuário (`manual-do-usuario.md`)
4. Controle de horas (`controle-de-horas.xlsx`)
5. Modelo de dados (`docs/modelo.dbml`) e repositório no GitHub
