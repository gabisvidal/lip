``` java

public class LojaOnline {
    private static int totalVendas = 0; // Contador compartilhado
    private static int estoque = 100; // Estoque compartilhado
    
    static class Vendedor implements Runnable {
        private String nome;
        
        public Vendedor(String nome) {
            this.nome = nome;
        }
        
        @Override
        public void run() {
            for (int i = 0; i < 10; i++) {
                if (estoque > 0) {
                    estoque--; // Diminui estoque
                    totalVendas++; // Aumenta vendas
                    System.out.printf("%s vendeu! Estoque: %d, Total: %d%n", 
                        nome, estoque, totalVendas);
                } else {
                    System.out.println(nome + " tentou vender, mas acabou estoque!");
                    break;
                }
                try {
                    Thread.sleep(100); // Simula tempo de processamento
                } catch (InterruptedException e) {
                    break;
                }
            }
        }
    }
    
    public static void main(String[] args) {
        // Três vendedores trabalhando simultaneamente
        Thread joao = new Thread(new Vendedor("João"));
        Thread maria = new Thread(new Vendedor("Maria"));
        Thread pedro = new Thread(new Vendedor("Pedro"));
        
        joao.start(); // Inicia thread do João
        maria.start(); // Inicia thread da Maria
        pedro.start(); // Inicia thread do Pedro
    }
}

