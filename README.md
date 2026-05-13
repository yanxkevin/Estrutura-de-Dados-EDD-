import java.sql.*;
import java.util.ArrayList;
import java.util.List;

class Conexao {
    private static final String URL = "jdbc:mysql://localhost:3306/clinica";
    private static final String USER = "root";
    private static final String PASSWORD = "1234";

    public static Connection conectar() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASSWORD);
    }
}

class MedicoDAO {

    public void inserir(Medico m) {
        String sql = "INSERT INTO medico (nome, telefone, senha, crm, especialidade) VALUES (?, ?, ?, ?, ?)";

        try (Connection conn = Conexao.conectar();
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setString(1, m.getNome());
            stmt.setString(2, m.getTelefone());
            stmt.setString(3, m.getSenha());
            stmt.setString(4, m.getCrm());
            stmt.setString(5, m.getEspecialidade());

            stmt.executeUpdate();

        } catch (SQLException e) {
            System.out.println("Erro ao inserir médico: " + e.getMessage());
        }
    }

    public List<Medico> listar() {
        List<Medico> lista = new ArrayList<>();
        String sql = "SELECT * FROM medico";

        try (Connection conn = Conexao.conectar();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {

            while (rs.next()) {
                Medico m = new Medico(
                        rs.getString("nome"),
                        rs.getString("telefone"),
                        rs.getString("senha"),
                        rs.getString("crm"),
                        rs.getString("especialidade")
                );
                lista.add(m);
            }

        } catch (SQLException e) {
            System.out.println("Erro ao listar médicos: " + e.getMessage());
        }

        return lista;
    }

    public void atualizar(String crm, String novoTelefone) {
        String sql = "UPDATE medico SET telefone = ? WHERE crm = ?";

        try (Connection conn = Conexao.conectar();
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setString(1, novoTelefone);
            stmt.setString(2, crm);

            stmt.executeUpdate();

        } catch (SQLException e) {
            System.out.println("Erro ao atualizar médico: " + e.getMessage());
        }
    }

    public void deletar(String crm) {
        String sql = "DELETE FROM medico WHERE crm = ?";

        try (Connection conn = Conexao.conectar();
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setString(1, crm);
            stmt.executeUpdate();

        } catch (SQLException e) {
            System.out.println("Erro ao deletar médico: " + e.getMessage());
        }
    }
}

class RecepcionistaDAO {

    public void inserir(Recepcionista r) {
        String sql = "INSERT INTO recepcionista (nome, telefone, senha, cpf) VALUES (?, ?, ?, ?)";

        try (Connection conn = Conexao.conectar();
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setString(1, r.getNome());
            stmt.setString(2, r.getTelefone());
            stmt.setString(3, r.getSenha());
            stmt.setString(4, r.getCpf());

            stmt.executeUpdate();

        } catch (SQLException e) {
            System.out.println("Erro ao inserir recepcionista: " + e.getMessage());
        }
    }

    public List<Recepcionista> listar() {
        List<Recepcionista> lista = new ArrayList<>();
        String sql = "SELECT * FROM recepcionista";

        try (Connection conn = Conexao.conectar();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {

            while (rs.next()) {
                Recepcionista r = new Recepcionista(
                        rs.getString("nome"),
                        rs.getString("telefone"),
                        rs.getString("senha"),
                        rs.getString("cpf")
                );
                lista.add(r);
            }

        } catch (SQLException e) {
            System.out.println("Erro ao listar recepcionistas: " + e.getMessage());
        }

        return lista;
    }

    public void atualizar(String cpf, String novoTelefone) {
        String sql = "UPDATE recepcionista SET telefone = ? WHERE cpf = ?";

        try (Connection conn = Conexao.conectar();
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setString(1, novoTelefone);
            stmt.setString(2, cpf);

            stmt.executeUpdate();

        } catch (SQLException e) {
            System.out.println("Erro ao atualizar recepcionista: " + e.getMessage());
        }
    }

    public void deletar(String cpf) {
        String sql = "DELETE FROM recepcionista WHERE cpf = ?";

        try (Connection conn = Conexao.conectar();
             PreparedStatement stmt = conn.prepareStatement(sql)) {

            stmt.setString(1, cpf);
            stmt.executeUpdate();

        } catch (SQLException e) {
            System.out.println("Erro ao deletar recepcionista: " + e.getMessage());
        }
    }
}
