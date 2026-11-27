# Envio de material pelos Correios

Página independente do Professor Jazz para coletar os dados de envio do material didático.

- Página dos alunos: `/`
- Painel do professor (login com o e-mail de administrador): `/painel/`
- Os cadastros ficam na tabela `envios` do Supabase (projeto banco-questoes-ufu). Ao excluir esta página, apagar também a tabela: `drop table public.envios;`
