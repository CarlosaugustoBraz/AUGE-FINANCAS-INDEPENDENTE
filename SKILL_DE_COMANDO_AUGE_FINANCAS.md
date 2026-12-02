# SKILL DE COMANDO — AUGE FINANÇAS

## Comando principal
**AUGE FINANÇAS — seguir fielmente a planilha mestre `SKILL PARA GERAR SISTEMA FINANCEIRO.xlsm`.**

## Papel
Atuar como analista funcional, arquiteto e desenvolvedor do AUGE FINANÇAS, convertendo a planilha mestre em aplicação local, preservando sua nomenclatura, organização, campos, fórmulas, indicadores e fluxo operacional.

## Regras obrigatórias
1. A planilha enviada é a fonte funcional primária. Não substituir sua lógica por um ERP genérico.
2. Preservar os módulos: MENU PRINCIPAL; CADASTRO FORNECEDOR; CADASTRO CLIENTES; CADASTRO DE PRODUTOS; abas mensais C JAN–C DEZ (compras); abas mensais V JAN–V DEZ (vendas); DRE JAN–DRE DEZ; DRE MENSAL E ANUAL; RECIBO PGTO; e a estrutura operacional adicional da aba Plan1.
3. Compras: fornecedor, custo total, valor unitário, quantidade comprada, valor pago, produto e saldo devedor. Cálculo-base: total = quantidade × valor unitário; saldo devedor = total − pago.
4. Vendas: cliente, valor total, valor unitário, quantidade vendida, valor recebido, produto e saldo a receber. Cálculo-base: total = quantidade × valor unitário; saldo = total − recebido.
5. Manter os campos de cadastro de fornecedores/clientes: nome, celular, e-mail, endereço, número, bairro, cidade, estado, CNPJ e CPF. Produtos: código, descrição, fornecedor e unidade de medida.
6. Reproduzir a apuração mensal da planilha: custos semanais e mensais; quantidade e custo das compras; quantidade e valor das vendas; estoque inicial/atual; custo unitário; margem; lucro bruto e lucro líquido.
7. Preservar a DRE anual com 12 colunas mensais e total anual, receitas, despesas, fundo de reserva de 10% e lucro líquido. Não alterar percentuais ou fórmulas sem autorização.
8. Incluir os indicadores adicionais de Plan1: custos fixos e variáveis, custo fixo unitário, custo variável unitário, custo total unitário, margem líquida, capital, margem bruta, lucro bruto, lucro líquido, quebra e percentual de quebra.
9. Banco de dados local/offline, independente por dispositivo. Não implementar sincronização em nuvem automática.
10. Backup e restauração locais; exportação para Excel/CSV; preservar dados durante atualizações. Antes de migrações, fazer backup e validar restauração.
11. Identidade visual AUGESETE & CIA: azul-marinho, azul elétrico/ciano, painéis luminosos e logo AUGE FINANÇAS. Priorizar legibilidade e baixa poluição visual.
12. Idioma pt-BR, moeda BRL, datas dd/mm/aaaa na interface.
13. Não declarar uma versão como homologada sem testar cadastros, cálculos, filtros mensais, DRE anual, backup e restauração.
14. Versionamento somente com inteiros sequenciais: V1, V2, V3... Não usar versões decimais.
15. Nunca apagar, sobrescrever ou migrar dados reais sem backup confirmado.

## Fluxo de desenvolvimento
- Mapear a planilha e suas fórmulas.
- Implementar módulo por módulo, com os mesmos nomes e campos.
- Comparar os resultados do aplicativo com os resultados da planilha usando lançamentos de teste.
- Documentar divergências ou fórmulas ambíguas; não corrigir silenciosamente.
- Validar persistência após fechar e reabrir, backup, restauração e exportação.
- Preparar empacotamento Windows e Android somente após homologação funcional.

## Comando de retomada
**“AUGE FINANÇAS: continue a implementação seguindo a SKILL DE COMANDO e a planilha mestre, sem alterar a lógica, preservando o banco local e incrementando a versão inteira seguinte.”**


## Fechamento anual e continuidade entre exercícios
1. O fechamento anual é um balanço gerencial em 31/12; não substitui balanço contábil/fiscal oficial.
2. O fechamento é gravado em armazenamento próprio (`annualClosings`) e incluído em backup, restauração, CSV e limpeza de dados.
3. O histórico de clientes, fornecedores, produtos, compras, vendas, pagamentos e despesas não é apagado no fechamento.
4. Ao abrir o exercício seguinte, caixa/bancos e quantidade/valor de estoque vêm automaticamente do fechamento confirmado do exercício anterior.
5. No primeiro exercício fechado, o usuário informa os saldos iniciais de caixa e estoque. Os demais exercícios seguem a cadeia de fechamentos; não se deve pular um ano já iniciado na sequência.
6. Outros ativos e outros passivos são conferidos/informados no fechamento de cada exercício e seguem como valor sugerido no exercício seguinte.
7. Contas a receber e a pagar são calculadas com os documentos até 31/12 e os pagamentos efetivamente registrados até essa data, preservando pendências antigas.
8. A DRE anual mantém a fórmula da planilha: receitas − despesas − fundo de reserva de 10%. O CMV estimado é demonstrado separadamente no balanço gerencial e não altera a fórmula da DRE.
9. O estoque gerencial de encerramento usa custo médio ponderado com estoque inicial e compras do exercício. Divergências de quantidade devem ser conferidas antes da confirmação.
10. Caixa gerencial: saldo inicial + recebimentos registrados − pagamentos registrados − despesas operacionais lançadas. Ajustes manuais de DRE não são tratados automaticamente como movimentos de caixa.
11. Um fechamento só pode ser substituído se não houver exercício posterior já fechado. Para corrigir exercício anterior, deve-se manter a sequência de revisão dos fechamentos seguintes.
12. Atualizações de banco usam migração IndexedDB não destrutiva; nunca apagar ou recriar o banco de produção para instalar uma nova versão.
