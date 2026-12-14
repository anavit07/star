# Painel do Turno — Torno Star

Aplicação web para registrar e analisar um turno de usinagem em torno CNC tipo Swiss.

## Funcionalidades

- Login com e-mail e senha e recuperação de senha.
- Cálculo de OEE por disponibilidade, performance e qualidade.
- Registro de peças boas, refugo, setup e ordens/blocos de produção.
- Registro de paradas por código, duração, causa e ação tomada.
- Estimativa do impacto das paradas e do potencial do turno.
- Medições de qualidade, conferência de ferramentas e checklist de processo.
- Análise de causa raiz, proposta de melhoria e ação para o próximo turno.
- Relatório do turno e relatório semanal para copiar ou imprimir.
- Persistência local no navegador e sincronização opcional em nuvem.

## Tecnologia

- HTML, CSS e JavaScript em arquivo único.
- Supabase Auth para autenticação.
- Supabase Postgres/REST para sincronização, quando configurado.
- `localStorage` para continuidade local entre aberturas.

## Configuração

Para usar em outro ambiente, crie seu próprio projeto Supabase, configure autenticação por e-mail/senha, crie a tabela esperada pela aplicação e substitua a URL e a chave pública/anon no código. Ative Row Level Security e políticas restritivas antes de armazenar dados reais. Nunca publique chave `service_role`, senha ou dados internos da empresa.

## Segurança e privacidade

Este projeto nasceu de um problema real de processo. Antes de divulgar uma versão pública, revise códigos internos, nomes, parâmetros operacionais, permissões do banco e qualquer dado de produção. A chave pública/anon do Supabase só é segura quando acompanhada de RLS e políticas corretas.
