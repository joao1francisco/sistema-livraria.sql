# sistema-livraria.sql
-- Criar tabelas
CREATE TABLE usuarios (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    data_criacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE produtos (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    preco DECIMAL(10, 2) NOT NULL,
    estoque INT DEFAULT 0
);

CREATE TABLE pedidos (
    id INT PRIMARY KEY AUTO_INCREMENT,
    usuario_id INT NOT NULL,
    data_pedido TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10, 2),
    FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

-- Inserir dados
INSERT INTO usuarios (nome, email) VALUES 
('João Silva', 'joao@example.com'),
('Maria Santos', 'maria@example.com'),
('Pedro Costa', 'pedro@example.com');

INSERT INTO produtos (nome, preco, estoque) VALUES 
('Notebook', 2500.00, 10),
('Mouse', 50.00, 100),
('Teclado', 150.00, 50);

INSERT INTO pedidos (usuario_id, total) VALUES 
(1, 2700.00),
(2, 200.00),
(3, 2650.00);

SELECT 
    c.nome AS nome_cliente,
    l.nome AS nome_livro
FROM compras cp
INNER JOIN clientes c ON cp.id_cliente = c.id
INNER JOIN livros l ON cp.id_livro = l.id;
