import java.util.Scanner;
public class Main {
    public static void main(String[] args) {
        Scanner girdi = new Scanner(System.in);

        System.out.print("Lütfen bir sayı giriniz:");
        int n = girdi.nextInt();

        double toplam = 0.0;

        for(double i=1; i<=n; i++){
            toplam += (1/i);

        }
        System.out.println(toplam);


    }
}