import sqlite3



\# Cria banco maior

con = sqlite3.connect("loja\_grande.db")

cur = con.cursor()



\# Tabela clientes

cur.execute("""

CREATE TABLE clientes (

&nbsp;   id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;   nome TEXT,

&nbsp;   idade INTEGER,

&nbsp;   cidade TEXT,

&nbsp;   email TEXT

);

""")



clientes = \[

&nbsp;   ("Maria", 30, "São Paulo", "maria@email.com"),

&nbsp;   ("João", 25, "Rio de Janeiro", "joao@email.com"),

&nbsp;   ("Ana", 40, "Belo Horizonte", "ana@email.com"),

&nbsp;   ("Carlos", 35, "Salvador", "carlos@email.com"),

&nbsp;   ("Beatriz", 28, "Curitiba", "beatriz@email.com"),

&nbsp;   ("Lucas", 22, "Fortaleza", "lucas@email.com"),

&nbsp;   ("Fernanda", 32, "Porto Alegre", "fernanda@email.com"),

&nbsp;   ("Marcos", 45, "Recife", "marcos@email.com"),

&nbsp;   ("Patrícia", 38, "Brasília", "patricia@email.com"),

&nbsp;   ("Rafael", 27, "Manaus", "rafael@email.com")

]

cur.executemany("INSERT INTO clientes (nome, idade, cidade, email) VALUES (?, ?, ?, ?)", clientes)



\# Tabela produtos

cur.execute("""

CREATE TABLE produtos (

&nbsp;   id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;   nome TEXT,

&nbsp;   categoria TEXT,

&nbsp;   preco REAL

);

""")



produtos = \[

&nbsp;   ("Teclado", "Informática", 150.0),

&nbsp;   ("Monitor", "Informática", 800.0),

&nbsp;   ("Camiseta", "Vestuario", 50.0),

&nbsp;   ("Calça Jeans", "Vestuario", 120.0),

&nbsp;   ("Mouse", "Informática", 100.0),

&nbsp;   ("Fone de Ouvido", "Informática", 200.0),

&nbsp;   ("Tênis", "Calçados", 250.0),

&nbsp;   ("Boné", "Acessórios", 40.0),

&nbsp;   ("Cadeira Gamer", "Móveis", 900.0),

&nbsp;   ("Mesa Escritório", "Móveis", 700.0)

]

cur.executemany("INSERT INTO produtos (nome, categoria, preco) VALUES (?, ?, ?)", produtos)



\# Tabela pedidos

cur.execute("""

CREATE TABLE pedidos (

&nbsp;   id INTEGER PRIMARY KEY AUTOINCREMENT,

&nbsp;   cliente\_id INTEGER,

&nbsp;   produto\_id INTEGER,

&nbsp;   quantidade INTEGER,

&nbsp;   total REAL,

&nbsp;   FOREIGN KEY(cliente\_id) REFERENCES clientes(id),

&nbsp;   FOREIGN KEY(produto\_id) REFERENCES produtos(id)

);

""")



pedidos = \[

&nbsp;   (1, 1, 2, 150.0\*2),

&nbsp;   (2, 3, 1, 50.0),

&nbsp;   (4, 2, 1, 800.0),

&nbsp;   (5, 5, 1, 120.0),

&nbsp;   (6, 4, 2, 900.0),

&nbsp;   (7, 7, 3, 200.0),

&nbsp;   (8, 6, 4, 700.0),

&nbsp;   (9, 8, 5, 100.0),

&nbsp;   (10, 9, 6, 200.0),

&nbsp;   (10, 10, 7, 250.0)

]

cur.executemany("INSERT INTO pedidos (cliente\_id, produto\_id, quantidade, total) VALUES (?, ?, ?, ?)", pedidos)



\# Salva e fecha

con.commit()

con.close()

print(" Banco 'loja\_grande.db' criado com sucesso!")



