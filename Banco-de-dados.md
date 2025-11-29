### O sistema usa de diversas procedures para realizar ações no sistema todo, como mostrado em algumas telas de:
* [Adicionar produto](https://github.com/arthursreimberg/Sonatto-Ecommerce/wiki/Tela-de-adicionar-produto)
* [Editar produto](https://github.com/arthursreimberg/Sonatto-Ecommerce/wiki/Tela-de-editar-produto)
* [Remover produto](https://github.com/arthursreimberg/Sonatto-Ecommerce/wiki/Tela-de-remover-produto)

### Escolhemos criar e usar o sistema desse modo (com as stored procedures) por diversas causas:

## Segurança, as procedures:
* evitam SQL injection (parâmetros são tratados no servidor).
* ocultam a lógica interna do banco.
* permitem restringir permissões:
→ o usuário da aplicação pode ter permissão apenas de executar a procedure, sem permissão de UPDATE/DELETE direto nas tabelas.
* Isso limita danos caso o app seja comprometido.

## Controle transacional mais confiável, em operações críticas (e-commerce tem muitas):
* criar pedido
* atualizar estoque
* registrar pagamento
* deletar usuário
* adicionar produto

### A procedure garante que tudo acontece dentro da mesma transação.
* Se algo falha → rollback automático.
Isso evita:
1. estoque negativo
1. pedidos inconsistentes
1. dados duplicados
1. cadastros incompletos

## Melhor performance, Stored procedures são:

* ✔ pré-compiladas pelo SQL
* ✔ otimizadas pelo Query Engine
* ✔ executadas diretamente no servidor
* ✔ evitam envio de múltiplas queries e processamento desnecessário no ASP.NET
### Para operações intensivas (buscar produtos, filtrar catálogo, etc.), isso traz desempenho perceptível.

## Centralização da lógica crítica no banco, em um e-commerce, regras importantes como:
* validação de estoque
* cálculo de preço/ desconto
* verificação de permissão
* integridade referencial
* regras de exclusão lógica
* podem ser centralizadas em procedures, evitando duplicação e garantindo consistência.
### Se amanhã for necessário mudar ou atualizar o sistema, a lógica do banco continua igual.

## Manutenção e versionamento mais fáceis, alterar lógica de uma procedure:
* não requer recompile do backend
* não quebra o deploy do ASP.NET
* pode ser versionado no banco
* impacta todos os serviços que utilizam o banco sem alterar o código da API
### Mudanças pequenas ficam muito mais rápidas.

## Menos código repetido no ASP.NET Core, pois ao invés de reescrever em C#:
* validações
* joins complexos
* updates em várias tabelas
* transações
### Você simplesmente chama:
<img width="545" height="182" alt="image" src="https://github.com/user-attachments/assets/9719a75f-6d10-4f87-9fd3-4ec3a0699fc7" />

## Melhor escalabilidade, com a lógica pesada no banco:
* o servidor ASP.NET fica mais leve
* menos CPU no backend
* menos tráfego entre app ↔ banco
* mais usuários simultâneos suportados
### Isso ajuda quando o e-commerce cresce.
