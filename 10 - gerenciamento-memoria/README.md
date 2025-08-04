### Demonstração funcional com Java:


``` java
import java.util.*;
import java.util.stream.Collectors;
public class AnalisadorVendas {
    static class Venda {
        private String produto;
        private double valor;
        private String vendedor;
        
        public Venda(String produto, double valor, String vendedor) {
            this.produto = produto;
            this.valor = valor;
            this.vendedor = vendedor;
        }
        
        public String getProduto() { return produto; }
        public double getValor() { return valor; }
        public String getVendedor() { return vendedor; }
    }
    
    public static void main(String[] args) {
        List<Venda> vendas = Arrays.asList(
            new Venda("Notebook Dell", 2500.00, "João"),
            new Venda("Mouse", 45.00, "Maria"),
            new Venda("Teclado Mecânico", 350.00, "João"),
            new Venda("Monitor 24\"", 800.00, "Pedro")
        );
        
        // Pipeline funcional: filtrar -> transformar -> somar
        double lucroTotal = vendas.stream()
            .filter(venda -> venda.getValor() >= 100) // Só vendas importantes
            .mapToDouble(venda -> venda.getValor() * 0.9) // Calcula lucro (90%)
            .sum(); // Soma tudo
        
        System.out.printf("Lucro total: R$ %.2f\n", lucroTotal);
        
        // Encontrar maior venda usando reduce
        Optional<Venda> maiorVenda = vendas.stream()
            .reduce((v1, v2) -> v1.getValor() > v2.getValor() ? v1 : v2);
        
        maiorVenda.ifPresent(venda ->
            System.out.println("Maior venda: " + venda.getProduto()));
        
        // Agrupar vendas por vendedor
        Map<String, Double> vendasPorVendedor = vendas.stream()
            .collect(Collectors.groupingBy(
                Venda::getVendedor, // Agrupa por vendedor
                Collectors.summingDouble(Venda::getValor) // Soma valores
            ));
        
        vendasPorVendedor.forEach((vendedor, total) ->
            System.out.printf("%s: R$ %.2f\n", vendedor, total));
    }
}
