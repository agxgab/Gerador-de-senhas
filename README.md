# Gerador-de-senhas
Alguma dica do que arrumar ou adicionar?


import java.security.SecureRandom;

public class Main {
    public static void main(String[] args) {

        int tamanho = 10;

        String caracteres = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";

        SecureRandom random = new SecureRandom();
        String senha = "";

        for (int i = 0; i < tamanho; i++) {
            int indice = random.nextInt(caracteres.length());
            senha += caracteres.charAt(indice);
        }

        System.out.println("Senha: " + senha);
    }
}
