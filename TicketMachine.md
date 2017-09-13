```// Leticia Francisco de Souza - TIA 31543197```
```//Correção comentada```

```package br.calebe.ticketmachine.core;```

```import br.calebe.ticketmachine.exception.PapelMoedaInvalidaException;```

```import br.calebe.ticketmachine.exception.SaldoInsuficienteException;```

```import java.util.Iterator;```

```/**```
 ```*```
 ```* @author Calebe de Paula Bianchini```
 ```*/```

```public class TicketMachine {```

    
    ```protected Double valor; //declaração diferente de int```
    ```protected Double saldo; // declaração diferente de int```
    ```protected int[] papelMoeda = {2, 5, 10, 20, 50, 100};```

    ```public TicketMachine(Double valor) { // declaração diferente de int```
        ```this.valor = valor;```
        ```this.saldo = 0.0;```
    ```}```

    ```public void inserir(int quantia) throws PapelMoedaInvalidaException {```
        ```boolean achou = false;```
        ```for (int i = 0; i < papelMoeda.length && !achou; i++) {```
            ```if (papelMoeda[i] == quantia) {```
                ```achou = true;```
            ```}```
        ```}```
        ```if (!achou) {```
            ```throw new PapelMoedaInvalidaException("A nota inserida não é válida.");// aparece mensagem de erro```
        ```} ```
        ```this.saldo += quantia;```
    ```}```

    ```public Double getSaldo() { // altera a declaração para Double```
        ```return saldo;```
    ```}```

    ```public Iterator<Integer> getTroco() {```
        ```return null;```
    ```}```

    ```public String imprimir() throws SaldoInsuficienteException {```
        ```if (saldo < valor) {```
            ```throw new SaldoInsuficienteException();```
        ```}```
        ```String result = "*****************\n";```
        ```result += "*** R$ " + saldo + ",00 ****\n";```
        ```result += "*****************\n";```
        ```return result;```
    ```}```
```}```
