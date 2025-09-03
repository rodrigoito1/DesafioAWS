Data: 02/09/2025  
Empresa: Abstergo Industries  
Nome: Rodrigo Ito  

---

## Introdução
A Abstergo Industries está sempre em busca de maneiras de reduzir custos e tornar suas operações mais eficientes.  
Hoje, grande parte da infraestrutura de TI ainda é local (servidores, bancos de dados, armazenamento físico), o que gera altos gastos de manutenção e limita a flexibilidade da empresa.  

A proposta aqui é mostrar como a **migração para a AWS** pode ajudar a empresa a economizar, ganhar agilidade e estar mais preparada para o futuro.  

---

## Descrição do Projeto
O projeto consiste em adotar alguns serviços-chave da AWS que atacam diretamente os maiores custos atuais: servidores, bancos de dados e armazenamento de arquivos.  
Com eles, a empresa passa a **pagar só pelo que usa**, ganha escalabilidade automática e reduz a necessidade de manter infraestrutura física cara e rígida.  

---

### Etapa 1:
- **Amazon EC2 com Auto Scaling + Savings Plans**  
  **Foco da ferramenta:** Servidores na nuvem que se ajustam sozinhos à demanda.  
  **Caso de uso:**  
  Hoje, os sistemas (como o ERP e a gestão de pedidos) precisam rodar em servidores que ficam ociosos a maior parte do tempo, só para dar conta dos picos ocasionais.  
  Com o EC2, esses servidores aumentam ou diminuem automaticamente de acordo com o movimento. Além disso, com os *Savings Plans*, cargas previsíveis podem ter grandes descontos.  
  Resultado: menos desperdício, mais eficiência e uma conta de energia bem mais leve.  

---

### Etapa 2:
- **Amazon RDS (Relational Database Service)**  
  **Foco da ferramenta:** Banco de dados gerenciado pela AWS.  
  **Caso de uso:**  
  A Abstergo lida com uma enorme quantidade de dados sensíveis: clientes, fornecedores, estoque, faturamento. Hoje, manter isso em servidores locais significa alto custo de equipe, hardware e risco de falhas.  
  O RDS cuida de toda a parte pesada — backups, atualizações, segurança — deixando a equipe livre para focar no que importa: usar os dados para gerar valor ao negócio.  
  Além disso, é muito mais fácil crescer conforme a necessidade, sem precisar comprar novas máquinas.  

---

### Etapa 3:
- **Amazon S3 (Simple Storage Service)**  
  **Foco da ferramenta:** Armazenamento seguro e barato para documentos e históricos.  
  **Caso de uso:**  
  Notas fiscais, relatórios contábeis e registros precisam ser guardados por anos, mas não são acessados com frequência.  
  Guardar tudo isso em discos locais custa caro e ocupa espaço.  
  Com o S3, esses arquivos ficam disponíveis a qualquer momento, com segurança de nível mundial e a um custo muito mais baixo. Para documentos que quase nunca são consultados, ainda existe a opção do **S3 Glacier**, que é ainda mais barato.  

---

## Benefícios Esperados
- Custos menores com infraestrutura e manutenção.  
- Sistemas que crescem e diminuem automaticamente, de acordo com a demanda.  
- Mais segurança e conformidade com as exigências do setor farmacêutico.  
- Maior disponibilidade dos sistemas críticos, sem depender de servidores locais.  
- Agilidade para criar novos ambientes de teste, relatórios e análises de dados.  

---

## Conclusão
Migrar para a AWS é mais do que uma mudança tecnológica — é uma forma de tornar a Abstergo Industries **mais eficiente, competitiva e preparada para o futuro**.  

Com EC2, RDS e S3, a empresa pode:  
- **Economizar até 40%** nos custos de TI.  
- Garantir que os sistemas nunca parem em momentos críticos.  
- Cumprir as exigências regulatórias do setor com mais tranquilidade.  
- Abrir espaço para inovação, como análise de dados em tempo real e automação logística.  

Em resumo, o cloud é o caminho para fazer mais com menos, sem perder segurança e confiabilidade.  

