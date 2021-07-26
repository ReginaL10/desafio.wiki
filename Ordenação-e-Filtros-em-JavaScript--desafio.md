desafio3- uniformes
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.StringTokenizer;

public class UniformesFinalAno {
    public static void main(String[] args) throws IOException {
        BufferedReader br = new BufferedReader(new InputStreamReader(System.in));
        StringTokenizer st = new StringTokenizer(br.readLine());
        int linhas = Integer.parseInt(st.nextToken());
        List<Uniforme> uniformes = new ArrayList<>();
        
        for (int i = 0; i <= linhas; i++) {
            var next = br.readLine();
            if(next.equals("0")) {
                break;
            }
            Uniforme uniforme = new Uniforme();
            uniforme.setNomeEstudante(next);
            var camiseta = br.readLine().split(" ");
            uniforme.setCorUniforme(camiseta[0]);
            uniforme.setTamUniforme(camiseta[1]);
            uniformes.add(uniforme);
        }
        Comparator<Uniforme> comparator = Comparator
                .comparing(Uniforme::getCorUniforme).reversed()
                .thenComparing(Uniforme::getTamUniforme).reversed()
                .thenComparing(Uniforme::getNomeEstudante);
        
        uniformes.stream().sorted(comparator).forEach(System.out::println);
    }
    
    public static class Uniforme {
        private String nomeEstudante;
        private String corUniforme;
        private String tamUniforme;
        
        @Override
        public String toString() {
            return corUniforme + " " + tamUniforme + " "+ nomeEstudante;
        }
        
        public String getNomeEstudante() {
            return nomeEstudante;
        }
        
        public void setNomeEstudante(String nomeEstudante) {
            this.nomeEstudante = nomeEstudante;
        }
        
        public String getCorUniforme() {
            return corUniforme;
        }
        
        public void setCorUniforme(String corUniforme) {
            this.corUniforme = corUniforme;
        }
        
        public String getTamUniforme() {
            return tamUniforme;
        }
        
        public void setTamUniforme(String tamUniforme) {
            this.tamUniforme = tamUniforme;
        }
    }
}

### desafio4- fila no banco

import java.io.IOException;
import java.util.*;

public class BankQueue {  

    private Integer smsNumber;

    public BankQueue(int smsNumber) {
        this.smsNumber = smsNumber;
    }

    public int getSmsNumber() {
        return this.smsNumber;
    }
  
  public static void main(String[] args) throws IOException {
    
    Scanner scanner = new Scanner(System.in);
    int N = scanner.nextInt();
    scanner.nextLine();
    int peopleOnQueue;
    ArrayList<Integer> currentQueue = new ArrayList<>();
    HashMap<Integer, Integer> numToIndexOriginal = new HashMap<>();
    int currentSmsNumber;
    int numSwitches;

    for(int i = 0; i < N; i++) {
      
        peopleOnQueue = scanner.nextInt();
        numSwitches = 0;

        for(int j = 0; j < peopleOnQueue; j++) {
        
            currentSmsNumber = scanner.nextInt();
            currentQueue.add(currentSmsNumber);
            numToIndexOriginal.put(currentSmsNumber, currentQueue.size() - 1);
      
        }

      
        SmsNumberComparator comparator = new SmsNumberComparator();
        Collections.sort(currentQueue, comparator);


      
        for(int j = 0; j < currentQueue.size(); j++) {
        
            int originalIndex = numToIndexOriginal.get(currentQueue.get(j));
        
        
            if(originalIndex != j) {
          
                numSwitches++;
        
            }
      
        }

        System.out.println(peopleOnQueue - numSwitches);
        currentQueue = new ArrayList<>();
    
    }
    
    scanner.close();
  
}

static class SmsNumberComparator implements Comparator<Integer> {

    public SmsNumberComparator() {}

    @Override
    public int compare(Integer num0, Integer num1) {
      
        int res = num0.compareTo(num1);
        return -res;
    
    }
  
}
}

### Desafio 5- Gincana


import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class GymkhanaInTheCamp {

	public static void main(String[] args) {
        
        Scanner scr = new Scanner(System.in);
		List<String> listaAlunos = new ArrayList<>(); 
		
		int numeroDeAlunos;
		String aluno;
		String valorFicha;
		int valorAtualFicha;
		int indiceAtual;
		int indiceAlunoEliminado;
		
		numeroDeAlunos = Integer.parseInt(scr.next());
		
		while (numeroDeAlunos > 0) {
            
            for (int i = 0; i < numeroDeAlunos; i++) {
				
				aluno = scr.next();
				valorFicha = scr.next();	
				listaAlunos.add(aluno.trim() + " " + valorFicha.trim());
            
            }
			
			indiceAtual = 0;
			indiceAlunoEliminado = 0;
			valorAtualFicha = Integer.parseInt(listaAlunos.get(indiceAtual).split(" ")[1]);
			
			for (int i = 0; i < numeroDeAlunos - 1; i++) {

				if (valorAtualFicha % 2 == 0) {
                    
                    indiceAlunoEliminado = (listaAlunos.size() - (valorAtualFicha % listaAlunos.size()) + indiceAtual) % listaAlunos.size();
					
				} else if (valorAtualFicha % 2 != 0) {
                    
                    indiceAlunoEliminado = (valorAtualFicha % listaAlunos.size() + indiceAtual) % listaAlunos.size();
                
                }
				
			valorAtualFicha = Integer.parseInt(listaAlunos.get(indiceAlunoEliminado).split(" ")[1]);
			listaAlunos.remove(indiceAlunoEliminado);

			indiceAtual = (valorAtualFicha % 2 == 0) ? 
					((indiceAlunoEliminado <= listaAlunos.size() - 1) ? 
							indiceAlunoEliminado : 0):
						((indiceAlunoEliminado == 0) ?
							(listaAlunos.size() - 1):(indiceAlunoEliminado - 1));
				
			}

			System.out.println("Vencedor(a): " + listaAlunos.get(0).split(" ")[0]);
			
			listaAlunos.clear();
			numeroDeAlunos = Integer.parseInt(scr.next());
						
		}
			
		scr.close();
		
	}

}

