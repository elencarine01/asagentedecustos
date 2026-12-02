# A.S. Móveis — Gestão e Custos

Primeira versão funcional (MVP) do sistema de gestão de custos e precificação.

## Requisitos
- Node.js 20 ou superior
- npm

## Executar localmente
1. Extraia o ZIP.
2. Abra a pasta `as_moveis_app` no terminal ou VS Code.
3. Execute `npm install`.
4. Execute `npm run dev`.
5. Abra o endereço local indicado pelo Vite (normalmente http://localhost:5173).

## O que já funciona
- Navegação entre módulos.
- Cadastro e exclusão de materiais, com persistência no navegador (localStorage).
- Exportação da lista de materiais em CSV.
- Calculadora preliminar de preço por custeio por absorção + mark-up.
- Mark-up com lucro desejado sobre o custo e tributos percentuais informados.
- Salvamento de orçamentos localmente.
- Dashboard inicial e telas preparadas para produção, análises e configurações.

## Atenção
Esta versão ainda não possui banco de dados em nuvem, login, sincronização entre dispositivos ou simulação Monte Carlo.
Os dados do navegador ficam apenas neste computador/navegador. Faça backup/exportação dos materiais.
Os gráficos do dashboard são demonstrativos e estão identificados como estrutura sem histórico real.
Não foram inventados valores para tributos, folha, despesas administrativas ou encargos.
A calculadora considera:
Preço = Custo de fabricação × (1 + lucro desejado sobre custo) / (1 - tributos sobre venda)
A fórmula é preliminar e deve ser complementada quando forem informados regime tributário, despesas administrativas, taxas financeiras e demais componentes do mark-up.
