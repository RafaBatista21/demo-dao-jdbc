# 🚀 Demo DAO com JDBC

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=java&logoColor=white) ![JDBC](https://img.shields.io/badge/JDBC-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-4.0-C71A36?style=flat-square&logo=apache-maven&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-RafaBatista21-181717?style=flat-square&logo=github&logoColor=white)

## 📋 Visão Geral
Este projeto demonstra a implementação do padrão **DAO (Data Access Object)** usando **JDBC** para acesso a banco de dados MySQL. A aplicação exemplifica operações CRUD (Create, Read, Update, Delete) com camadas bem definidas, incluindo entidades, interfaces DAO, implementações, e testes. É um exemplo prático de arquitetura limpa para aplicações Java com persistência via JDBC, sem frameworks ORM como Hibernate.

## 🎯 Objetivos
- Implementar o padrão **DAO** para separar lógica de negócio e acesso a dados.
- Realizar operações **CRUD** usando **JDBC** puro com MySQL.
- Estruturar o projeto com **entidades**, **interfaces DAO**, e **implementações**.
- Configurar conexão com MySQL via **XAMPP** e gerenciar o banco com **MySQL Workbench** para desenvolvimento local.
- Demonstrar boas práticas de tratamento de exceções e fechamento de recursos.

## 🛠️ Tecnologias Utilizadas
| Tecnologia          | Descrição                                   |
|---------------------|---------------------------------------------|
| **Java 17**         | Linguagem principal                         |
| **JDBC**            | API para acesso a bancos relacionais        |
| **MySQL (XAMPP, MySQL Workbench)** | Banco de dados relacional e ferramenta de gerenciamento |
| **Maven**           | Gerenciamento de dependências e build       |
| **Spring Tools Suite (STS)** | IDE para desenvolvimento          |

## 📐 Estrutura do Projeto
- **Entidades**: Classes de modelo (ex.: `Cliente`, `Pedido`).
- **Interfaces DAO**: Definições de contratos (ex.: `ClienteDAO` com métodos CRUD).
- **Implementações DAO**: Lógica de acesso ao banco (ex.: `ClienteDAOImpl` com JDBC).
- **Testes**: Classe principal para demonstrar o uso (ex.: `Main` com exemplos de CRUD).
- **Configuração**: Classe para conexão com o banco (ex.: `ConnectionFactory`).

## ⚙️ Configuração e Execução
1. **Pré-requisitos**:
   - Java 17 (JDK).
   - Maven instalado.
   - XAMPP (MySQL rodando na porta 3306).
   - MySQL Workbench para gerenciamento do banco.
   - STS ou IDE compatível.

2. **Configuração do Banco**:
   - Inicie o MySQL no XAMPP.
   - Abra o MySQL Workbench e conecte-se ao servidor MySQL (localhost:3306, usuário padrão: `root`, senha: definida no XAMPP).
   - Crie o banco de teste:
     ```sql
     CREATE DATABASE demo_dao;
     USE demo_dao;
     CREATE TABLE clientes (
         id INT PRIMARY KEY AUTO_INCREMENT,
         nome VARCHAR(100) NOT NULL
     );
     CREATE TABLE pedidos (
         id INT PRIMARY KEY AUTO_INCREMENT,
         id_cliente INT,
         valor DECIMAL(10,2),
         FOREIGN KEY (id_cliente) REFERENCES clientes(id)
     );
     ```

3. **Configuração do Projeto**:
   - Clone o repositório:
     ```bash
     git clone https://github.com/RafaBatista21/demo_dao_jdbc
     ```
   - Configure o `ConnectionFactory.java` com as credenciais do MySQL:
     ```java
     private static final String URL = "jdbc:mysql://localhost:3306/demo_dao";
     private static final String USER = "root";
     private static final String PASS = "sua_senha";
     ```
   - Atualize as dependências:
     ```bash
     mvn clean install
     ```

4. **Execução**:
   - Rode a classe `Main` no STS: `Run As > Java Application`.
   - A aplicação executa exemplos de CRUD no console.

5. **Testes**:
   - Execute `Main.main()` para ver operações de inserção, busca, atualização e exclusão.
   - Use o MySQL Workbench para verificar as alterações no banco.

## 💻 Exemplo de Código
```java
// Entidade Cliente
public class Cliente {
    private int id;
    private String nome;

    public Cliente(int id, String nome) {
        this.id = id;
        this.nome = nome;
    }
    // Getters e setters
}

// Interface DAO
public interface ClienteDAO {
    void inserir(Cliente cliente);
    Cliente buscarPorId(int id);
    void atualizar(Cliente cliente);
    void deletar(int id);
    List<Cliente> listarTodos();
}

// Implementação DAO
public class ClienteDAOImpl implements ClienteDAO {
    private static final String URL = "jdbc:mysql://localhost:3306/demo_dao";
    private static final String USER = "root";
    private static final String PASS = "sua_senha";

    private Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }

    @Override
    public void inserir(Cliente cliente) {
        String sql = "INSERT INTO clientes (nome) VALUES (?)";
        try (Connection conn = getConnection();
             PreparedStatement pstmt = conn.prepareStatement(sql)) {
            pstmt.setString(1, cliente.getNome());
            pstmt.executeUpdate();
        } catch (SQLException e) {
            System.out.println("Erro ao inserir: " + e.getMessage());
        }
    }

    // Outros métodos (buscarPorId, atualizar, deletar, listarTodos)...
}

// Classe Principal
public class Main {
    public static void main(String[] args) {
        ClienteDAO dao = new ClienteDAOImpl();
        
        // Inserir
        dao.inserir(new Cliente(0, "Rafael"));
        
        // Listar
        for (Cliente c : dao.listarTodos()) {
            System.out.println("ID: " + c.getId() + ", Nome: " + c.getNome());
        }
    }
}
```

## 🛡️ Tratamento de Exceções
- Implementação de try-with-resources para fechamento automático de conexões.
- Captura de `SQLException` com mensagens claras.
- Validações básicas nos métodos DAO para evitar erros de banco.

## 🤝 Como Contribuir
1. Fork o repositório.
2. Crie uma branch: `git checkout -b minha-feature`.
3. Faça commit: `git commit -m "Adiciona feature"`.
4. Envie para o repositório: `git push origin minha-feature`.
5. Abra um Pull Request.

## 👨‍💻 Autor
**Rafael Batista**  
Desenvolvedor em formação, apaixonado por Java, padrões de projeto e persistência de dados.  
📍 [GitHub](https://github.com/RafaBatista21) | 📧 Contato: rafa.rbf@hotmail.com | 🔗 [LinkedIn]([https://www.linkedin.com/in/rafael-batista](https://www.linkedin.com/in/rafael-batista-dev21/))

## 📜 Licença
[MIT License](LICENSE) - Use e modifique livremente o projeto.
