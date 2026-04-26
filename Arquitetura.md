# Arquitetura do Sistema

## dados.py

Responsável pelo armazenamento de dados.

Contém:

- produtos
- encomendas
- métodos de pagamento
- métodos de envio
- estados de encomenda
- datas bloqueadas
- stock máximo mensal
- lista de compras

---

## produtos.py

Responsável pela gestão de produtos.

Funções principais:

- listar produtos
- procurar produtos
- aplicar filtros
- gerir promoções
- gerir avaliações

---

## encomendas.py

Responsável pela gestão de encomendas.

Funções principais:

- criar encomendas
- cancelar encomendas
- alterar datas
- calcular totais
- gerir stock

---

## admin.py

Responsável pelas funcionalidades administrativas.

Funções principais:

- gerir produtos
- gerir stock
- gerir promoções
- gerir encomendas
- gerir histórico

---

## user.py

Responsável pelas ações do utilizador.

Funções principais:

- fazer pedidos
- adicionar comentários
- consultar pedidos

---

## main.py

Responsável pela interface principal do sistema.