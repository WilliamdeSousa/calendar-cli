# Calendar CLI

## Objetivo

O objetivo desse repositório é criar uma agenda por terminal que me satisfaça nas minhas necessidades.

### Motivação

Estou tentando organizar melhor meus horários e minhas rotinas ultimamente, mas encontrei uma dificuldade para achar algum que se enquadrasse em todas as minhas necessidades. Então quero que esse calendário consiga lidar com alguns desses recursos:

* Tipos de dias modularizados
* Sub-rotinas
* Tasks recorrentes
* Locais e Horário de dormir, de aulas/trabalho e de transporte
* Alerta de animes

## Especificações

### Dias modularizados

A ideia é que seja possível registrar um estilo de dia, que tenham fixos: horário de dormir, horário de aulas/trabalho, horário de transporte e tasks.

Por exemplo, definir **dia que estudo de manhã** ou **ou dia que estudo a tarde**:

### Sub-rotinas

A rotina de quando acordar: lavar o rosto, escovar os dentes, fazer café, tomar café e ler alguma coisa, por exemplo poderia ser agrupado em uma única sub-rotina "acordar".

###  Tasks recorrentes

A especificar.

### Locais conseguir organizar 

A especificar.

### Alerta de animes

A maior parte das séries ocidentais são lançadas em temporadas grandes com vários eps de uma vez. Já nos animes, a maior parte é lançada semanalmente.

Então a ideia é criar um evento que toda semana aumente 1 no contador de epsodios e diga quando algo do tipo: 

```text
Seu ultimo acesso foi em 23/08/2025. Essas são as atualizações desde lá: 

- Domingo - 24/08/2025:
  - Epsódio novo de One Piece (ep 1140)
  - Epsódio novo de Kaoru Hana wa Rin to Saku (ep 8/12)
```
