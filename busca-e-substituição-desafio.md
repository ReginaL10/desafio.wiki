### desafio 1
<resposta>:
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.stream.Collectors;

public class OrdenacaoPalavrasPorTamanho {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        int linhas = Integer.parseInt(br.readLine());
    
        List<String> listaPalavras = new ArrayList<>();
        
        for (int i = 0; i < linhas; i++) {
            var palavras = br.readLine();
            listaPalavras.addAll(Arrays.stream(palavras.split(" ")).collect(Collectors.toList()));
            var listaOrdenada = listaPalavras.stream()
                .sorted(Comparator.comparingInt(String::length).reversed()
                .thenComparing(String::compareTo)).collect(Collectors.joining(" "));
    
            System.out.println(listaOrdenada);
            listaPalavras.clear();
        }
    }
}

###desafio 2
resposta:


import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.PrintWriter;

public class Main {

    static BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
    static PrintWriter out = new PrintWriter(System.out);

    public static void main(String[] args) throws IOException {
        String s1, s2, max, min;
        while ((s1 = in.readLine()) != null) {
            s2 = in.readLine();
            if (s1.length() >= s2.length()) {
                max = s1;
                min = s2;
            } else {
                max = s2;
                min = s1;
            }
            int minLength = min.length();
            int maxS = minLength;
            boolean f = true;
            while (maxS > 0 && f) {
                int diff = minLength - maxS;
                for (int i = 0; i <= diff; i++) {
                    if (max.contains(min.substring(i, i + maxS))) {
                        f = false;
                        maxS++;
                        break;
                    }
                }
                maxS--;
            }
            System.out.println(maxS);
        }
        out.close();
    }

}

### desafio 3
<resposta>:
#include <cstdio>
using namespace std;
//função para descobrir se é maiuscula
int maiscula (char a) {
	if (a>='A' and a<='Z') {	
		return 0;
	}else {
		return 1;
	}
}

//função para descobrir se é minuscula
int minuscula (char a) {
	if (a>='a' and a<='z') {
		return 0;
	}else {
		return 1;
	}
}

//função para descobrir se é número
int number (char a) {
	if (a>='0' and a<='9') {
		return 0;
	} else {
		return 1;
	}
}

//função para determinar se existe um caracter estranho, como espaço ou pontuação.
int caracteres (char a) {
	if (a>='A' and a<'Z') {
		return 1;
	}else if (a>='a' and a<='z'){
		return 1;
	}else if (a>='0' and a<='9') {
		return 1;
	}else if (a=='\n'){
	    return 1;
	}else {
		return 0;
	}
}

// função principal 
int main () {
	char senha[32];
	int tamanho,validade=0;
	
  	//leitura da string e termina com quebra de linha, além de registrar o tamanho da string na variável tamanho
	for (int i=0;;i++) {
		scanf("%c",&senha[i]);
		if (senha[i]=='\n') {
			tamanho=i;
			break;
		}
	}
  	//análise da string de caracter por caracter até encontrar a primeira letra maiúscula, ao achar e se achar, a variável validade aumenta uma unidade
	for (int i=0;i<=tamanho;i++) {
		if (maiscula(senha[i])==0){
			validade+=1;
			break;
		}
	}
  	//análise da string de caracter por caracter até encontrar a primeira letra minuscula, ao achar e se achar, a variável validade aumenta uma unidade
	for (int i=0;i<=tamanho;i++) {
		if (minuscula(senha[i])==0){
			validade+=1;
			break;
		}
	}
  	//análise da string de caracter por caracter até encontrar um caracter estranho, ao achar e se achar, a variável validade decaí uma unidade
	for (int i=0;i<=tamanho;i++) {
		if (caracteres(senha[i])==0){
			validade-=1;
			break;
		}else if (i==tamanho) {
          	// se não encontrar em momento nenhum um caracter estranho até a última vez do loop, a validade aumenta uma unidadade
			validade+=1;
		}
	}
  	//análise da string de caracter por caracter até encontrar o primeiro número, ao achar e se achar, a variável validade aumenta uma unidade
	for (int i=0;i<=tamanho;i++) {
		if (number(senha[i])==0){
			validade+=1;
			break;
		}
	}
  	//Se a senha estiver no intervalo de tamanho de 6 até 32, a validade aumenta uma unidade
	if (tamanho>=6 and tamanho<=32) {
		validade+=1;
	}
  
  	//caso o somatório da validade resulte em 5, atendeu todos os critérios e pode ser considerada com senha valida, senão será considerada senha invalida
	if (validade==5){
		printf("Senha valida\n");
	}else{
		printf("Senha invalida\n");
	}

	return 0;
}

###desafio 4
<resposta>:

