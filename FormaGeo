import java.util.Scanner;
public class AtividadeFormaGeo {


   public static void main(String[] args) {
       Scanner scanner = new Scanner(System.in);
       int opcao;


       do {
           System.out.println("\n--- CALCULADORA DE ÁREAS ---");
           System.out.println("1. Retângulo");
           System.out.println("2. Círculo");
           System.out.println("3. Triângulo");
           System.out.println("0. Sair");
           System.out.print("Escolha uma opção: ");
           opcao = scanner.nextInt();
           scanner.nextLine();


           switch (opcao) {
               case 1:
                   System.out.print("Base do Retângulo: ");
                   double baseRet = scanner.nextDouble();
                   scanner.nextLine();
                   System.out.print("Altura do Retângulo: ");
                   double alturaRet = scanner.nextDouble();
                   scanner.nextLine();
                   System.out.println("Área: " + (baseRet * alturaRet));
                   break;
               case 2:
                   System.out.print("Raio do Círculo: ");
                   double raioCirc = scanner.nextDouble();
                   scanner.nextLine();
                   System.out.println("Área: " + (Math.PI * raioCirc * raioCirc));
                   break;
               case 3:
                   System.out.print("Base do Triângulo: ");
                   double baseTri = scanner.nextDouble();
                   scanner.nextLine();
                   System.out.print("Altura do Triângulo: ");
                   double alturaTri = scanner.nextDouble();
                   scanner.nextLine();
                   System.out.println("Área: " + ((baseTri * alturaTri) / 2));
                   break;
               case 0:
                   System.out.println("Saindo...");
                   break;
               default:
                   System.out.println("Opção inválida. Tente novamente.");
           }


           if (opcao != 0) {
               System.out.println("\nPressione Enter para continuar...");
               scanner.nextLine();
           }


       } while (opcao != 0);


       scanner.close();
   }
}
