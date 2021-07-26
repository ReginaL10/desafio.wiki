## desafio2
### Aplicativo de listas:
Resposta:
using  System ;
usando o  sistema . Coleções . Genérico ;
usando o  sistema . Linq ;

classe  ComprasNoSupermercado
{
  public  static  void  Main ( string [] args )
  {
    int  numeroDeTestes  =  int . Parse ( Console . ReadLine ());
  
    para ( int  i  =  0 ; i  <  numeroDeTestes ; i ++ ) {
      List < string > listDeCompras  =  new  List < String > ( Console . ReadLine (). Split ( '' ));
      List < string > listaSemDuplicados  =  listDeCompras . Distinto (). ToList ();

      listaSemDuplicados . Sort ();
  
      foreach ( item de string  em listaSemDuplicados ) {  
        Console . Escrever ( $ " { item } " );
      }
      
      Console . WriteLine ( "  " );
    }
  }
}

### bainly:
a) 392 b )231 c) 543 d ) 450


