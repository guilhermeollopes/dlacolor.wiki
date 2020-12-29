# pinRGB

### Sobre

 O *pinRGB*, serve para você definir o nome do seu LED RGB que você usará durante todo o código. E é com o **pinRGB**, que você vai definir quais será os pinos que está conectado o R, G e B, do seu LED.

### Requisito de Portas

 É recomendado usar portas **PWM**, desta forma você pode usar todos modos de definição da cor do LED, tendo assim maior precisão de cor. Caso você utilize uma porta que não seja **PWM**, você só poderá usar o setStatus.

### Modelos

 * **Exemplo Padrão:** *pinRGB nomedoled (r, g, b)*
 * **Exemplo PWM** *pinRGB led1 (9, 10, 11)*
 * **Exemplo Sem PWM** *led1.setRGB(2, 4, 7);*
