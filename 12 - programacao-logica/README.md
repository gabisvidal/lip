``` java
public class GerenciadorExcecoes {
    public static double dividir(int a, int b) {
        try {
            if (b == 0) {
                throw new ArithmeticException("Não é possível dividir por zero!");
            }
            return (double) a / b;
        } catch (ArithmeticException e) {
            System.out.println("Erro aritmético: " + e.getMessage());
            return 0.0; // Valor padrão em caso de erro
        } finally {
            System.out.println("Operação de divisão finalizada");
        }
    }
    
    public static void lerArquivo(String nomeArquivo) {
        try {
            // Simula leitura de arquivo
            if (!nomeArquivo.endsWith(".txt")) {
                throw new IllegalArgumentException("Arquivo deve ser .txt");
            }
            System.out.println("Lendo arquivo: " + nomeArquivo);
            // ... código de leitura ...
        } catch (IllegalArgumentException e) {
            System.out.println("Erro no argumento: " + e.getMessage());
        } catch (Exception e) {
            System.out.println("Erro inesperado: " + e.getMessage());
        } finally {
            System.out.println("Operação de leitura finalizada");
        }
    }
    
    public static void main(String[] args) {
        // Testando divisão
        System.out.println("Resultado: " + dividir(10, 2)); // Sucesso
        System.out.println("Resultado: " + dividir(10, 0)); // Exceção tratada

        
        // Testando leitura de arquivo
        lerArquivo("dados.txt"); // Sucesso
        lerArquivo("dados.pdf"); // Exceção tratada
    }
}
 
