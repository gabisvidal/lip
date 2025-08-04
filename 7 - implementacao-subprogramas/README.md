
``` java
// Classe base para todas as pessoas
public class Pessoa {
    protected String nome;
    protected String telefone;
    
    public Pessoa(String nome, String telefone) {
        this.nome = nome;
        this.telefone = telefone;
    }
    
    public void mostrarInfo() {
        System.out.println("Nome: " + nome + " | Tel: " + telefone);
    }
}

// Cliente herda de Pessoa
public class Cliente extends Pessoa {
    private String endereco;
    private int totalServicos = 0;
    
    public Cliente(String nome, String telefone, String endereco) {
        super(nome, telefone); // Usa o construtor da classe pai
        this.endereco = endereco;
    }
    
    public void adicionarServico() {
        totalServicos++;
        if (totalServicos > 5) {
            System.out.println(nome + " é cliente VIP!");
        }
    }
}

// Classe abstrata para aparelhos
public abstract class Aparelho {
    protected String marca;
    protected String modelo;
    protected String defeito;
    
    public Aparelho(String marca, String modelo, String defeito) {
        this.marca = marca;
        this.modelo = modelo;
        this.defeito = defeito;
    }
    
    // Cada tipo de aparelho implementa sua própria forma de diagnosticar
    public abstract String diagnosticar();
}

// Celular implementa diagnóstico específico
public class Celular extends Aparelho {
    public Celular(String marca, String modelo, String defeito) {
        super(marca, modelo, defeito);
    }
    
    @Override
    public String diagnosticar() {
        if (defeito.contains("tela")) {
            return "Possível troca de display";
        } else if (defeito.contains("bateria")) {
            return "Bateria pode estar viciada";
        }
        return "Precisa de análise detalhada";
    }
}