import java.util.Scanner;

public class Main {

 public static void main(String[] args) {
  Scanner in = new Scanner(System.in);
  int n = in.nextInt();
  String a, b;

  for (int i = 0; i < n; i++) {
   a = in.next(); b = in.next();

   if(a.equals(b)) System.out.println("empate");
   else if(a.equals("tesoura") && b.equals("papel")) System.out.println("rajesh");
   else if(a.equals("papel") && b.equals("pedra")) System.out.println("rajesh");
   else if(a.equals("pedra") && b.equals("lagarto")) System.out.println("rajesh");
   else if(a.equals("lagarto") && b.equals("spock")) System.out.println("rajesh");
   else if(a.equals("spock") && b.equals("tesoura")) System.out.println("rajesh");
   else if(a.equals("tesoura") && b.equals("lagarto")) System.out.println("rajesh");
   else if(a.equals("lagarto") && b.equals("papel")) System.out.println("rajesh");
   else if(a.equals("papel") && b.equals("spock")) System.out.println("rajesh");
   else if(a.equals("spock") && b.equals("pedra")) System.out.println("rajesh");
   else if(a.equals("pedra") && b.equals("tesoura")) System.out.println("rajesh");
   else System.out.println("sheldon");
  }
 }
}

# ou: resposta:

#include <stdio.h>
#include <string.h>
int main() {
    int n;
    char str1[12], str2[12];
    scanf("%d ", &n);
    while (n--) {
        scanf("%s %s", str1, str2);
        if (!strcmp(str1,str2))
            printf("empate\n");
        else if ((!strcmp(str1, "tesoura") && !strcmp(str2, "papel"))
            || (!strcmp(str1, "papel") && !strcmp(str2, "pedra"))
            || (!strcmp(str1, "pedra") && !strcmp(str2, "lagarto"))
            || (!strcmp(str1, "lagarto") && !strcmp(str2, "spock"))
            || (!strcmp(str1, "spock") && !strcmp(str2, "tesoura"))
            || (!strcmp(str1, "tesoura") && !strcmp(str2, "lagarto"))
            || (!strcmp(str1, "lagarto") && !strcmp(str2, "papel"))
            || (!strcmp(str1, "papel") && !strcmp(str2, "spock"))
            || (!strcmp(str1, "spock") && !strcmp(str2, "pedra"))
            || (!strcmp(str1, "pedra") && !strcmp(str2, "tesoura")))
            printf("rajesh\n");
        else
            printf("sheldon\n");
    }
    return 0;
}

###desafio 5
<resposta>:

var lines = [];
var line = "";
var filtro1 = "";
var filtro2 = "";
do {
  line = gets()
  filtro1 = line.replace(/[^\w,;.!?() -*]/g, ''); //remove qualquer caractere que não sejam esses
  filtro2 = filtro1.substr(0,50); //filtra o tamanho do texto em 50 caracteres.
  if (filtro2 !== "") {
    lines.push(filtro2);
  }
} while (line !== "")


while (true) {
    let string = lines.shift();
    let letters = string.split("");
    let formattedLetters = letters;
    let indexDash = [];
    let indexStar = [];
    for (let i = 0; i < letters.length; i++) {
      letter = letters[i];
      if (letter === "_") {
          indexDash.push(i);
      }  else if (letter === "*") {
          indexStar.push(i);
      }
    }
    let j = 0;
    for (let index of indexDash) {
      if (indexDash.length  % 2 === 0) {
        formattedLetters[index] = (j % 2 == 0) ? '<i>' : '</i>';
      } else {
          if (j == indexDash.length-1) {
            
          } else {
            formattedLetters[index] = (j % 2 == 0) ? '<i>' : '</i>';
          }
        }
      j++;
    }
    let k = 0;
    for (let index of indexStar) {
      if (indexStar.length  % 2 === 0) {//não tem problema
        formattedLetters[index] = (k % 2 == 0) ? '<b>' : '</b>';
      } else {
          if (k == indexStar.length-1) {
            
          } else {
            formattedLetters[index] = (k % 2 == 0) ? '<b>' : '</b>';
          }
        }
      k++;
    }
    console.log(formattedLetters.join(""));
    if (lines.length == 0) {
      break;
    }
}

###ou esta resposta:desafio 5:
let texto = gets();
const italico = /\_(.*?)\_/gim;
const negrito = /\*(.*?)\*/gim;

function parseMarkdown(texto) {
 const html = texto.replace(italico, "<i>$1</i>").replace(negrito, "<b>$1</b>");

 return html.trim();
}

let contador = 0;

do {
 console.log(parseMarkdown(texto));
 texto = gets();
 contador++;
} while (contador < 60);


